# Samuele

Independent builder & architect working on Ethereum self-custody and post-quantum primitives. Open to grants, funded R&D collaborations, and product/protocol roles.

## Main projects

- **[glaux](https://github.com/glaux-eth/glaux)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.12.0`) — Personal **2-of-3 or 2-of-4 EVM smart account**. Replace lost devices and revoke keys across chains at the same `CREATE2` address, even if your wallet vendor disappears. Runs on today's EVM without a hard fork, seed phrase, MPC or admin.

    **One-transaction recovery** on untouched L2s when the public history fits, with `0 B` of private backup. Use stateless FIPS 205 `SLH-DSA` as a dormant reserve for `MIGRA`, or start post-quantum-only with `n = 0`. Only holders can authorize post-quantum upgrades. An eight-slot firewall protects core storage during calls to opt-in `ERC-7579` modules. Holders can unplug modules in `O(1)`.

    TypeScript SDK with two runtime dependencies, offline Python verifier using only the standard library, and reference tooling for `EIP-7851`, `EIP-8151` and `EIP-8141`. The frozen `v0.6.0` core is live on four Sepolia testnets, unaudited and marked `canonical: false`.

- **[pq-stark-prover](https://github.com/glaux-eth/pq-stark-prover)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.4.0` · Rust & Solidity) — Verified **128 FIPS 205 `SLH-DSA` signatures in one Ethereum Mainnet transaction at 38,277 gas per signature**. That is `4,899,342` gas total, `105,842 B` signed RLP and a `101.42`-bit classical Johnson soundness bound.

    Hash-only recursive STARK prover and Solidity verifier with no pairings, trusted setup or `crates.io` dependencies. The [Zero-DKG STARK Quorum](https://ethresear.ch/t/zero-dkg-hash-only-post-quantum-threshold-quorums-on-todays-evm-4-69m-gas-t-5-break-even/26464) supports up to 128 signers and projects lower gas than direct verification from five signers. Includes a Safe `9-of-12` adapter for proposed [`IQuorumVerifier`](https://ethereum-magicians.org/t/proposal-for-a-threshold-quorum-verifier-interface-iquorumverifier/30833) `0xcf61b5e4`.

- **[slh-dsa-verifier](https://github.com/glaux-eth/slh-dsa-verifier)** ([`@glaux-eth`](https://github.com/glaux-eth) · `v0.1.0`) — Standalone Pure FIPS 205 `SLH-DSA-SHA2-128s` verifier in Solidity with **2,058 bytes of runtime code** across 127 source lines. Uses zero storage and only the SHA-256 precompile. Same bytecode on Prague and Osaka.

    NIST ACVP test vectors and examples for Safe, `EIP-7702` and `ERC-7579`. The main branch adds an `ERC-7913` adapter and **SLH-DSA Capability Fragments** for off-chain subtree session keys with no enrollment transactions.

- **[fips205-evm-bench](https://github.com/glaux-eth/fips205-evm-bench)** ([`@glaux-eth`](https://github.com/glaux-eth)) — FIPS 205 conformance and EVM gas benchmarks. **180 vector entries, 173 distinct inputs, zero disagreements.** Valid signatures used `831,665` gas at the median. The costliest measured invalid rejection used `1,148,620` gas, `351,000` more than its matched valid input.

    Exports 108 `EIP-8538` calls, with 46 curated vectors for Ethereum Execution Spec Tests. Includes `EIP-8563` gas-ceiling analysis and a post-quantum account abstraction comparison matrix.

- **[attest](https://github.com/bernalli/attest)** (`v0.9.8`) — Cryptographic proof-of-purchase format with a Python reference implementation (`attest-receipts`), independent TypeScript verifier (`attest-verifier`), and [browser verifier](https://attest-receipts.org/): merchants sign receipts into self-contained files that buyers keep with issuer key material and anyone can verify offline, even after the store closes.

## In development (not yet public)

- **Minerva** — A self-custodial EVM smart wallet for iOS.

## Other public projects

- **[TopNV](https://github.com/bernalli/TopNV)** (`v1.2.10`, Swift) — Lightweight macOS utility that blends the display notch into a black menu bar and rounds screen corners.
- **[monoPods](https://github.com/bernalli/monoPods)** (`v1.1.3`, Swift) — Native macOS audio utility that switches output to mono with one AirPod in and restores stereo with both.
- **[parcel-tracker-bot](https://github.com/bernalli/parcel-tracker-bot)** (`v0.4.1`, Python) — Self-hosted Telegram parcel tracker with carrier auto-detection, offline-geocoded route maps, web dashboard and JSON API, customer tracking pages, and a plugin architecture.
- **[price-tracker-bot](https://github.com/bernalli/price-tracker-bot)** (`v1.13.2`, Python) — Self-hosted Telegram price monitor with a plugin architecture, auto-quarantine, and built-in observability.

Support my work through [GitHub Sponsors](https://github.com/sponsors/bernalli).
