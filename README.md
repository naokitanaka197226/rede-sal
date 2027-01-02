<p align="center"><img src="logo.png" alt="Rede Sal" width="320"></p>

# Rede Sal (SAL) — public network

**English first.** Portuguese documentation is secondary/optional.

> **Unaudited software. This network may fail completely. Do not use
> money you cannot afford to lose.**

**Public network launched 2026-12-26 20:00 America/Sao_Paulo.**

**Public network: organic value only if market forms, no sale/promise.** **v1.2:** download `rede-sal-v1.2.zip` from the [v1.2 release](https://github.com/naokitanaka197226/rede-sal/releases/tag/v1.2) and see the `QUADRO_INVALIDO` (proxy) diagnostic at the end of this README — run outside Muse, on a normal PC, with Node 24 and your own address.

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

Download `rede-sal-v1.2.zip` from the
[v1.2 release](https://github.com/naokitanaka197226/rede-sal/releases/tag/v1.2).

SHA-256:

```text
d1e471f9d0821f0ea9026564c9e2487eecb6f9da8aade791ee82fe6b8fde2695
```

Verify the download before running it:

```bash
sha256sum rede-sal-v1.2.zip
```

Requires Node.js 24. The package contains source and documentation, not
keys or local chain data. The zip extracts to a `rede-sal-v1-candidate/`
folder; the node entry point is `cliente-final/bin/rede-sal-seed.mjs`.

## How to run

1. Download `rede-sal-v1.2.zip` from the v1.2 release and verify its
   SHA-256 above.
2. Install Node.js 24.
3. Extract the zip and enter the extracted folder:

   ```bash
   unzip rede-sal-v1.2.zip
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

Replace the program files with the v1.2 package and restart the node.
**Preserve your existing data directory** (on the seed VPS this is
`/var/lib/rede-sal`, with the program in
`/opt/rede-sal/rede-sal-v1-candidate` running as the `rede-sal.service`
systemd service on P2P port `19726`); do not delete the data directory
when updating.

## Genesis and author allocation

Genesis output goes to the author allocation address above. No other
premine or sale is announced in this repository. The author allocation is
not your mining address: mine only to your own address.

## v1.2 — diagnostic: `QUADRO_INVALIDO` (proxy)

If you see `QUADRO_INVALIDO`, a P2P frame arrived invalid/rejected. Likely cause: a **proxy** in the connection path (for example, the Muse environment) intercepting/altering P2P traffic; by itself, this does not indicate a defect in the package.

Run it **outside Muse**, on a **normal PC**, with a direct connection (no proxy in the path), **Node 24**, and **your own mining address**:

```bash
node --version   # v24.x
npm run minerar -- YOUR_ADDRESS
```

**Diagnóstico (pt-BR):** se aparecer `QUADRO_INVALIDO`, a causa provável é um **proxy** no caminho da conexão (por exemplo, o ambiente do Muse) interceptando/alterando o tráfego P2P. Rode **fora do Muse**, num **PC normal**, com conexão direta (sem proxy), **Node 24** e o **seu próprio endereço** (`npm run minerar -- SEU_ENDERECO`). Só considere o erro um problema do nó/pacote se ele persistir nessa conexão direta.
