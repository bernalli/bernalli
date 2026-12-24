# Samuele

Independent builder & architect working on Ethereum self-custody and post-quantum primitives. Author of [Draft ERC-8569](https://github.com/ethereum/ERCs/pull/2400) (Threshold Quorum Verifiers). Open to grants, funded R&D collaborations, and product/protocol roles.

## Main projects

- **[glaux](https://github.com/glaux-eth/glaux)** `v0.13.0` · No-seed EVM smart account with one `CREATE2` address across chains and FIPS 205 `SLH-DSA` post-quantum authority ([SDK](https://www.npmjs.com/package/@glaux-eth/sdk), unaudited on 4 Sepolia testnets).
- **[pq-stark-prover](https://github.com/glaux-eth/pq-stark-prover)** `v0.9.0` · 6 post-quantum signature schemes (direct ERC-8569 and recursive STARK L2), 128 `SLH-DSA` signatures in [one Mainnet tx](https://etherscan.io/tx/0x7cd002451fa8a1f11860d078981096d83e86a76acc7f07d5939ed9c300690a32) (`38,277` gas/sig), and Zero-DKG STARK Quorums ([ERC-8569](https://ethereum-magicians.org/t/erc-8569-threshold-quorum-verifiers/30833)).
- **[slh-dsa-verifier](https://github.com/glaux-eth/slh-dsa-verifier)** [`v0.2.0`](https://www.npmjs.com/package/@glaux-eth/slh-dsa-verifier) · Standalone `2,058 B`, zero-storage FIPS 205 `SLH-DSA-SHA2-128s` Solidity verifier with `ERC-7913`, ACVP vectors, and Capability Fragments.
- **[leansphincs-verifier](https://github.com/glaux-eth/leansphincs-verifier)** `v0.1.0` · Standalone `5,692 B`, zero-storage Keccak-only `leanSPHINCS-160` Solidity verifier.
- **[fips205-evm-bench](https://github.com/glaux-eth/fips205-evm-bench)** · Differential FIPS 205 conformance and EVM gas benchmark suite (`180` vectors, `EIP-8538`, `EIP-8563`, PQ-AA matrix).
- **[attest](https://github.com/bernalli/attest)** `v0.9.8` · Self-contained cryptographic proof-of-purchase receipts verifiable offline ([browser verifier](https://attest-receipts.org/)).

## In development (not yet public)

- **Minerva** · Self-custodial EVM smart wallet for iOS.

## Other public projects

- **[TopNV](https://github.com/bernalli/TopNV)** `v1.2.10` · Hides the MacBook notch in a black menu bar and rounds screen corners.
- **[monoPods](https://github.com/bernalli/monoPods)** `v1.1.3` · Switches Mac audio to mono for one AirPod and back to stereo for two.
- **[parcel-tracker-bot](https://github.com/bernalli/parcel-tracker-bot)** `v0.4.1` · Maps parcel routes and sends delivery updates on Telegram.
- **[price-tracker-bot](https://github.com/bernalli/price-tracker-bot)** `v1.13.2` · Sends Telegram alerts when a product hits your target price.

Support my work through [GitHub Sponsors](https://github.com/sponsors/bernalli).
