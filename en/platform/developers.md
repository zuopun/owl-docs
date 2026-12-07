# Open Platform

Owl plans to give developers tools to build and distribute programmable financial products. Planned APIs, contracts and agent interfaces would support integration with applications, wallets and markets.

{% hint style="warning" %}
**Development status**

APIs, SDKs, Router contracts and MCP are currently in planning and interface design. No public SDK package or mainnet integration endpoint has been released. Official package names, endpoint paths, network configurations and launch timing will be announced in the developer documentation.
{% endhint %}

The open platform is planned to provide a unified product identity, asset model, Quote, call interface and lifecycle record. Once a product is defined, applications, wallets, DEXs and markets can share the same product semantics and call boundary.

## Canonical object model {#canonical-objects}

| Object | Key fields | Purpose |
| --- | --- | --- |
| **Product** | `productId`, `chainId`, `vault`, asset list, rule version, fee parameters | Defines financial product identity and versioned configuration. |
| **Quote** | `quoteId`, input asset, amount, expected output, slippage, fees, `expiry`, calldata digest | Describes expected conditions and execution boundaries for an operation. |
| **ExecutionIntent** | User address, target contract, method, parameter digest, authorization scope | Represents a pending operation for wallet or external-contract confirmation. |
| **Receipt** | Transaction hash, block number, actual input/output, fees, status | Records execution outcome and supports reconciliation. |
| **LifecycleEvent** | Product state, rule changes, fee parameters, NAV snapshot, audit actor | Provides an indexable product lifecycle record. |

## Interface protocol baseline {#interface-protocol}

- **Versioning:** product models, APIs and event schemas use explicit versions, with migration windows before deprecation.
- **Idempotency:** write operations carry an `Idempotency-Key` or business key to prevent duplicate orders or ledger entries.
- **Freshness:** quotes declare expiry and must revalidate price, slippage and authorization scope before execution.
- **Authorization:** API keys, OAuth and wallet signatures separate read, quote, execution and governance scopes under least privilege.
- **Error model:** return stable error codes, readable reasons, retryability and trace IDs.
- **Observability:** requests, quotes, execution intents, chain receipts and indexed results share one trace ID.

## Product forms {#product-forms}

Portfolio Vault Index Strategy

On-chain portfolios define asset scope and target weights. Quantitative strategies convert model signals into versioned target allocations and retain the effective time and history of each rebalance.

## Three interface layers {#interfaces}

**API and SDK**

Planned typed interfaces for web, mobile, back-end and embedded finance, covering product creation, discovery, quoting and lifecycle management.

**Contracts and Router**

Planned standardized transaction call boundaries for protocols, wallets and DEXs. Calls, signatures and submissions are initiated by external applications, wallets or authorized contracts.

**Agent and MCP**

Planned product discovery, Quote requests and operation preparation for agents. Analysis is returned only after a user-initiated query; wallet credentials and signatures remain outside model context.

## Quotes and authorization {#quote-execution}

**Quote** describes expected product operations and transaction conditions. **Authorization** is the confirmation of a specific operation by a user wallet or external contract. Owl does not hold private keys or submit, match or route trades on behalf of users or creators.

## Distribution scenarios {#distribution}

- **Applications:** web, mobile and fintech products.
- **Web3 Wallets:** holdings, NAV and product operations.
- **DEXs and aggregators:** external integration of liquidity, RFQ and routing capabilities.
- **Financial markets:** product discovery, integration and distribution.

## FAQ {#developer-faq}

<details>
<summary>Is the open platform live?</summary>

No. The open platform remains in planning and interface design. No public SDK package, formal endpoint or mainnet integration endpoint has been released.

</details>

<details>
<summary>Does Owl execute trades on behalf of users?</summary>

No. Owl provides product definition, quoting and call-boundary infrastructure. Trades are initiated and submitted by users, creators or their authorized contracts.

</details>

<details>
<summary>What role do agents and MCP play?</summary>

They are planned interaction interfaces that respond to user-initiated queries for product discovery, quote requests and operation preparation. Wallet signatures and credentials remain outside model context.

</details>
