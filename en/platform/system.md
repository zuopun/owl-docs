# System Design

Owl’s reference architecture covers strategy creation, product issuance, capital allocation, trade preparation, on-chain settlement, and audit and governance. AI supports research and trade preparation. This section describes the protocol design. The product screens illustrate the local demo.

## Platform architecture {#platform-view}

Owl creates a standardized connection layer between investment capability, financial products and capital. Creators supply strategies, investors allocate capital, developers distribute products, and asset and protocol partners provide underlying markets and liquidity.

| Participant | Platform role | Core value |
| --- | --- | --- |
| **Investors** | Portfolio research, product comparison and capital allocation | Participate in on-chain investing with public data and retain asset control. |
| **Creators** | Strategy creation, portfolio operation and ongoing disclosure | Turn professional investment views into verifiable financial products. |
| **Developers** | Integration through APIs, contracts and agent interfaces | Distribute standardized products into multiple capital entry points. |
| **Asset and protocol partners** | Underlying assets, liquidity and execution markets | Expand investable assets and composable on-chain use cases. |

## Strategy and product lifecycle {#strategy-lifecycle}

1. **Strategy modeling:** define investment theme, trading scope, target weights, risk constraints and fee structure.
2. **Product issuance:** convert the strategy into a portfolio with a unified product identity, vault and share asset.
3. **Capital allocation:** investors evaluate NAV, drawdown, holdings, rules and creator track record before allocating.
4. **Portfolio operation:** creators initiate adjustments against target allocations. Automated strategies generate rebalancing plans. Creators or their authorized contracts submit actual transactions. The design preserves a version history for target weights and trading records.
5. **Settlement and exit:** ERC-4626 vaults handle share issuance, NAV updates, redemption and asset return.
6. **Audit and incentives:** performance, risk and capital flows are tracked and used to allocate capital and rewards.

## Reference architecture {#reference-architecture}

| Layer | Core components | Technical responsibility |
| --- | --- | --- |
| **Experience** | Web / Mobile / Wallet / Agent | Product discovery, portfolio display, account views, signature prompts and operation confirmation. |
| **Product** | Product Registry / Metadata / Rule Engine | Maintain product identity, asset universe, target weights, fees, lock-up and lifecycle state. |
| **Vault** | ERC-4626 Vault / Share Token / NAV Accounting | Share issuance and redemption, total-asset accounting, NAV conversion, fee accrual and subscription/redemption limits. |
| **Execution** | Quote Service / Policy Guard / Router | Generate quotes, validate slippage and permissions, construct calldata and connect to external authorized executors. |
| **Data** | Event Indexer / Snapshot Store / Metrics | Synchronize on-chain events and produce NAV snapshots, positions, transaction records and public metrics. |
| **Governance** | RBAC / Audit Trail / Parameter Registry | Role permissions, parameter versions, risk events, decision records and audit trails. |

Product identity, vault address, asset list, rule version and fee parameters form one inseparable configuration unit. Every version change creates a new configuration record linked to an effective time and audit event.

## Request and authorization path {#request-path}

```
Client / Agent
  → Product API
  → Quote Service
  → Policy Guard (limits, slippage, risk and permissions)
  → Wallet / Authorized Contract
  → Router
  → ERC-4626 Vault
  → On-chain Events
  → Indexer
  → Audit Log
```

A Quote should bind `chainId`, `productId`, `asset`, `amount`, `minOutput`, `expiry` and a calldata digest. Execution must revalidate quote freshness and authorization scope; expired or modified quotes cannot be reused.

## Core systems {#core-systems}

| System | Function | Key capabilities |
| --- | --- | --- |
| **Product system** | Product definition, identity and lifecycle | Unified identity, rules and state management for Portfolio, Vault, Index and Strategy. |
| **Strategy system** | Strategy issuance and portfolio operation | Target weights, rebalancing plans, order construction, transaction records, versioning and fees. |
| **Investment system** | Capital allocation and position management | NAV, holdings, performance, subscriptions, redemptions, migrations and account views. |
| **Distribution system** | Product integration and financial use cases | APIs, SDKs, Router, wallets, DEXs, markets and Agent / MCP. |
| **Trust system** | Asset verification, risk control and audit | ERC-4626 settlement, permission isolation, on-chain records, disclosures and audit trails. |

## Critical system invariants {#system-invariants}

- **Asset conservation:** vault assets, unsettled liabilities and share claims must satisfy an auditable accounting identity at all times.
- **Single product identity:** product, vault, assets and rule versions map through one unambiguous identifier.
- **State-machine constraints:** draft, live, paused, reducing and exited states may only change through valid transition paths.
- **Permission isolation:** quoting, signing, execution, governance and audit rights are separated; no single role controls the full capital path.
- **Idempotency and replay protection:** capital operations use request IDs, nonces or business keys to prevent duplicate execution.
- **Event completeness:** subscriptions, redemptions, fees, rebalancing and rule changes must emit indexable events.

## AI support loop {#ai-support-loop}

AI is a general capability across the investment lifecycle. Agents improve information processing, research and trade preparation, while remaining subject to permissions, risk policy and audit boundaries.

| Stage | AI output | Permission and responsibility boundary |
| --- | --- | --- |
| **Observe** | Aggregate market, on-chain, position and transaction data. | Process only public or authorized data. |
| **Understand** | Explain NAV changes, strategy behavior, risk events and product differences. | Provide explanations without replacing independent judgment. |
| **Research** | Respond to user-initiated queries with comparisons, diagnostics and candidate scenarios. | Do not proactively send personalized investment advice or promise returns. |
| **Quote** | Return operation conditions and expected outcomes. | Quotes do not move funds. |
| **Prepare** | Generate order parameters and rebalancing plans for creator review. | Owl does not place, match or submit trades on behalf of creators. |
| **Authorize** | Pass pending operations to a user wallet or authorized contract. | Signing and authorization remain under user or contract control. |
| **Audit** | Record actions, check policy boundaries and retain explanations. | Key actions remain traceable and reviewable. |
| **Learn** | Improve subsequent analysis and collaboration from historical outcomes. | Optimization may not bypass existing risk or permission rules. |

Market intelligence, portfolio research, trade preparation and audit agents form a research-to-review loop. Final transactions and asset state are determined by creators, users and their authorized contracts.

## Capital and incentive loop {#capital-loop}

Strategy quality, ongoing disclosure and risk records create verifiable reputation and influence capital allocation efficiency. Developers extend distribution through open interfaces, while asset and protocol partners provide market depth. The network creates a continuous feedback loop across strategy, product, capital and distribution.

## Design principles {#principles}

**Strategy quality first**

Platform design prioritizes strategy quality, capital efficiency and investor experience; technology supports the investment process.

**Non-custodial authorization**

The platform does not custody assets. Product definitions, quotes and AI analysis do not move funds; execution requires wallet or contract authorization.

**Open and composable**

Unified product identity and call boundaries can be integrated by applications, wallets, DEXs, markets and agents.

**Verifiable and explainable**

NAV, shares, transactions, target-weight versions and risk boundaries remain traceable and reviewable.

**Aligned incentives**

Creators, platform capital, developers and investors share returns and bear corresponding risks under transparent rules.
