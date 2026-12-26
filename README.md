# Rede Sal (SAL) — public experimental network

**English first.** Portuguese documentation is secondary/optional.

> **Experimental software. This network may fail completely. Do not use
> money you cannot afford to lose.**

**Public experimental network: organic value only if market forms, no
sale/promise.**

## Launch status

The Rede Sal experimental launch time — **2026-12-26 20:00
America/Sao_Paulo** — has been **reached**.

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
  `18b5c52fe1eccad50d2ba3efeb0f5969c8a70166d86e1097d5b526ffd5e0e754`
- Source/manifest SHA-256: `<PENDING FINAL PUBLICATION>`
- Transport identity fingerprint: `<PENDING>`

Verify the release archive hash before running any software.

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

- **No independent security audit has been completed.**
- **No closed tests with independent operators have been completed.**
- **No established community exists yet.**
- **No 30-day advance announcement was completed.**
- Legal, tax and trademark validation has not been completed for this
  same-day launch.
- The encrypted transport and Argon2id parameters are candidates and may
  contain critical bugs.
- Early hash power will be tiny. A stronger miner, botnet, rented hash
  power or coordinated group may reorganize the chain or censor
  transactions.
- Bugs may require a pause, fork, new genesis or complete restart. Coins
  and transactions may be lost.
- There is **no sale** and **no promise of value, profit, appreciation,
  liquidity, listing, redemption, backing or guaranteed exchange**.
- USD/EUR/CNY references, if shown by wallet software, are display or
  invoicing references only. They do not mean custody, backing, redemption
  or a guaranteed exchange rate.
- Never send your seed phrase or private key to anyone. The author will
  never ask for it.

Participate only if you understand that this experimental network may fail
completely and that any value you assign to SAL may go to zero.
