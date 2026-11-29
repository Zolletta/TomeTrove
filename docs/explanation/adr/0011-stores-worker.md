# ADR 0011: One separate stores Worker

- Status: Accepted
- Date: 2026-11-29

## Context

TomeTrove compares prices across online bookstores. Each store needs its own scraping or API code, its own error handling and its own pace, and stores will be added over time. Each store also has capabilities that decide whether it is useful to a given user: the countries it ships to, the languages it sells, whether it sells used books or ebooks. A slow or broken store must not slow down the API or the other stores. Amazon.it is the only store for now.

## Options

1. **One Worker per store, called over service bindings.** Rejected: one deployment, one binding and one configuration per store, for isolation the project does not need yet.
2. **Store modules inside the main Worker.** Rejected: store code shares the API's CPU budget and deployments, and a slow store delays API requests.
3. **A mix of in-process and separate stores.** Rejected: two patterns to maintain.
4. **One separate `stores` Worker that holds every store as a module behind a common interface.** Chosen.

## Decision

All store integrations live in one separate Worker, `stores`, called from the main Worker through a service binding with RPC. Inside it, every store is a module that implements the same interface: `capabilities()` describes what the store offers, and `fetchPrice()` returns a quote for an edition or nothing. The Worker's RPC methods take the store ID and dispatch to that module, for example `fetchPrice(storeId, edition)`. The main Worker asks for capabilities, filters the stores against each user's preferences, and requests prices only from the stores that are relevant to that user.

Adding a store means adding one module to the `stores` Worker and deploying it; the main Worker does not change. The interface types and the scheduling of fetches are in the [scheduled flows reference](../../reference/scheduled-flows.md).

## Consequences

- **Positive**: store code is isolated from the API's CPU budget and release cycle; one place and one pattern for every store; capabilities come from the code, so they cannot drift from a hand-maintained table.
- **Negative**: a second Worker to deploy and version with the main one; one misbehaving store can still affect the others inside the `stores` Worker.
- **Neutral**: a store that later needs its own isolation can be moved into its own Worker behind the same interface.
