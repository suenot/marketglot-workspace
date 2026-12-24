# marketglot-workspace

Meta-repo of Marketglot: research on neural networks that read the market as text, and the site that shows it, [marketglot.marketmaker.cc](https://marketglot.marketmaker.cc).

## Components

| Submodule | Version | What |
|---|---|---|
| [marketglot](marketglot) | 0.9.0 | One Python package (PyTorch) with nine research projects: tokenizers, encoders, models. Shared code and one backtest engine, cheap baselines on candles, order flow, book depth and open interest tested walk-forward, a ledger of every baseline configuration tested since 0.7.0, reports, CI. |
| marketglot-web (private repository) | 0.1.2 | The site: SolidJS 2, static files on Cloudflare Workers assets, no backend. |

## Architecture

```
BTCUSDT 1m candles ──┬▶ marketglot ─▶ checkpoints, decisions, trades (local, not in git)
order flow (trades) ─┤                    │
book depth, interest ┘                    │
                                          │ marketglot-web/scripts/export_data.py, run by hand
                                          ▼
                      marketglot-web/src/data/*.json (in git)
                                          │ ./deploy.sh
                                          ▼
                      marketglot.marketmaker.cc (static files, everything is counted in the browser)
```

The site never calls the research code. The only contract between them is the set of JSON files, and the tests of `marketglot-web` compare its tokenizer and money math with values made by the Python code.

## Work with the workspace

```sh
git clone https://github.com/suenot/marketglot-workspace.git
cd marketglot-workspace
git submodule update --init marketglot
```

This gives the whole research part. The repository of the site is private, so a recursive clone stops with an error without access to it. With access:

```sh
git submodule update --init marketglot-web
cd marketglot-web && bun install && bun run dev
```

The research projects are described in [marketglot/README.md](marketglot/README.md) and [marketglot/docs/README.md](marketglot/docs/README.md). What works, what does not and what comes next: the [audit of December 2026](marketglot/docs/research/audit-2026-12.md) and the [roadmap](marketglot/projects.md#roadmap).

Release flow: release a component (version, CHANGELOG, tag, push), then move its submodule pointer here and add a workspace release entry to `CHANGELOG.md`.
