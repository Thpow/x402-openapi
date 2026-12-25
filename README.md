# Public x402 OpenAPI metadata

`openapi.json` is generated public endpoint metadata for the WWV public-safe x402 intelligence endpoints hosted through Bankr x402 Cloud.

This repository intentionally contains no credentials, no private payout configuration, no API keys, and no payment recipient secrets. The only EVM-shaped address in the specification is the public wallet namespace already visible in deployed endpoint URLs.

## Endpoint catalog

| endpoint | price USDC | purpose |
| --- | ---: | --- |
| [`air-cargo-hub-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/air-cargo-hub-pulse) | 0.005 | GET; no required input. Optional detail=false compacts the JSON response. Air cargo hub activity intelligence for aviation logistics, freight-capacity monitoring, and supply-chain research: live multi-hub activity across Memphis, Louisville, Cincinnati, Anchorage, Leipzig/Halle, and Hong Kong using public aircraft positions to count cargo-operator traffic, low-altitude arrival/departure activity, operators, and aircraft types. |
| [`bab-mandeb-chokepoint-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/bab-mandeb-chokepoint-pulse) | 0.02 | GET; no required input. Optional detail=false compacts the JSON response. Bab el-Mandeb and Red Sea shipping risk intelligence for maritime logistics, energy-route monitoring, and supply-chain research: 24h oil/gas flow, live Red Sea/Gulf of Aden vessel traffic, northbound/southbound crossings, deadweight exposure, and week-over-week flow trend in a structured Suez-route risk snapshot. |
| [`base-usdc-receipt-verify`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/base-usdc-receipt-verify) | 0.005 | GET with required hash=0x… Base transaction hash. Optional pay_to, min_amount_atomic, and min_confirmations verify exact payment criteria. Base USDC receipt verification for agents: independently checks canonical Base USDC Transfer events, recipient, amount, successful execution, chain ID, and confirmations using read-only public chain evidence. |
| [`crypto-derivatives-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/crypto-derivatives-pulse) | 0.005 | GET; no required input. Optional detail=false compacts the JSON response and optional coin=BTC/ETH/etc selects asset-specific rows. Crypto derivatives market intelligence for funding-rate, liquidation, and open-interest research: Edge or Not CC BY 4.0 cross-exchange perpetual funding spreads, liquidation imbalance, and open-interest-by-exchange concentration in a structured risk snapshot with risk warnings. Direct Kraken/OKX/Deribit feeds and options analytics are intentionally omitted. |
| [`crypto-income-scan`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/crypto-income-scan) | 0.01 | GET; no required input. Optional source and include_excluded query filters are documented in OpenAPI. Crypto income opportunity scan for agents and developers: evidence-gated cross-market review of crypto-paid software bounties and machine-work opportunities, with competition, staleness, eligibility, verification, liquidity, licensing, bond, KYC, and payout warnings. Rows are grouped by source because native reward units differ; no Coinbase market data or fiat conversion is used. |
| [`geospatial-incident-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/geospatial-incident-pulse) | 0.005 | GET; no required input. Optional detail=false compacts the JSON response. Geospatial incident intelligence for risk monitoring, situational awareness, and public-safety research: global USGS magnitude 4.5+ earthquakes, NOAA/NWS active U.S. weather alerts, and NASA EONET open natural events normalized into cross-source incident diagnostics. |
| [`grid-fuel-mix-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/grid-fuel-mix-pulse) | 0.005 | GET; no required input. Optional iso=ERCOT\|CAISO\|ELEXON-GB filters the JSON response. Electricity generation fuel-mix intelligence for power-market research, renewable-energy analysis, and grid-carbon screening: official ERCOT, CAISO, and Elexon public data normalized into MW output, renewable/fossil/storage/import shares, and coarse operating-state labels with required source attribution. MISO/NYISO are intentionally omitted. |
| [`grid-scarcity-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/grid-scarcity-pulse) | 0.01 | GET; no required input. Optional iso=ERCOT\|CAISO filters the JSON response. Electricity scarcity and grid-stress intelligence for power-market risk research, reserve-margin monitoring, and energy operations screening: official ERCOT committed-capacity/demand and CAISO demand/net-demand ramps normalized into reserve, forecast-error, renewable-reduction, and ramp diagnostics with required source attribution. MISO is intentionally omitted. |
| [`grid-weather-risk-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/grid-weather-risk-pulse) | 0.01 | GET; no required input. Optional region=ALL\|ERCOT\|CAISO\|MISO\|PJM\|NYISO\|ISONE\|SPP and detail=false filter/compact JSON. Grid weather-risk intelligence for energy operations, power-market research, and weather-driven grid screening: NOAA/NWS active weather alerts mapped into approximate ERCOT, CAISO, MISO, PJM, NYISO, ISO-NE, and SPP screening diagnostics using only open government data. |
| [`hormuz-chokepoint-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/hormuz-chokepoint-pulse) | 0.02 | GET; no required input. Optional detail=false compacts the JSON response. Strait of Hormuz shipping and energy-chokepoint risk intelligence for maritime logistics, oil-flow monitoring, and supply-chain research: 24h oil-flow estimates, inbound/outbound vessel crossings, live in-strait traffic, transit-path distribution, and Fujairah/STS bypass mitigation in a structured risk snapshot. Sanctioned-vessel matching is intentionally omitted. |
| [`ofac-sanctions-screen`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/ofac-sanctions-screen) | 0.01 | GET JSON sanctions screening. Use query=<wallet or name>, or queries=<comma-separated up to 10>; detail=false compacts matches. OFAC sanctions-screening aid for crypto wallets, compliance review, and sanctions-risk research: official OFAC SDN plus consolidated non-SDN exact-match screening for wallet addresses and names, with publication metadata, batch screening up to 10 queries, explicit limitations, and no clearance or legal-compliance claim. |
| [`power-market-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/power-market-pulse) | 0.01 | GET; no required input. Optional iso=ERCOT\|CAISO\|ELEXON-GB filters the JSON response. Wholesale power-market intelligence for electricity market research, grid analytics, congestion monitoring, and energy-risk screening: official ERCOT, CAISO, and Elexon public market data in structured hub-price, congestion, imbalance, and scarcity diagnostics with required source attribution. MISO/SPP/NYISO are intentionally omitted. |
| [`us-port-logistics-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/us-port-logistics-pulse) | 0.005 | GET; no required input. Optional port=la-long-beach\|new-york-new-jersey\|savannah filters JSON. US container-port congestion intelligence for logistics, shipping, import planning, and supply-chain risk research: machine-readable LA/Long Beach, NY/NJ, and Savannah stage-level congestion, vessel-queue, container-dwell, rail, road-index, and import-volume records with required upstream attribution. |
| [`weather-forecast-brief`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/weather-forecast-brief) | 0.002 | GET with required lat and lon decimal coordinates. Optional hours=1..48 controls forecast length, default 24. Machine-readable point weather forecast for agents: MET Norway hourly forecast, UTC daily aggregates, precipitation/wind/temperature operational flags, and NOAA/NWS point alerts where applicable, with attribution and explicit limitations. |


## Use

Canonical machine-readable specification: [`openapi.json`](./openapi.json)

Stable raw URL:

```text
https://raw.githubusercontent.com/Thpow/x402-openapi/main/openapi.json
```

Bazaar-style x402 resource manifest: [`.well-known/x402.json`](./.well-known/x402.json)

```text
https://raw.githubusercontent.com/Thpow/x402-openapi/main/.well-known/x402.json
```

The manifest repeats only public endpoint/payment metadata already visible in the live unpaid 402 challenges. It does not contain credentials or downstream payout configuration.

Unpaid requests should return HTTP 402 with x402 v2 payment metadata. Agents should treat these as evidence endpoints, not financial/legal/compliance advice.
