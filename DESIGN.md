---
version: alpha
name: Wardnet Status
description: The public status page of wardnet-cloud, built on the Wardnet Forge design system.
omitted:
  - section: colors
    reason: "Colours come from the @wardnet/styles tokens."
  - section: typography
    reason: "Typography comes from the @wardnet/styles tokens and the @wardnet/ui Text and Heading components."
---

# Design

## Overview

The status page answers one question for the public: is Wardnet working right now? It is one page, in a
light and a dark theme, built from the Wardnet Forge design system (`@wardnet/ui` and
`@wardnet/styles`). The styles of its own are in `page/src/styles/app.css`.

The design system owns the look: colours, type and components. This repository owns the page layout, the
wording of a status and the colour each status maps to. A change to anything else is made in the design
system.

## Colors

All colours come from the `@wardnet` tokens, used as CSS variables such as `var(--line)` and
`var(--accent)`. This repository adds no colour value of its own.

An uptime cell is `--accent` for a day without trouble, `--warn` for a degraded one, `--danger` for one
with downtime and `--line` for a day without data (`page/src/components/UptimeBars.tsx`).

## Typography

All type comes from the `@wardnet` tokens and the `Text` and `Heading` components. Times, durations and
measured values use the `mono` class.

## Layout

`app.css` holds page-level layout only: one centred column, at most 960px wide. All 90 days of an uptime
strip fit the card at every width; the cells shrink and the strip never scrolls.

## Voice & Content Strategy

| Status | Pill | Headline |
|---|---|---|
| UP | Operational | All systems operational |
| DEGRADED | Degraded | Partial degradation |
| DOWN | Down | Service outage |
| UNKNOWN | No data | Awaiting first probes |

Times are in UTC and say so. A chart or strip without enough data says "Collecting…".

## Components

- **Status pill**: `ok`, `warn`, `down` and `ghost` variants of `Pill`, for UP, DEGRADED, DOWN and
  UNKNOWN (`page/src/components/StatusPill.tsx`).
- **Service row**: name, status and uptime strip. Latency and incidents stay behind the Details button
  until asked for.
- **Latency chart**: one accent line over a soft fill, four dashed horizontal lines, no vertical grid, and
  never a flat line at zero in place of missing data (`page/src/components/LatencyChart.tsx`).

## Do's and Don'ts

- Do say that data is missing. Don't show an all-clear before the first probes.
- Do name one line per service. Don't list a second path to the same service as its own line.
- Don't write a colour value in this repository; use a token.
