# ⚡ HoloKudos

**Decentralized peer recognition built on [Holochain](https://holochain.org).**

Every kudo is signed by your ed25519 agent key and stored permanently on the DHT.
No server. No database. No admin who can delete it. Your reputation is yours.

---

> **Status: old prototype.** The browser demo works. The real hApp was written for Holochain 0.4.0-rc.4 and **cannot be built with the scripts at the moment**, because the Holochain downloads in `setup.sh` and `build.sh` no longer exist. It needs an upgrade to a current Holochain version.

## Try the demo

Download or clone the repo and open `index.html` in any browser. It uses sample data and needs no installation.

![The browser demo with sample kudos, recipients and network](docs/screenshots/demo.jpg)

## How it works

- **Agent identity** — each user has a cryptographic keypair. Kudos are signed by the giver's private key, so authorship is unforgeable.
- **DHT storage** — kudos are gossiped across peers and stored in the distributed hash table. No central server can delete or censor them.
- **Source chain** — every action is recorded on the author's local chain, providing a tamper-evident history.
- **Validation** — the integrity zome enforces rules at the DNA level. Every peer independently validates entries before accepting them.

## Structure

```
index.html     Browser demo with sample data (no conductor required)
happ/          Rust zomes (integrity + coordinator), manifests, UI and scripts
desktop/       Tauri desktop wrapper
```

## Build the real hApp (not working yet)

The scripts are kept as a starting point for an upgrade. They need Rust, Node.js, and Linux, macOS or WSL2.

- `happ/setup.sh` installs the Holochain tools, `happ/build.sh` compiles and packs the hApp
- `happ/run.sh` starts one agent, `happ/run_multi.sh` starts two
- `desktop/build.sh` builds the desktop installer

## Categories

| | |
|---|---|
| 🤝 Collaboration | 💻 Code Quality |
| 🎓 Mentorship | 💡 Innovation |
| 🛠 Helpfulness | 📣 Communication |

## Tech stack

- [Holochain](https://holochain.org) — agent-centric P2P runtime
- [HDK](https://docs.rs/hdk) / [HDI](https://docs.rs/hdi) — Rust zome development kit
- [Tauri](https://tauri.app) — desktop wrapper
- [`@holochain/client`](https://www.npmjs.com/package/@holochain/client) — UI ↔ conductor WebSocket bridge

## License

[MIT](LICENSE)
