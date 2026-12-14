# Changelog

English · [繁體中文](docs/i18n/changelog/CHANGELOG.zh-TW.md)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses Semantic Versioning (`0.0.0` as the initial baseline, `0.0.x` for patches, `0.x.0` for compatible additions, and `1.0.0+` for stable releases).

## [Unreleased]

## [0.0.0] - 2026-12-22

### Added

- Shared role contracts under `roles/`: Coordinator (`cd`), Architect (`ar`), Developer (`pg`), Gatekeeper (`gk`), Operations (`op`), and Executor (`ex`).
- Shared multi-role workflows under `workflows/`:
  - Core engineering: Feature development (`FD`), Bug fixes (`BF`), Code review (`CR`), Deployment (`DP`), and Test case & test automation (`TC`).
  - Design & documentation: Multi-agent discussion (`DS`), System analysis and design proposals (`SA`), Documentation writing and review (`DC`), and Document refactoring (`DR`).
  - Coordination & research: Issue management (`IM`), Research and fact-checking (`RS`), Voting (`VT`), Handoff (`HF`), and Interactive collaboration (`IC`).
- Cross-repository adoption guidelines separating shared framework content from project-specific additions (`## 專案補充`).
- Bilingual README entry points (`README.md` and `docs/i18n/readme/README.zh-TW.md`), bilingual changelog (`CHANGELOG.md` and `docs/i18n/changelog/CHANGELOG.zh-TW.md`), and MIT `LICENSE`.

[Unreleased]: https://github.com/Frankaze/Agentic-Framework/compare/prod-afk-core-v0.0.0...HEAD
[0.0.0]: https://github.com/Frankaze/Agentic-Framework/releases/tag/prod-afk-core-v0.0.0
