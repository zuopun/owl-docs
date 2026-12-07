# Product Features

Investors can discover portfolios, follow creators and manage holdings in Owl. Creators can set up portfolios and use the management console. Open developer interfaces are planned.

{% hint style="warning" %}
**Interface illustrations**

These screenshots show the Chinese-language OWL 2.2 local demo. Portfolio returns, assets under management (AUM), holdings, orders and account records are illustrative. They do not represent actual performance or a promise of returns. Public market quotes in the trading workspace illustrate the workflow.
{% endhint %}

{% hint style="info" %}
**Trading and information boundaries**

The management console demonstrates how to prepare, review and record orders. Users or creators initiate actual transactions through wallets or authorized contracts. Owl does not place, match or route orders on their behalf. AI explanations and comparisons of candidate portfolios are available on request. Owl does not proactively send personalized investment advice.
{% endhint %}

## Discover and invest {#discover-invest}

The home page features selected portfolios. In Explore, users can filter by network or search by portfolio name, share token symbol, theme, creator or asset symbol. The list can be sorted by AUM, period return or creation date and displays maximum drawdown and risk ratings for comparison.

The portfolio detail page switches between NAV per share and total assets. It also shows a returns calendar, holdings, activity, trades and portfolio information. Eligible users can use the deposit control to preview the amount and estimated shares, then review their own shares and transactions in My Account.

![OWL 2.2 home page showing themed navigation and featured portfolios](../.gitbook/assets/owl-create-home.png)

*Home · Featured portfolios · Local demo*

![Explore page with network filtering, sorting and a portfolio comparison table](../.gitbook/assets/owl-create-explore.png)

*Explore · Network filtering, sorting and portfolio metrics · Local demo*

![Portfolio detail with a NAV-per-share chart and deposit form](../.gitbook/assets/owl-create-strategy.png)

*Portfolio detail · NAV per share, detail tabs and deposit form · Local demo*

## Follow creators {#follow-creators}

The Chinese interface labels creators 主理人. The directory offers Popular Creators, All Creators and Following views. It displays creator profiles, selected portfolios, follower counts and AUM.

Investors can use the Following view to find a creator’s portfolios and activity. Investors decide whether to deposit. Following a creator does not allocate funds or automatically copy trades.

![Creator directory showing follow controls, selected portfolios and AUM](../.gitbook/assets/owl-create-creators.png)

*Creator directory · Browsing, following and selected portfolios · Local demo*

## Create and manage {#create-manage}

Creating a portfolio takes four steps. Trading scope is optional, with choices for spot-focused, U.S. equity-focused, derivatives-focused and mixed portfolios. The operating network determines the payment token.

1. **Select the trading market.** Choose the trading scope and operating network, then review the corresponding payment token.
2. **Edit portfolio information.** Enter a name, share token symbol, theme tags and icon. Add a description or complete the optional risk questionnaire.
3. **Set portfolio parameters.** Configure access conditions, fees, the lock-up period and the minimum deposit.
4. **Review and publish.** Check the portfolio information and parameters, then connect a wallet when prompted and submit it for publication.

The creator console includes Trading Workspace, Trading Records, Rules, Fee Shares, Holders and Strategy Details. The workspace shows quotes, candlestick charts, order books and recent market trades for spot and perpetual markets. It provides order previews and views of portfolio positions, orders and fills. Public market data comes from Binance USDC spot markets and Hyperliquid perpetual markets. The demo simulates orders, fills and positions in a local ledger.

![Four-step creation flow showing trading scope, operating networks and a portfolio summary](../.gitbook/assets/owl-create-create.png)

*Create a portfolio · Four steps, market selection and portfolio summary · Local demo*

![Creator trading workspace showing the market area, order form and management tabs](../.gitbook/assets/owl-create-manage.png)

*Creator console · Market data, order entry and portfolio management · Local demo*

## Assets and account {#asset-center}

The Assets page shows total assets, invested principal, total profit or loss, and return. Users can switch the asset chart by date range and portfolio.

- From the holdings table, users can deposit into a portfolio, redeem shares or move a position to another portfolio.
- Before confirming a migration, users can review the amount, fees and networks. Same-chain migrations redeem shares and redeposit the proceeds. Cross-chain migrations also involve bridging and network switching.
- Transaction history distinguishes deposits, redemptions and migrations, with amounts, status and transaction hashes where available.

![Assets overview showing the account chart, metrics, holdings and transaction history](../.gitbook/assets/owl-create-assets.png)

*Assets overview · Asset history, holdings and transaction records · Local demo*

## Owl intelligence {#owl-intelligence}

The Activity page filters portfolio trades, rebalances and risk-control events by agent, with timestamps and changes in the assets involved. Users can open an event’s AI explanation or request analysis of NAV, holdings and asset trends from the portfolio detail or Assets pages.

- Analysis helps explain changes, concentration and risk exposures. Users can request comparisons of candidate portfolios and their metrics.
- Agents support research, explanations and trade preparation. Wallet access, signing and asset transfers remain outside agent permissions.

![Activity page with agent filtering, portfolio events and AI explanation controls](../.gitbook/assets/owl-create-dynamics.png)

*Activity · Filters, event records and AI explanation controls · Local demo*

## Open access {#open-access}

The planned open platform will give applications, wallets, decentralized exchanges (DEXs) and financial markets a consistent way to integrate using a unified product identifier, asset model, quote (Quote), call interfaces and lifecycle records. The work is in planning and interface design. Owl has yet to release a public SDK package or mainnet integration endpoint.

- API and SDK: product creation, discovery, quoting and lifecycle management.
- Contracts and Router: transaction call boundaries invoked by external wallets, applications or authorized contracts.
- Agent and MCP: product discovery, Quote requests and operation preparation.

![Owl open platform architecture](../.gitbook/assets/open-platform-architecture.svg)

*Open platform · product definitions, call boundaries and external entry points*
