# MSNR Elite

**A multi-timeframe market-structure and key-level analysis project for independent traders.**

MSNR Elite is an independent trading-technology project exploring how Market Structure and Key Levels (MSNR) concepts can be organised into a clear, systematic chart-analysis workflow.

The project is being developed with a focus on:
- Multi-timeframe key-level analysis.
- Clear level states and level lifecycle tracking.
- Price-action and market-structure context.
- Confluence that helps traders organise analysis rather than blindly follow signals.
- Transparent documentation and selected community-accessible resources.

> **Project status:** In development. This repository currently documents the project, its intended scope and development direction. It does not claim a completed public indicator, verified performance, a user base or published download numbers.

## Project approach

MSNR Elite is intended to have a **hybrid public/private model**:

- **Public in this repository:** project documentation, roadmap, educational explanations, issue tracking, and selected examples or free components when they are ready.
- **Private/proprietary:** advanced implementation details and premium source code that the maintainer has not chosen to release.

The public documentation will clearly identify which components are available and which are planned or private. A feature being described here does not mean it has already been implemented.

## Intended analysis concepts

The design direction includes:
- Monthly, weekly, daily, 4-hour and 1-hour context.
- Body-based key-level concepts.
- Higher-timeframe levels displayed in lower-timeframe context.
- Merged timeframe labels where levels overlap.
- Level lifecycle states such as fresh, revisited, flipped and used up.
- Visit-based tracking rather than treating every candle touch as a separate visit.
- ADR and additional level/confluence concepts.

These are design goals and are subject to implementation, testing and documentation. The exact rules will be documented as they are validated.

## Platforms

The initial focus is TradingView and Pine Script. MetaTrader 5 compatibility is a longer-term exploration, not a currently guaranteed feature.

## Development principles

1. Prefer confirmed higher-timeframe data for non-repainting behaviour.
2. Document assumptions and limitations.
3. Separate implemented features from planned features.
4. Do not present indicator output as financial advice or guaranteed trade signals.
5. Test changes on standard candlestick charts and document relevant limitations.

## Getting involved

At this early stage, the best way to follow the project is to:
- Read the [roadmap](ROADMAP.md).
- Review the [feature status](FEATURES.md).
- Open a GitHub issue with a clear question, bug report or suggestion.
- Check the contribution guidance in [CONTRIBUTING.md](CONTRIBUTING.md).

## Risk disclaimer

Trading financial markets involves substantial risk. Indicators can contain errors, lag, or behave differently across instruments, brokers, sessions and chart settings. Always independently verify information and test any tool before using it in live trading. Nothing in this repository is investment advice or a promise of profitability.

## Maintainer

Independent developer based in South Africa.
