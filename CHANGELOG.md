# Changelog

Workspace releases of Marketglot. Each entry lists the component versions it pins. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions: [SemVer](https://semver.org/).

## [Unreleased]

## [0.6.0] - 2026-12-24

### Added
- A ledger of every baseline configuration tested since marketglot 0.7.0. The networks and earlier baselines are not in it. The best of its 22 direction configurations is corrected for the number of tries: after costs it has a Sharpe ratio of -1.22 a year, where luck alone would give 1.37. From now on a search passes only with a deflated Sharpe ratio of at least 0.95. Step 2 of the roadmap is closed.

### Changed
- Components: marketglot 0.9.0, marketglot-web 0.1.2.

## [0.5.0] - 2026-12-24

### Added
- A third data source for the research: book depth and open interest from the daily files of the Binance archive. On the cheap baselines it gives no direction edge after costs (-14.6 bps per trade) and makes the volatility forecast worse (4.4% higher error). Step 1 of the roadmap is closed.

### Changed
- Components: marketglot 0.8.0, marketglot-web 0.1.2.

## [0.4.0] - 2026-12-24

### Added
- A second data source for the research: order flow by minute, made from the Binance archive of trades. On the cheap baselines it does not give a direction edge after costs (-16.1 bps per trade) and makes the volatility forecast slightly better (1.8% lower error).

### Changed
- Components: marketglot 0.7.0, marketglot-web 0.1.2.

## [0.3.1] - 2026-12-24

### Fixed
- The clone command in the README works for everyone: it takes only the research repo, because the repository of the site is private.

### Changed
- The git history of marketglot was rewritten, so its commit ids and tags changed. Clone it again instead of pulling into an older clone. The code and the version are the same.
- Components: marketglot 0.6.1, marketglot-web 0.1.2.

## [0.3.0] - 2026-12-24

### Added
- An audit of the research: what holds, what does not, the bugs found and the roadmap. It is the first report linked on the site.
- Cheap baselines tested walk-forward. They show no direction edge after costs, and a usable forecast of volatility for the next hour.

### Changed
- The research repo is one installable Python package with shared code, one backtest engine and CI. Candles are read from `MARKETGLOT_DATA` or `marketglot/data`.
- The site shows the order book project as code that is not trained yet, and says what changes next.
- Components: marketglot 0.6.1, marketglot-web 0.1.2.

### Fixed
- Bugs in the indicator tokens, the mixture of experts config, the order book sampler and the Kronos data preparation. The list is in the marketglot changelog, versions 0.4.0 to 0.6.1.

## [0.2.0] - 2026-12-23

### Changed
- The site moved to marketglot.marketmaker.cc. The first address, marketglog.marketmaker.cc, no longer works.
- Submodules and the clone command use HTTPS instead of SSH.
- Components: marketglot 0.3.2, marketglot-web 0.1.1.

## [0.1.0] - 2026-12-23

### Added
- The workspace: the research repo and the site as submodules.
- The site at marketglog.marketmaker.cc.
- Components: marketglot 0.3.1, marketglot-web 0.1.0.
