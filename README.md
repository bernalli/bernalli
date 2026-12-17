# Samuele

Independent developer focused on self-custodial cryptography, offline-verifiable formats, and focused native tools.

## Main projects

- **[glaux](https://github.com/glaux-eth/glaux)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.11.0`) — Personal 2-of-3 or 2-of-4 EVM smart account with the same `CREATE2` address across networks, no seed phrase, opt-in `ERC-7579` extensibility, and FIPS 205 `SLH-DSA-SHA2-128s` post-quantum authority (dormant reserve with chain-agnostic `MIGRA` or native post-quantum-only birth) running on today's EVM with no hard fork required. Frozen `v0.6.0` core live across four Tier 1 Sepolia testnets (Ethereum, Arbitrum, Base, OP Sepolia); includes `@glaux-eth/sdk`, L1→L2 trustless keystore proofs, independent recovery tooling, offline address verifier, `Poseidon2DeepFriBatchVerifier`, opt-in same-address EOA-to-PQ migration modules for draft `EIP-7851`/`EIP-8151`, Python oracle, and full specification.
- **[pq-stark-prover](https://github.com/glaux-eth/pq-stark-prover)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.3.1` · Rust & Solidity) — Transparent hash-based post-quantum recursive STARK prover (`Goldilocks` `Fp3` + `Poseidon2-W12` + `K384`, zero pairings, zero trusted setup) and on-chain Solidity verifier live on Ethereum Mainnet verifying 128 NIST FIPS 205 `SLH-DSA-SHA2-128s` signatures in one proof (`4,899,342` gas total, `38,277` gas/sig, `388/388` Prague/Osaka Foundry tests across `28` suites including a 104-case external header negative corpus).
- **[slh-dsa-verifier](https://github.com/glaux-eth/slh-dsa-verifier)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.1.0`) — Standalone, zero-dependency FIPS 205 `SLH-DSA-SHA2-128s` verifier in Solidity (`2,058` bytes runtime, zero storage, `SHA-256` precompile only), byte-identical on Prague and Osaka, live on four Tier 1 Sepolia testnets (`canonical: false`), with NIST ACVP vector coverage and minimal integration examples for Safe, EIP-7702, ERC-7579, and precompile fallback.
- **[fips205-evm-bench](https://github.com/glaux-eth/fips205-evm-bench)** ([`@glaux-eth`](https://github.com/glaux-eth)) — Reproducible differential conformance and gas benchmark suite (`180` vector entries / `173` distinct inputs, `1,620` comparison rows across Prague and Osaka, zero unexplained disagreements, `108` EIP-8538 calls (`102` distinct) plus a curated 46-vector upstream slice and opt-in external comparisons) comparing pure-Solidity `SLH-DSA-SHA2-128s` verification against Circle Arc's precompile interface and draft `EIP-8538`.
- **[attest](https://github.com/bernalli/attest)** (`v0.9.8`) — Cryptographic proof-of-purchase format with a Python reference implementation (`attest-receipts`), independent TypeScript verifier (`attest-verifier`), and [browser verifier](https://attest-receipts.org/): merchants sign receipts into self-contained files that buyers keep with issuer key material and anyone can verify offline, even after the store closes.

## In development (not yet public)

- **Minerva** — A self-custodial EVM smart wallet for iOS.

## Other public projects

- **[TopNV](https://github.com/bernalli/TopNV)** (`v1.2.10`, Swift) — Lightweight macOS utility that blends the display notch into a black menu bar and rounds screen corners.
- **[monoPods](https://github.com/bernalli/monoPods)** (`v1.1.3`, Swift) — Native macOS audio utility that switches output to mono with one AirPod in and restores stereo with both.
- **[parcel-tracker-bot](https://github.com/bernalli/parcel-tracker-bot)** (`v0.4.1`, Python) — Self-hosted Telegram parcel tracker with carrier auto-detection, offline-geocoded route maps, web dashboard and JSON API, customer tracking pages, and a plugin architecture.
- **[price-tracker-bot](https://github.com/bernalli/price-tracker-bot)** (`v1.13.2`, Python) — Self-hosted Telegram price monitor with a plugin architecture, auto-quarantine, and built-in observability.

Support my work through [GitHub Sponsors](https://github.com/sponsors/bernalli).
