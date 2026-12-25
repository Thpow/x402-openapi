# x402-openapi

Public OpenAPI 3.1 specification for the WWV x402 intelligence endpoints.

- Canonical specification: [`openapi.x402.json`](./openapi.x402.json)
- Protocol: x402 v2 paid HTTP APIs
- Payment asset/network: USDC on Base (`eip155:8453`)
- Endpoint host: Bankr x402 Cloud
- Public host namespace: `https://x402.bankr.bot/0x5054cdba62bab753eb1de70d03ed82ba8d334437`

This repository intentionally contains only public API metadata. It does not contain payout configuration, credentials, private keys, or wallet secrets. An unpaid request is expected to return HTTP 402; payment settlement and endpoint behavior are validated separately before any paid use.
