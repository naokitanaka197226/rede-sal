# Rede Sal — experimental launch announcement (DRAFT, DO NOT PUBLISH YET)

Author: **Naoki Tanaka**

Rede Sal is an experimental UTXO proof-of-work network. The coin is **Sal
(SAL)**. This is a minimum same-day experimental launch candidate, **not** a
mature, audited or safe production network.

## Candidate launch fields — proposed time not approved

- Proposed start time: **2026-12-26 20:00 America/Sao_Paulo**
  (**2026-12-26T23:00:00Z**). This time is **not approved yet**.
- Genesis timestamp: **1798326000000 ms** (**1798326000 seconds**).
- Genesis nonce: **4577**.
- Genesis hash:
  `512d87887a616ba4eba7542f2db14b4f3d3c97622232cec9518fdd7cdf02201f`
- Genesis proof-of-work hash:
  `0000dc4aa18c97463661e447ca8e1b1325e08b7584476039428dbeb1266c2ef8`
- Author genesis address:
  `sal1pljnzvx2kl2spx6vvgg3fjn4gsfd2n937v2ms3xzjahjzs2q9gcyqawt25q`
- Seed nodes (IP literals): `<PENDING>`
- Host/port: `<PENDING>`
- Publication destination: `<PENDING>`
- Release archive SHA-256: `<PENDING FINAL PUBLICATION>`
- Source/manifest SHA-256: `<PENDING FINAL PUBLICATION>`
- Transport identity fingerprint: `<PENDING>`

Do not mine or connect to a network claiming to be Rede Sal until the
proposed time is approved, seeds/host/publication destination are filled in
the final announcement and the hashes match.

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
- There is **no sale**, no promise of profit, appreciation, liquidity,
  listing, redemption, backing or guaranteed exchange.
- USD/EUR/CNY references, if shown by wallet software, are display or
  invoicing references only. They do not mean custody, backing, redemption
  or a guaranteed exchange rate.
- Never send your seed phrase or private key to anyone. The author will
  never ask for it.

Participate only if you understand that this experimental network may fail
completely and that any value you assign to SAL may go to zero.
