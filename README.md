# Samuele

Independent builder and architect working on Ethereum self-custody and post-quantum cryptography. Author of [Draft EIP-8592](https://github.com/ethereum/EIPs/pull/13061) (Frame-Scoped SSTORE Write Firewall) and [Draft ERC-8569](https://github.com/ethereum/ERCs/pull/2400) (Threshold Quorum Verifiers). Open to grants, funded R&D collaborations, and product or protocol roles.

## Main projects

- **[glaux](https://github.com/glaux-eth/glaux)** `v0.14.0` — Personal EVM smart account with one `CREATE2` address across chains, FIPS 205 `SLH-DSA` recovery authority, and an offline recovery web app with log-free capsules ([`@glaux-eth/sdk`](https://www.npmjs.com/package/@glaux-eth/sdk), unaudited, 4 Sepolia testnets).
- **[pq-stark-prover](https://github.com/glaux-eth/pq-stark-prover)** `v1.2.0` — Transparent hash-based STARK prover and EVM verifier across 6 signature schemes, `Fp4Compact128 V2` within Osaka's `16.78M` gas cap, 128 `SLH-DSA` signatures in [one Mainnet tx](https://etherscan.io/tx/0x7cd002451fa8a1f11860d078981096d83e86a76acc7f07d5939ed9c300690a32), and Zero-DKG STARK Quorums ([ERC-8569](https://ethereum-magicians.org/t/erc-8569-threshold-quorum-verifiers/30833)).
- **[attest](https://github.com/bernalli/attest)** `v0.9.8` — Self-contained cryptographic proof-of-purchase receipts verifiable offline ([browser verifier](https://attest-receipts.org/)).
- **[pors-s1](https://github.com/bernalli/pors-s1)** `v0.1.0` — Limited-use stateless hash-based signature scheme with compact signatures and configurable hash instantiations for commodity hardware and the EVM (experimental, unaudited).

## In development (not yet public)

- **Minerva** — Self-custodial EVM smart wallet for iOS.

## Other works

- **[eip-sprotect-bench](https://github.com/bernalli/eip-sprotect-bench)** — Draft `EIP-8592` (`SPROTECT`) spec, vectors, and `revm` bench.
- **[slh-dsa-verifier](https://github.com/glaux-eth/slh-dsa-verifier)** `v0.2.0` — `2,058 B` zero-storage FIPS 205 `SLH-DSA-128s` Solidity verifier.
- **[leansphincs-verifier](https://github.com/glaux-eth/leansphincs-verifier)** `v0.1.0` — `5,692 B` Keccak `leanSPHINCS-160` EVM verifier (`93.1k` gas).
- **[fips205-evm-bench](https://github.com/glaux-eth/fips205-evm-bench)** — FIPS 205 EVM conformance and gas suite (`180` vectors).
- **[pq-evm-integrations](https://github.com/bernalli/pq-evm-integrations)** — Standalone PQ EVM adapters for Safe, `ERC-4337`, and bridges.
- **[wdk-wallet-evm-pq](https://github.com/bernalli/wdk-wallet-evm-pq)** — FIPS 205 `SLH-DSA` module for Tether WDK and Safe `ERC-7913`.
- **[balanced-fors](https://github.com/bernalli/balanced-fors)** — Signer-side Balanced-FORS occupancy benchmarks for `leanSPHINCS`.
- **[TopNV](https://github.com/bernalli/TopNV)** `v1.2.10` — Hides the MacBook notch in a black menu bar and rounds screen corners.
- **[monoPods](https://github.com/bernalli/monoPods)** `v1.1.3` — Switches Mac audio to mono with one AirPod and back to stereo with two.
- **[parcel-tracker-bot](https://github.com/bernalli/parcel-tracker-bot)** `v0.4.2` — Self-hosted Telegram parcel tracker across 24+ couriers.
- **[price-tracker-bot](https://github.com/bernalli/price-tracker-bot)** `v1.13.2` — Self-hosted Telegram bot for multi-site price alerts.

Support my work through [GitHub Sponsors](https://github.com/sponsors/bernalli).
