# Architecture

Read this before moving a module boundary, adding a dependency between modules or adding a component.
Terms in bold are defined in [CONTEXT.md](../CONTEXT.md), and the reasons are in [adr/](adr/).

## Overview

One Cloudflare Worker checks wardnet-cloud every minute and serves the public status page. A cron reads
the **Topology Config**, hands each **Region** to its own Durable Object, and that object probes, works
out each **Status**, stores the result in D1 and announces changes. The page reads the result back
through a small JSON API.

```mermaid
flowchart LR
  cron[cron, every minute] --> index[index.ts]
  topology[topology.yaml on main] --> index
  index --> prober[RegionProber, one per region]
  prober --> services[probed services]
  prober --> d1[(D1)]
  prober --> out[GitHub issues, Grafana IRM, healthchecks.io]
  d1 --> api[api.ts]
  api --> page[status page]
```

## Code map

| Where | Purpose | Depends on |
|---|---|---|
| `topology.yaml` | what to monitor, read at runtime | nothing |
| `worker/src/index.ts` | entry point: routes requests, runs the probe and maintenance crons | `api`, `region-prober`, `topology`, `incidents`, `notify`, `storage` |
| `worker/src/region-prober.ts` | the Durable Object that runs one cycle for a region | `prober`, `evaluator`, `incidents`, `notify`, `storage` |
| `worker/src/prober.ts` | sends one probe and judges the answer | types only |
| `worker/src/evaluator.ts` | the status ladder and the announcement policy, as pure functions | types only |
| `worker/src/incidents.ts`, `github-fields.ts` | the life of an **Incident**, in D1 and as a GitHub issue | types only; `incidents` also `github-fields` |
| `worker/src/notify.ts` | pages Grafana IRM | `incidents` for the title |
| `worker/src/topology.ts` | validates and caches the Topology Config | types only |
| `worker/src/api.ts` | the public JSON API | `storage`, `topology` |
| `worker/migrations/` | the D1 schema | nothing |
| `page/` | the status page, a React app on `@wardnet/ui` and `@wardnet/styles` | the API over HTTP; its types are in `page/src/api/types.ts` |

`page/` and `worker/` are separate pnpm workspaces and import nothing from each other. They deploy as
one Worker, which serves the built page as static files.

## Invariants

- **Invariant:** the public side only reads. No public endpoint changes state or makes an outbound call,
  and the page gets its status data only from this API.
- **Invariant:** a check never carries a credential.
- **Invariant:** the topology is runtime data. Adding a region, component or assertion needs a merge and
  no deploy. (ADR 0001)
- **Invariant:** an invalid or unreachable topology never stops probing once a valid one was stored: the
  last valid copy stays in use and is reported as stale. (`worker/test/topology.test.ts`)
- **Invariant:** no data reads as **UNKNOWN**, never as **UP**, in the worker and on the page.
  (`worker/test/evaluator.test.ts`, `page/src/test/App.test.tsx`)
- **Invariant:** 502, 503, 504 and timeouts always fail an assertion, whatever status it expects.
  ([CONTEXT.md](../CONTEXT.md), `worker/test/prober.test.ts`)
- **Invariant:** an assertion never drives its component past its declared impact, and slowness never
  past **DEGRADED**. (CONTEXT.md, `worker/test/evaluator.test.ts`)
- **Invariant:** a component has at most one open incident. (the unique index in
  `worker/migrations/0001_init.sql`)
- **Invariant:** every path to one service is an assertion on one component, never a second component.
  (CONTEXT.md)
- **Invariant:** a failed page never throws and never blocks the incident record. (README,
  `worker/test/notify.test.ts`)
- **Invariant:** the **Watchdog** runs outside both Cloudflare and Hetzner. (ADR 0001, CONTEXT.md)

## Boundaries

The Worker meets the outside at the probed services (`prober.ts`), GitHub (`topology.ts`,
`incidents.ts`, `github-fields.ts`), Grafana IRM (`notify.ts`), healthchecks.io (`region-prober.ts`) and
the public (`api.ts` and the page). Who is trusted at each is in the
[threat model](THREAT_MODEL.md).

## Cross-cutting concerns

- **State**: the ladder and the last announced status of each component live in the Durable Object.
  Everything the API reads lives in D1.
- **Announcing**: the announced status advances only after the incident step has succeeded, so a step
  that throws is tried again in the next cycle. GitHub failures are logged and not retried.
- **Retention**: raw results 14 days, hourly rollups 90 days, daily rollups and incidents for good,
  enforced by the nightly cron in `index.ts`.
- **Names are keys**: history is stored by region, component and assertion name, so a rename starts a new
  history. (CONTEXT.md)
- **Testing**: worker tests run in Node with an injected `fetch`. The page is tested and developed
  against mocked API answers in `page/src/mocks/`.

## What this is not

- Not a synthetic test runner: it makes HTTP requests and never runs a page's JavaScript.
