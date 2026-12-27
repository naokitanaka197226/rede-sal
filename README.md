# Rede Sal (SAL) — public network

**English first.** Portuguese documentation is secondary/optional.

> **Unaudited software. This network may fail completely. Do not use
> money you cannot afford to lose.**

**Public network launched 2026-12-26 20:00 America/Sao_Paulo.**

**Public network: organic value only if market forms, no sale/promise.**

## Launch status

**Public network launched 2026-12-26 20:00 America/Sao_Paulo.**

## Launch parameters

- Network name: **Rede Sal**
- Ticker: **SAL**
- Genesis timestamp: `2026-12-26T20:00:00-03:00`
- Genesis hash:
  `512d87887a616ba4eba7542f2db14b4f3d3c97622232cec9518fdd7cdf02201f`
- Author allocation address:
  `sal1pljnzvx2kl2spx6vvgg3fjn4gsfd2n937v2ms3xzjahjzs2q9gcyqawt25q`
- Seed node (IP literal): `189.12.127.124:19726`
- Seed command: `node cliente-final/bin/rede-sal-seed.mjs`
- Publication: https://github.com/naokitanaka197226/rede-sal
- Release archive SHA-256:
  `990928a78bc34763ed23904dd930f07825bc115f37883f43e5835a7cddb92155`
- Source/manifest SHA-256: `<PENDING FINAL PUBLICATION>`
- Transport identity fingerprint: `<PENDING>`

Verify the release archive hash before running any software. **Node.js 24 required.** Each miner sets their own address: `SAL_ROLE=peer SAL_MINING_ADDRESS=sal1p... SAL_DATA_DIR=.dados-rede-sal node bin/rede-sal-seed.mjs`

## Monetary rules

- Hard cap: **21,000,000 SAL**.
- Author allocation in genesis: **1,050,000 SAL = 5%**, immediately
  spendable, with no lock. This is not a no-premine or equal-start launch.
- Mining reward: **19 SAL per block** initially.
- Halving: every **525,000 blocks**.
- Total mined after genesis: **19,950,000 SAL**.
- Target block time: **60 seconds**.
- Mined coinbase maturity: **100 blocks**.
- After emission ends, miners receive transaction fees only.

## Technical candidate

- UTXO model; no smart contracts on the main network.
- Candidate proof of work: Argon2id, 16 MiB, t=1, p=1.
- Accumulated work is uniquely defined as
  `sum(floor(2^256 / (target_i + 1)))`, including genesis.
- Wallet: 24 words, English first/default and Portuguese second/optional;
  `sal1p...` addresses.
- Coin type `2147483647` is **provisional and unregistered**.
- P2P seeds are manual IP literals only; there are no DNS seeds.
- The author will mine at launch with **exactly one ordinary computer**,
  using the same public software and rules.

## Risks and missing safeguards

Read this before participating:

- **Unaudited: no independent security audit has been completed.**
- **No closed tests with independent operators have been completed.**
- **No independent interoperability or protocol-security tests have been
  completed.**
- **No public market, exchange or redemption facility exists.**
- **No sale by the author; no promise of value, liquidity or appreciation.**
- The network may fail, stop, fork or be attacked, and any coins may become
  worthless.

Participate only if you understand that this network may fail completely.
