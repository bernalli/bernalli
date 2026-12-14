# Samuele

Independent developer focused on self-custodial cryptography, offline-verifiable formats, and focused native tools.

## Main projects

- **[glaux](https://github.com/glaux-eth/glaux)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.9.0`, unaudited, testnets only) — A personal 2-of-3 or 2-of-4 EVM smart account with the same `CREATE2` address across networks, no seed phrase, opt-in `ERC-7579` extensibility, and FIPS 205 `SLH-DSA-SHA2-128s` post-quantum authority (either as a dormant reserve with chain-agnostic `MIGRA` or as a native post-quantum-only birth). Includes a TypeScript SDK (`@glaux-eth/sdk`), independent recovery tooling, offline address verifier, Python oracle, and full specification.
- **[slh-dsa-verifier](https://github.com/glaux-eth/slh-dsa-verifier)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.1.0`, unaudited) — Standalone, account-agnostic FIPS 205 `SLH-DSA-SHA2-128s` verifier in Solidity (`2,058` bytes deployed, `127` SLOC, zero storage), byte-identical on Prague and Osaka, with ACVP vector coverage and minimal integration examples for Safe, EIP-7702, ERC-7579, and precompile fallback.
- **[fips205-evm-bench](https://github.com/glaux-eth/fips205-evm-bench)** ([`@glaux-eth`](https://github.com/glaux-eth)) — Reproducible differential conformance and gas benchmark suite (`140` vectors, `1,260` comparisons across Prague and Osaka, zero unexplained disagreements, plus `68` EIP-8538 vectors) comparing pure-Solidity `SLH-DSA-SHA2-128s` verification against Circle Arc's precompile interface and draft `EIP-8538`.
- **[attest](https://github.com/bernalli/attest)** (`v0.9.8`, experimental, unaudited) — Cryptographic proof-of-purchase format with a Python reference implementation (`attest-receipts`), independent TypeScript verifier (`attest-verifier`), and [browser verifier](https://attest-receipts.org/): merchants sign receipts into self-contained files that buyers keep with issuer key material and anyone can verify offline, even after the store closes.

## In development (not yet public)

- **Minerva** — A self-custodial EVM smart wallet for iOS.

## Other public tools

- **[TopNV](https://github.com/bernalli/TopNV)** (`v1.2.10`, Swift) — Lightweight macOS utility that blends the display notch into a black menu bar and rounds screen corners.
- **[monoPods](https://github.com/bernalli/monoPods)** (`v1.1.3`, Swift) — Native macOS audio utility that switches output to mono with one AirPod in and restores stereo with both.
- **[parcel-tracker-bot](https://github.com/bernalli/parcel-tracker-bot)** (`v0.4.1`, Python) — Self-hosted Telegram parcel tracker with carrier auto-detection, offline-geocoded route maps, web dashboard and JSON API, customer tracking pages, and a plugin architecture.
- **[price-tracker-bot](https://github.com/bernalli/price-tracker-bot)** (`v1.13.2`, Python) — Self-hosted Telegram price monitor with a plugin architecture, auto-quarantine, and built-in observability.

Support my work through [GitHub Sponsors](https://github.com/sponsors/bernalli).
