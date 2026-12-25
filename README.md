# Public x402 OpenAPI metadata

`openapi.json` is generated public endpoint metadata for the WWV public-safe x402 intelligence endpoints hosted through Bankr x402 Cloud.

This repository intentionally contains no credentials, no private payout configuration, no API keys, and no payment recipient secrets. The only EVM-shaped address in the specification is the public wallet namespace already visible in deployed endpoint URLs.

## Endpoint catalog

| endpoint | price USDC | purpose |
| --- | ---: | --- |
| [`air-cargo-hub-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/air-cargo-hub-pulse) | 0.005 | Live multi-hub air-cargo activity pulse across Memphis, Louisville, Cincinnati, Anchorage, Leipzig/Halle, and Hong Kong using public aircraft positions to count cargo-operator traffic, low-altitude arrival/departure activity, operators, and aircraft types. |
| [`bab-mandeb-chokepoint-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/bab-mandeb-chokepoint-pulse) | 0.02 | Bab el-Mandeb/Red Sea maritime chokepoint pulse combining 24h oil/gas flow, live Red Sea/Gulf of Aden vessel traffic, northbound/southbound crossings, deadweight exposure, and week-over-week flow trend into a structured Suez-route risk snapshot. |
| [`crypto-derivatives-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/crypto-derivatives-pulse) | 0.02 | Crypto derivatives positioning pulse combining Edge or Not CC BY 4.0 cross-exchange perpetual funding spreads, liquidation imbalance, and open-interest-by-exchange concentration into a structured risk snapshot with execution-risk warnings. |
| [`crypto-income-scan`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/crypto-income-scan) | 0.01 | Evidence-gated cross-market scan of crypto-paid software bounties and machine-work opportunities, with competition, staleness, eligibility, verification-degradation, liquidity, licensing, bond, KYC, and payout-contingency warnings. |
| [`geospatial-incident-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/geospatial-incident-pulse) | 0.01 | Cross-source geospatial incident awareness snapshot combining global USGS magnitude 4.5+ earthquakes, NOAA/NWS active U.S. |
| [`grid-fuel-mix-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/grid-fuel-mix-pulse) | 0.01 | Commercial-reuse-limited generation fuel-mix pulse combining official ERCOT, CAISO, and Elexon public data into normalized MW output, renewable/fossil/storage/import shares, and coarse operating-state labels. |
| [`grid-scarcity-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/grid-scarcity-pulse) | 0.02 | Commercial-reuse-limited electricity scarcity pulse combining official ERCOT committed-capacity/demand and CAISO demand/net-demand ramps into normalized reserve, forecast-error, renewable-reduction, and ramp diagnostics. |
| [`grid-weather-risk-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/grid-weather-risk-pulse) | 0.01 | NOAA/NWS-powered U.S. grid weather-risk pulse that maps active weather alerts into approximate ERCOT, CAISO, MISO, PJM, NYISO, ISO-NE, and SPP screening diagnostics using only open government data. |
| [`hormuz-chokepoint-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/hormuz-chokepoint-pulse) | 0.02 | Strait of Hormuz energy-chokepoint pulse combining 24h oil-flow estimates, inbound/outbound vessel crossings, live in-strait traffic, transit-path distribution, and Fujairah/STS bypass mitigation into a structured risk snapshot. |
| [`ofac-sanctions-screen`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/ofac-sanctions-screen) | 0.01 | Official OFAC SDN plus consolidated non-SDN exact-match sanctions-screening aid for crypto wallet addresses and names, with publication metadata, batch screening up to 10 queries, explicit limitations, and no clearance or legal-compliance claim. |
| [`power-market-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/power-market-pulse) | 0.01 | Commercial-reuse-limited power-market pulse combining official ERCOT, CAISO, and Elexon public market data into structured hub-price, congestion, imbalance, and scarcity diagnostics with required attribution. |
| [`us-port-logistics-pulse`](https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437/us-port-logistics-pulse) | 0.005 | US container-port logistics pulse combining machine-readable LA/Long Beach, NY/NJ, and Savannah stage-level congestion, vessel-queue, container-dwell, rail, road-index, and import-volume records with required upstream attribution. |

## Use

Canonical machine-readable specification: [`openapi.json`](./openapi.json)

Stable raw URL:

```text
https://raw.githubusercontent.com/Thpow/x402-openapi/main/openapi.json
```

Unpaid requests should return HTTP 402 with x402 v2 payment metadata. Agents should treat these as evidence endpoints, not financial/legal/compliance advice.
