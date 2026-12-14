# Samuele

Independent developer focused on self-custodial cryptography, offline-verifiable formats, and focused native tools.

## Main projects

- **[glaux](https://github.com/glaux-eth/glaux)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.9.0`) — Personal 2-of-3 or 2-of-4 EVM smart account with the same `CREATE2` address across networks, no seed phrase, opt-in `ERC-7579` extensibility, and FIPS 205 `SLH-DSA-SHA2-128s` post-quantum authority (dormant reserve with chain-agnostic `MIGRA` or native post-quantum-only birth) running on today's EVM with no hard fork required. Includes [`@glaux-eth/sdk`](https://www.npmjs.com/package/@glaux-eth/sdk), independent recovery tooling, offline address verifier, `Poseidon2DeepFriBatchVerifier`, opt-in same-address EOA-to-PQ migration modules for draft `EIP-7851`/`EIP-8151`, Python oracle, and full specification.
- **[pq-stark-prover](https://github.com/glaux-eth/pq-stark-prover)** ([`@glaux-eth`](https://github.com/glaux-eth) · Rust & Solidity) — Zero-dependency Rust STARK prover (`Goldilocks`, `Poseidon2-8`, 62-column AIR for stateless `P2SPX-C-GL8-128s`, `~0.7 ms` native verify) and on-chain Solidity verifier (`P2SpxBatchVerifier` `14,264 B` + pinned `P2SpxAirEval` `9,482 B`, Prague/Osaka byte-identical, `70/70` Foundry tests including ERC-4337 v0.7 E2E) with zero pairings and zero trusted setup.
- **[slh-dsa-verifier](https://github.com/glaux-eth/slh-dsa-verifier)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.1.0`) — Standalone, zero-dependency FIPS 205 `SLH-DSA-SHA2-128s` verifier in Solidity (`2,058` bytes runtime, zero storage, `SHA-256` precompile only), byte-identical on Prague and Osaka, with NIST ACVP vector coverage and minimal integration examples for Safe, EIP-7702, ERC-7579, and precompile fallback.
- **[fips205-evm-bench](https://github.com/glaux-eth/fips205-evm-bench)** ([`@glaux-eth`](https://github.com/glaux-eth)) — Reproducible differential conformance and gas benchmark suite (`140` vectors, `1,260` comparisons across Prague and Osaka, zero unexplained disagreements, `68` EIP-8538 vectors, plus opt-in external comparisons) comparing pure-Solidity `SLH-DSA-SHA2-128s` verification against Circle Arc's precompile interface and draft `EIP-8538`.

## In development (not yet public)

- **Minerva** — A self-custodial EVM smart wallet for iOS.

## Other public projects

- **[attest](https://github.com/bernalli/attest)** (`v0.9.8`) — Cryptographic proof-of-purchase format with a Python reference implementation (`attest-receipts`), independent TypeScript verifier (`attest-verifier`), and [browser verifier](https://attest-receipts.org/): merchants sign receipts into self-contained files that buyers keep with issuer key material and anyone can verify offline, even after the store closes.
- **[TopNV](https://github.com/bernalli/TopNV)** (`v1.2.10`, Swift) — Lightweight macOS utility that blends the display notch into a black menu bar and rounds screen corners.
- **[monoPods](https://github.com/bernalli/monoPods)** (`v1.1.3`, Swift) — Native macOS audio utility that switches output to mono with one AirPod in and restores stereo with both.
- **[parcel-tracker-bot](https://github.com/bernalli/parcel-tracker-bot)** (`v0.4.1`, Python) — Self-hosted Telegram parcel tracker with carrier auto-detection, offline-geocoded route maps, web dashboard and JSON API, customer tracking pages, and a plugin architecture.
- **[price-tracker-bot](https://github.com/bernalli/price-tracker-bot)** (`v1.13.2`, Python) — Self-hosted Telegram price monitor with a plugin architecture, auto-quarantine, and built-in observability.

Support my work through [GitHub Sponsors](https://github.com/sponsors/bernalli).
