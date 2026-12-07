# Owl AI

Owl starts with portfolio discovery and creator following. Its longer-term design brings together on-chain vaults, unified product identifiers and open interfaces for programmable finance.

Investors can discover portfolios, follow creators, allocate capital and track net asset value (NAV). Creators can set up and manage portfolios. The planned developer infrastructure connects product definitions, vaults, quotes, authorized calls and distribution.

| Perspective | How to understand Owl |
| --- | --- |
| **User view** | Use Owl like a portfolio platform: discover strategies, follow creators, allocate capital and monitor holdings and performance. |
| **Builder view** | The design provides for unified product identifiers, ERC-4626 vaults, quotes, router contracts and agent interfaces. |

**Invest**

**Discover and allocate**

Compare portfolios by NAV, drawdown, holdings, risk and theme.

**Follow**

**Follow creators**

Track public portfolios, creator commentary and rebalancing records.

**Create**

**Create and operate**

Create portfolios, set participation rules and manage portfolio records.

**Build**

**Build and distribute**

Planned interfaces would bring financial products to wallets, apps, decentralized exchanges and markets.

## Platform positioning {#what-owl-is}

| Common model | Owl positioning |
| --- | --- |
| Centralized custody account | Non-custodial, on-chain vault infrastructure |
| Official asset management or return promise | A portfolio network with public records for independent evaluation |
| Closed, opaque trading system | Auditable, explainable agent collaboration environment |
| Single-purpose strategy platform | Open infrastructure connecting products, capital and distribution |

**Owl gives ecosystem contributors tools to create agents and portfolios.** Participants make independent decisions using public on-chain data. Owl does not manage proprietary strategies for users or custody user assets. Smart contracts and their permission rules govern vault assets.

## Operating boundaries {#operating-boundary}

| Area | Authorized actor | Platform boundary |
| --- | --- | --- |
| **Trading** | Creators or users submit transactions through their wallets or authorized contracts. | Owl does not execute trades on behalf of users, match orders, route transactions or control private keys. |
| **Investment information** | Participants initiate a query. | Owl provides public-data analysis and candidate results only; it does not proactively deliver personalized investment advice. |
| **Asset custody** | ERC-4626 vaults and authorized contracts. | The platform does not hold user assets; state is maintained by on-chain contracts. |
| **Agent permissions** | Constrained by authorization and contract rules. | Agents cannot access wallets, sign transactions or transfer assets. |

## Trust foundations {#trust}

- **Non-custodial:** shares, NAV and asset state are maintained by on-chain vault contracts.
- **Verifiable:** NAV, holdings, rebalancing and transaction records can be independently reviewed.
- **Permission-separated:** investors, creators, execution addresses and protocol roles have distinct authority.
- **Auditable:** portfolio rules, target weights and execution outcomes are recorded with version history.

![OWL 2.2 home page with featured portfolios and creator navigation](.gitbook/assets/owl-create-home.png)

*OWL 2.2 home · Portfolio discovery and creator navigation · Chinese-language local demo*

{% hint style="info" %}
**Owl in one sentence**

Investors start by discovering portfolios and creators. Owl builds on verifiable on-chain vaults and plans to support third-party integrations through unified product identifiers and open interfaces. [Explore the product path](get-started/why-owl.md)
{% endhint %}
