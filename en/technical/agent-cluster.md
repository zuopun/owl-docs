# Agent Architecture

Owl’s multi-agent architecture breaks market analysis, portfolio research and trade preparation into tasks with verifiable outputs.

The architecture assigns data, analysis, configuration and preparation tasks to specialized agents while maintaining traceability of permissions, risk and outputs. Agents cannot access user wallets, sign transactions or transfer assets.

## Control plane and data plane {#control-data-plane}

| Plane | Core capability | Key constraint |
| --- | --- | --- |
| **Data plane** | Market data, on-chain events, position snapshots, sentiment and research; vector retrieval and structured metric queries. | Data must carry timestamps, source and version. Stale or anomalous data cannot enter trade preparation. |
| **Reasoning plane** | Task decomposition, portfolio analysis, risk attribution, candidate generation and explanation. | Model output is treated as untrusted input and must pass schema validation and policy evaluation. |
| **Tool plane** | Typed tools for market queries, portfolio reads, risk calculation, Quote requests and execution simulation. | Tools are registered with least privilege and log inputs, outputs and latency per call. |
| **Control plane** | Policy Guard, limits, slippage thresholds, risk budgets and human review. | Every trade proposal passes deterministic policy checks; the model cannot bypass controls. |
| **Audit plane** | Trace IDs, prompt/tool logs, model versions, result snapshots and approval records. | Retain records for review, attribution and audit. |

## Action validation pipeline {#action-pipeline}

```
Model proposal
  → JSON Schema validation
  → Asset / amount / permission checks
  → Price freshness and slippage simulation
  → Policy Guard decision
  → Human confirmation
  → Wallet / Authorized Contract
  → Execution receipt and audit event
```

Agents may emit structured proposals only and may not construct unvalidated signing requests. If a quote expires, simulation deviates or permissions do not match, the pipeline terminates with an explainable error.

## Market intelligence cluster {#market-intelligence}

Monitors on-chain transactions, market prices, social sentiment and technical indicators; performs data cleaning, event detection, anomaly detection and research-report generation to provide a unified information base for portfolio research.

## Portfolio research cluster {#portfolio-advisory}

Conducts asset risk assessment, portfolio construction, stress testing and candidate allocation research. Agents coordinate across risk budget, liquidity and return objectives, producing non-personalized research only after a user-initiated query.

## Trade preparation cluster {#autonomous-execution}

Prepares strategy definitions, order parameters, risk controls, performance attribution and return processing. Trade proposals require creator review and submission through the creator’s wallet or authorized contract. Owl does not execute, match or route trades on behalf of users.

## Operating layers {#agent-layers}

| Layer | Responsibility | Output |
| --- | --- | --- |
| **Data** | Aggregate market, on-chain event, position and transaction data. | Unified, traceable data snapshots. |
| **Research** | Event detection, portfolio analysis, stress testing and candidate allocation research. | Structured research and risk commentary. |
| **Orchestration** | Coordinate agent tasks, context, tool calls and output merging. | Explainable analysis chains. |
| **Trade preparation** | Generate quotes, order parameters and rebalancing proposals. | Draft operations for creator or user review. |
| **Policy and risk** | Validate permissions, risk budgets, slippage and asset limits. | Allow, reject or escalate for manual review. |
| **Audit** | Record inputs, outputs, tool calls and final state. | Queryable audit trails. |

## Failure semantics {#failure-semantics}

| Failure | System behavior |
| --- | --- |
| Stale market or on-chain data | Reject executable proposals and return data timestamps and missing inputs. |
| Expired quote or price deviation | Re-quote; terminate when thresholds cannot be met. |
| Permission or limit mismatch | Policy Guard rejects the proposal; no wallet request is issued. |
| Simulation inconsistent with expectations | Block submission and require recalculation. |
| User rejects signature | Retain the draft and audit record; no on-chain state changes. |
| On-chain outcome unknown | Move to pending state and reconcile through the indexer and receipt. |

## Design principles {#agent-principles}

- Specialization: distinct agents own independent capability modules.
- Collaborative reasoning: multiple agents address complex market and portfolio tasks.
- Permission isolation: analysis, research, trade preparation and authorization use distinct boundaries.
- Human review: all trade proposals require creator or user confirmation before wallet or contract submission.
- Continuous evaluation: outcomes feed the next observation, attribution and optimization cycle.
- Auditability: key actions, tool calls and outcomes remain traceable and reviewable.
