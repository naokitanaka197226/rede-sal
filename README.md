# Rede Sal (SAL) — public network

**English first.** Portuguese documentation is secondary/optional.

> **Unaudited software. This network may fail completely. Do not use
> money you cannot afford to lose.**

**Public network launched 2026-12-26 20:00 America/Sao_Paulo.**

**Public network: organic value only if market forms, no sale/promise.**

## Launch status

**Public network launched 2026-12-26 20:00 America/Sao_Paulo.**

## Stability fix update

This package includes a stability fix:

- **Peer reconnect:** peers reconnect automatically after a disconnect.
- **No duplicate connections:** duplicate peer connections are prevented.
- **Node 24:** use Node.js 24.
- **Own mining address:** mine only to your own mining address. Do not mine to the author address.

## Launch parameters

- Network name: **Rede Sal**
- Ticker: **SAL**
- Genesis timestamp: `2026-12-26T20:00:00-03:00`
- Genesis hash:
  `512d87887a616ba4eba7542f2db14b4f3d3c97622232cec9518fdd7cdf02201f`
- Author allocation address:
  `sal1pljnzvx2kl2spx6vvgg3fjn4gsfd2n937v2ms3xzjahjzs2q9gcyqawt25q`
- Seed node (IP literal): `189.12.127.124:19726`
- P2P port: `19726`
- RPC: `127.0.0.1:19727`

## Package

Download `rede-sal-v1-candidate.zip` from this repository or from the
release.

SHA-256:

```text
cc29dd2be182fef96f28b8225c6f2e9a432f590e8abb1802289f1fbedb27e26a
```

Requires Node.js 24. The package contains source and documentation, not
keys or local chain data.

## How to run

1. Download the zip.
2. Install Node.js 24.
3. Extract the zip.
4. Read `docs/PUBLIC-NETWORK.md` and `docs/MINING-AND-PEERS.md` inside the
   package.
5. Run the public node with the seed peer from the documentation.
6. Mine only to your own address. Do not mine to the author address.

## Genesis and author allocation

Genesis output goes to the author allocation address above. No other
premine or author allocation is included in the launch parameters.

## Risks

Unaudited software. This network may fail completely. Do not use money
you cannot afford to lose.

- No promise of value, liquidity, listing, profit, or continuity.
- Public network: organic value only if market forms, no sale/promise.
- The seed node may go offline.
- Bugs, forks, and data loss are possible.

## License

See the license file inside the package.
