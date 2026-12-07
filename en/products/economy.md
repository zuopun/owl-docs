# Economics and Creator Program

Owl’s economic model combines protocol fees, creator capital support and ecosystem contribution incentives. The Creator Program operates a dedicated capital pool and allocates capital by on-chain performance across recurring evaluation cycles.

## Creator Program {#creator-program}

The OWL Million Dollar Creator Program supports approved creators through a long-running rolling capital pool. The pool is used exclusively for initial and follow-on strategy co-investment. There is no separate bonus and no monthly release cap.

**Program pool**

**1,000,000**

USDC · co-investment only

**Evaluation cycle**

**4 weeks**

Rolling from strategy launch

**Risk tiers**

**R1–R4**

Dynamic on-chain assessment

**Capital allocation**

**Staged**

Validation before scale

### Core mechanism {#program-flow}

```
Approval and onboarding → First review → Four-week rolling cycles → R1–R4 risk tiers
                  → Funding order → Execute if capital is available / queue if fully deployed
                  → Reduce or exit → Principal returns to the pool → Future orders
```

| Mechanism | Core rule |
| --- | --- |
| **Onboarding and evaluation** | Approved creators enter evaluation automatically with no second application. Strategies enter initial review once operating-history, external-capital and data-quality conditions are met. |
| **Dynamic risk tiers** | A risk score is calculated from the latest 28 days of volatility, drawdown, asset structure, leverage and concentration, then mapped to R1–R4. |
| **Staged capital allocation** | Initial capital validates capability before follow-on increases. Per-strategy and per-creator cumulative limits apply. |
| **Capital pool and orders** | Passing review creates a funding order. Orders execute when capital is available and queue by priority when the pool is fully deployed. |
| **Reallocation at capacity** | When the pool approaches full deployment, limited reallocation is based on risk-adjusted performance, capital efficiency, stability and ecosystem contribution. |
| **Exit and principal recycling** | Risk changes may trigger watch, reduction, exit or emergency exit. Recycled principal supports future initial and follow-on investments. |
| **Data and governance** | NAV, positions, transactions and anomalies are continuously tracked. Capital execution is reviewed by authorized multisig and committee processes with full audit records. |

### Creator status {#creator-status}

Founding creators in Season 01 receive Founding Creator status. Continued participation and performance determine progression to Funded, Alpha and Partner Creator tiers. Status reflects program stage and ecosystem contribution; it does not change risk tier or guarantee returns.

## Protocol and portfolio fees {#fees}

Investors pay the applicable portfolio fees. The contract allocates the proceeds between the platform and the portfolio manager. The table reflects the business configuration in the Vault Information Form provided on 2026-11-09. The OWL 2.2 local creation form uses demo settings. Actual fees follow the applicable vault contract and product disclosures.

### Commercial and operational configuration {#rate-limits}

| Configuration | Default | Allowed range | Description |
| --- | --- | --- | --- |
| **Total performance fee** | 16% | 0%–40% | Calculated on net return after management fees, trading costs and other portfolio expenses, using a high-water mark. |
| **Portfolio-manager performance-fee share** | 50% | By agreement | The portfolio manager receives this share; the platform receives the remainder. |
| **Total annual management fee** | 0% | 0%–3% | Accrued on an annualized basis and allocated between the platform and portfolio manager by agreement. |
| **Portfolio-manager management-fee share** | 50% | By agreement | The portfolio manager receives this share; the platform receives the remainder. |
| **Portfolio entry fee** | 0% | 0%–2% | 100% allocated to the platform to cover technology, investor access and distribution costs. |
| **Portfolio exit fee** | 0% | 0%–2% | 100% retained in the portfolio to compensate for redemption execution costs and remaining shareholders. |
| **Subscription lock-up** | 24 hours | 0–168 hours | Each subscription records its own unlock time and cannot be redeemed during the lock-up period. |

{% hint style="info" %}
**Fee methodology**

Each applicable portfolio fee is charged according to its own rules. The internal allocation between the platform and the portfolio manager does not create a second charge of the same type. Lock-up changes apply only to new deposits after the change.
{% endhint %}

Network gas, DEX or aggregator execution fees, and slippage are market execution costs and are not included in the portfolio fees above. Actual accrual is determined by contract parameters, current NAV, high-water-mark records and subscription/redemption status.

## Ecosystem points {#points}

The points system records ecosystem participation and contribution, including early participation, community feedback, asset retention, portfolio allocation, strategy issuance, research content and ecosystem collaboration.

Points can be used for product benefits, fee discounts, feature access, event eligibility and governance weight. Specific benefits, snapshot mechanics and redemption rules are subject to official announcements.

## Ecosystem incentives {#reward}

Owl plans to expand creator support and ecosystem incentives over time, taking into account strategy quality, long-term performance, research contributions and ecosystem collaboration.

Incentive formats, eligibility and rollout timing will be introduced in line with ecosystem development and will be subject to future official announcements.

{% hint style="info" %}
Pool parameters, risk thresholds, investment stages and allocation limits may be adjusted based on operating conditions and are subject to official announcements. Platform co-investment is not an endorsement or guarantee of future performance.
{% endhint %}
