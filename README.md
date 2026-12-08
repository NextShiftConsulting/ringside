# Ringside

**Market-surveillance agent for NFT trading: wallet clustering, wash-trade detection and anomaly alerts, delivered to chat.**

[ringside.tidyagent.io](https://ringside.tidyagent.io) · A [TidyAgent](https://tidyagent.io) agent by Next Shift Consulting

> **Status: pre-alpha, in design.** This README describes the intended architecture. Nothing below is production-ready yet; see [Roadmap](#roadmap) for what exists today.

---

## Why Ringside

Most NFT "sales bots" are pipes: they poll a marketplace and post every sale to a channel. They don't tell you which of those sales are real.

Ringside watches the same feed and asks harder questions:

- **Who is trading with whom?** Wallets are embedded and clustered by behavior, so coordinated groups surface on their own.
- **Is this a wash trade?** Buyer↔seller cycles, rapid round-trips and linked-wallet sales are detected on the transaction graph.
- **Is this sale unusual?** Each trade is scored against the collection's price, volume and timing history.

Alerts land in Slack or Discord with a **low / medium / high** severity and the evidence behind them. You can also ask the agent questions in chat:

```
@ringside unusual sales in <collection> last 24h
@ringside who clusters with 0xabc…?
@ringside why was this sale flagged?
```

## How it works

```
             ┌──────────────────────────── core (pure Rust, no I/O) ───────────────────────────┐
             │                                                                                  │
 market  ──▶ │  normalize ─▶ embed ─▶ cluster ─▶ graph checks ─▶ anomaly score ─▶ alert policy  │ ──▶ chat
  feed       │                 │         │            │                │                         │
             │                 └────────────── store (events · vectors · clusters) ──────────────┘
             └──────────────────────────────────────────────────────────────────────────────────┘
```

| Stage | Method |
|---|---|
| **Embed** | Per-wallet and per-trade feature vectors (network, monetary, temporal), optionally passed through a small local ONNX model |
| **Cluster** | HDBSCAN / DBSCAN over wallet embeddings |
| **Graph checks** | Cycle and strongly-connected-component detection on the buyer↔seller graph; round-trip and self-funding patterns |
| **Anomaly score** | Isolation forest plus robust z-scores (price vs. floor, volume, inter-trade timing) |
| **Alert policy** | Combines scores into a **low / medium / high** severity with attached evidence |

All models run locally. No trade data leaves your environment except the alerts you choose to send.

## Architecture

Ringside uses hexagonal (ports-and-adapters) architecture. The core holds no network, file-system or platform code; everything external sits behind a port.

| Port | Adapters (planned) |
|---|---|
| `MarketFeed` | OpenSea Stream API (websocket), OpenSea REST v2 (backfill), file replay (tests / air-gapped) |
| `EventStore` | DuckDB (embedded) |
| `VectorStore` | LanceDB (embedded) |
| `Embedder` | Feature-vector baseline, ONNX Runtime (`ort`) with a vendored model |
| `ChatSink` | Slack, Discord, stdout |

Swapping a marketplace, database or chat platform means writing one adapter. The detection logic is unchanged.

## Design principles

- **Rust throughout.** One static binary.
- **Air-gap friendly.** Dependencies are vendored (`cargo vendor`) and builds run with `--offline`. Model weights ship with the release, so nothing is downloaded at build or run time.
- **No credentials on disk.** API keys and chat tokens are injected at runtime from environment variables or your secret manager. Ringside never writes them to config files or logs.
- **Reproducible deploys.** Every environment is built from the scripted container definition; there is no manual host setup.
- **Explainable alerts.** Every flag carries the features, cluster and graph path that triggered it.

## Quick start

> Coming with v0.1. The intended flow:

```bash
# build (offline, from vendored deps)
docker build -t ringside .

# run: secrets come from the environment, never from files
docker run --rm \
  -e OPENSEA_API_KEY \
  -e SLACK_BOT_TOKEN \
  -e RINGSIDE_COLLECTIONS=<collection-slug> \
  -e RINGSIDE_CHANNEL=<channel-id> \
  -v ringside-data:/data \
  ringside
```

### Configuration

| Variable | Purpose |
|---|---|
| `OPENSEA_API_KEY` | OpenSea API / Stream API access |
| `SLACK_BOT_TOKEN` or `DISCORD_BOT_TOKEN` | Chat delivery |
| `RINGSIDE_COLLECTIONS` | Comma-separated collection slugs to watch |
| `RINGSIDE_WALLETS` | Optional comma-separated wallets to watch |
| `RINGSIDE_CHANNEL` | Channel for alerts |
| `RINGSIDE_MIN_SEVERITY` | `low`, `medium` or `high` (default `medium`) |

## Roadmap

- [ ] **v0.1:** Stream ingest, DuckDB store, price/volume anomaly scoring, chat alerts
- [ ] **v0.2:** Wallet embeddings, LanceDB, HDBSCAN clustering
- [ ] **v0.3:** Wash-trade graph detection (cycles, round-trips, linked wallets)
- [ ] **v0.4:** Conversational queries in chat ("why was this flagged?")
- [ ] **v0.5:** Additional marketplaces and chains via new `MarketFeed` adapters

## Background

Ringside's detection approach draws on published research on NFT wash trading, including:

- Song, Liu, Shah & Chava, *Abnormal Trading Detection in the NFT Market* (2023), [arXiv:2306.04643](https://arxiv.org/abs/2306.04643)
- *Beyond the Surface: Advanced Wash Trading Detection in Decentralized NFT Markets* (2023), [arXiv:2312.16603](https://arxiv.org/abs/2312.16603)
- Chen et al., *The Dark Side of NFTs: A Large-Scale Empirical Study of Wash Trading* (2024), [arXiv:2312.12544](https://arxiv.org/abs/2312.12544)

## Disclaimer

Ringside flags patterns that are statistically unusual or consistent with known wash-trading behavior. A flag is **not** proof of wrongdoing and is not financial, legal or investment advice. Review the evidence before acting on any alert.

Ringside is not affiliated with OpenSea or with any NFT collection it monitors.

## Contributing

Issues and pull requests are welcome once v0.1 lands. Please don't include API keys, tokens or wallet private data in issues, logs or test fixtures.

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attribution.

"TidyAgent" and "Ringside" are trademarks of Next Shift Consulting LLC and are not licensed under the Apache License.

© 2026 Next Shift Consulting LLC
