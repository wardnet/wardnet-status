# Threat model

Read this before writing, reviewing or triaging code that touches access, secrets, personal data,
logging, untrusted input or network exposure. To report a vulnerability, see
[SECURITY.md](../SECURITY.md).

Terms such as **Topology Config**, **Assertion** and **Incident** are defined in
[CONTEXT.md](../CONTEXT.md).

## What this is and where it runs

A Cloudflare Worker that probes wardnet-cloud every minute and serves the public status page and its
JSON API at `status.wardnet.network`. It stores history in D1, opens GitHub issues in this public
repository and pages through Grafana IRM. It has no user accounts and stores no personal data.

## What we protect

1. The Cloudflare API token, which deploys the Worker and edits its database,
   used by `.github/workflows/deploy.yml`.
2. The truth of the status: that the page, the issues and the pages to on-call say what the probes saw.
3. The Worker's secrets: `GH_ISSUES_TOKEN`, which writes issues in this repository, and
   `GRAFANA_IRM_WEBHOOK_URL` and `HEALTHCHECKS_PING_URL`, where knowing the URL is enough to use it.
4. The monitor's own availability, and its history.

## Who is trusted

- **The maintainers**, who merge to `main`. A merge to `topology.yaml` changes what is probed, and any
  other merge can deploy.
- **The operator**, who configures the Cloudflare account, the GitHub environments and the services the
  Worker reports to.

Trust in a party does not extend to the content of a change under review. That is untrusted whoever
wrote it, and so are forks, issue text and anything fetched from the network.

## Untrusted input

| Input | Enters at | Before it is used |
|---|---|---|
| Query parameters of the API | `worker/src/api.ts` | clamped by `intParam`, then bound as SQL parameters |
| What a probed endpoint answers | `worker/src/prober.ts` | cut to 600 characters; fenced by `failureReport` (`worker/src/incidents.ts`) before it goes into an issue; shown on the page as text, never as HTML (`page/src/components/IncidentList.tsx`) |
| Asset links in a probed page | `extractAssetRefs` in `worker/src/prober.ts` | only `http` and `https` links are fetched, without following redirects |
| The Topology Config | `worker/src/topology.ts` | parsed by a strict schema; an invalid file leaves the last valid one in use |

## Entry points

| Entry point | Who can reach it | Check in front |
|---|---|---|
| `GET /api/status`, `/api/history`, `/api/incidents` | anyone | none, the data is public; any method but `GET` is refused (`worker/src/api.ts`) |
| Every other path | anyone | static files of the page (`worker/src/index.ts`) |
| The probe and maintenance crons | Cloudflare's scheduler | not reachable over HTTP |
| `RegionProber`, `POST /cycle` | the Worker, through its Durable Object binding | no public route leads to it |
| `topology.yaml` on `main` | whoever can merge | the schema test in `worker/test/topology-file.test.ts`; it is live within a minute, without a deploy |

The public side is read-only, as a rule: no public endpoint changes state or needs a login, and the page
gets its status data only from this API.

## Logs, errors and telemetry

May be logged: opaque internal IDs, IP addresses, and a request or user object once it is redacted.

Never logged: credentials, session and reset tokens, and contact details, email addresses included.

A method that takes an ID as input assumes the ID is opaque, so it is safe to log. Passing an email
address, a name or another contact detail as an ID is the caller's error.

The Worker logs one line per probe: region, component, assertion, URL, status and latency
(`worker/src/region-prober.ts`). It does not log response bodies. The API answers an internal failure
with `internal error` and logs the cause (`worker/src/api.ts`).

## Secrets and checks

- A stored secret is used only through a GitHub environment that is protected to the `main` branch. The
  per-job `GITHUB_TOKEN` is not a stored secret.
- A check never carries a credential. The Topology Config is public, and its schema has no field for one.

## Mechanisms to reuse

- **SQL**: `prepare` with `bind`; no request value is put into the text of a query.
- **Text from a probed endpoint in Markdown**: `failureReport` in `worker/src/incidents.ts`.
- **Numbers from a query string**: `intParam` in `worker/src/api.ts`.
- **Configuration**: the strict zod schemas in `worker/src/topology.ts`.
- **Worker secrets**: pushed from GitHub Actions by `.github/workflows/deploy.yml` through
  `wrangler secret put` on stdin. Local ones go in `worker/.dev.vars`, which git ignores.

## Accepted risks

| Risk | Why it is accepted | Holds as long as |
|---|---|---|
| A Cloudflare outage takes down the monitor and the status page together | it costs nothing to run and does not share the fate of the hosts it watches ([ADR 0001](adr/0001-custom-typescript-monitor-on-cloudflare.md)) | the watchdog runs outside both Cloudflare and Hetzner |
| The first 600 characters of a failed or slow check's response are published on the status page and in a public issue | they show what went wrong during an incident | the checked endpoints never return sensitive text |
| Checks may use plain HTTP, so somebody on the network path could fake a result | the harm is a wrong status | a check never carries a credential |
| CI runs the owner's own tools, `gt` and `lydite`, at moving versions | they have the same owner as this repository | the owner stays the same, and every third-party action or download is pinned |
| Dependabot's minor and patch updates merge unread | the waiting period gives time to notice a compromised release | the waiting period and the passing checks stay, and a major update needs a person |
| Once added, a dependency is trusted in every job, its install scripts included, even where a job publishes or signs | adding a dependency means vetting it | it was vetted when it was added |

## Judging a finding

1. Does the attacker it needs already hold a trusted position above, without going through a change
   under review? Then it is a correctness bug at most, not a vulnerability.
2. Does untrusted input reach something it can harm, without the handling stated above? Then it is a
   vulnerability.
3. Is its whole harm an accepted risk, under the stated condition? Then it is settled.
4. Is it not covered here? Say so, and judge it on its own.
