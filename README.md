# Rede Sal (SAL) — public network

**English first.** Portuguese documentation is secondary/optional.

> **Unaudited software. This network may fail completely. Do not use
> money you cannot afford to lose.**

**Public network launched 2026-12-26 20:00 America/Sao_Paulo.**

**Public network: organic value only if market forms, no sale/promise.**

## Launch status

**Public network launched 2026-12-26 20:00 America/Sao_Paulo.**

## v1.1 update — external connection fix

Version **v1.1** fixes external peer connections:

- **Priority ping/pong:** ping/pong messages are handled with priority, so
  external peers are not dropped while syncing.
- **Header batches of 200:** block headers are requested in batches of 200.
- **Longer timeouts:** connection and sync timeouts were increased.
- **Per-IP limit of 16:** at most 16 connections per IP address.
- **IPv4-mapped addresses:** IPv4-mapped IPv6 addresses are handled
  correctly.
- **Busy port fallback:** if the P2P port is already in use, the node falls
  back to an ephemeral port instead of failing to start.
- **Peer reconnect:** peers reconnect automatically after a disconnect.
- **No duplicate connections:** duplicate peer connections are prevented.
- **Node 24:** use Node.js 24.
- **Own mining address:** mine only to your own mining address. Do not mine
  to the author address.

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

Download `rede-sal-v1.1.zip` from the
[v1.1 release](https://github.com/naokitanaka197226/rede-sal/releases/tag/v1.1).

SHA-256:

```text
38dca8814ee94841ecaea0d3d9306fce4ee0c891617bab87c84dd26c6b3699e7
```

Verify the download before running it:

```bash
sha256sum rede-sal-v1.1.zip
```

Requires Node.js 24. The package contains source and documentation, not
keys or local chain data. The zip extracts to a `rede-sal-v1-candidate/`
folder; the node entry point is `cliente-final/bin/rede-sal-seed.mjs`.

## How to run

1. Download `rede-sal-v1.1.zip` from the v1.1 release and verify its
   SHA-256 above.
2. Install Node.js 24.
3. Extract the zip and enter the extracted folder:

   ```bash
   unzip rede-sal-v1.1.zip
   cd rede-sal-v1-candidate
   node --version
   ```

4. Read `docs/PUBLIC-NETWORK.md` and `docs/MINING-AND-PEERS.md` inside the
   package.
5. Run the public node with the seed peer from the documentation:

   ```bash
   node cliente-final/bin/rede-sal-seed.mjs
   ```

6. Mine only to your own address. Do not mine to the author address.

## Updating an existing node

Replace the program files with the v1.1 package and restart the node.
**Preserve your existing data directory** (on the seed VPS this is
`/var/lib/rede-sal`, with the program in
`/opt/rede-sal/rede-sal-v1-candidate` running as the `rede-sal.service`
systemd service on P2P port `19726`); do not delete the data directory
when updating.

## Genesis and author allocation

Genesis output goes to the author allocation address above. No other
premine or sale is announced in this repository. The author allocation is
not your mining address: mine only to your own address.
