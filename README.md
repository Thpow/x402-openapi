# Public x402 OpenAPI metadata

`openapi.json` is generated public endpoint metadata for the WWV public-safe x402 intelligence endpoints hosted through Bankr x402 Cloud.

This repository intentionally contains no credentials, no private payout configuration, no API keys, and no payment recipient secrets. The only EVM-shaped address in the specification is the public wallet namespace already visible in deployed endpoint URLs.

Regenerate and validate from the private implementation repository before updating:

```bash
X402_WALLET_NAMESPACE=<public-deployed-wallet-namespace> node prepare-openapi.mjs
python3 validate_public_openapi.py openapi.x402.json
```

Stable raw URL after push:

```text
https://raw.githubusercontent.com/Thpow/x402-openapi/main/openapi.json
```
