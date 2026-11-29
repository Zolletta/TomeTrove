# ADR 0002: Cloudflare Workers runtime

- Status: Accepted
- Date: 2026-11-29

## Context

TomeTrove is a low-traffic, read-heavy personal application that must be cheap to run and simple to deploy. The project was scaffolded with create-cloudflare. Workers run in V8 isolates: there is no long-lived process and no filesystem, so state lives in bindings or external services. The current platform limits are listed in the [Cloudflare Workers guide](../../contributor/cloudflare-workers.md).

## Options

1. **Cloudflare Workers.** Serverless and edge-native, TypeScript by default, with a free tier that covers a personal collection, plus Cron Triggers, Queues and service bindings for background work.
2. **A Node server on a VPS (Express, Fastify).** Rejected: closer to the PHP mental model, but a server to maintain and no Cloudflare bindings.
3. **PHP on a host.** Rejected: the comfort zone, but it contradicts the learning goal ([ADR 0001](0001-typescript-as-primary-language.md)).

## Decision

TomeTrove runs on Cloudflare Workers, deployed with `wrangler` to the custom domain `tometrove.zolletta.org`. The application keeps no in-process state: data lives in TiDB ([ADR 0003](0003-database-choice.md)), and background work uses Workers primitives ([ADR 0012](0012-scheduled-price-fetching.md)). Static pages are served by the same Worker as static assets ([ADR 0007](0007-frontend-delivery.md)).

## Consequences

- **Positive**: no server to manage; low latency; the free tier is enough; Cron, Queues and service bindings are available without extra infrastructure.
- **Negative**: the isolate model has no session and no filesystem; per-request CPU, memory and subrequest limits constrain each request; the runtime is not Node.js, so some libraries do not run.
- **Neutral**: the project was already scaffolded on Workers, so the decision ratifies the status quo.
