# 版本歷程

[English](../../../CHANGELOG.md) · 繁體中文

本文件記錄本方案的所有重要變更。

格式參考 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)，版本號採用語意化版本控制（`0.0.0` 為初始基線、`0.0.x` 為修補、`0.x.0` 為向下相容的新增項目、`1.0.0+` 為正式版本）。

## [尚未發布]

## [0.0.0] - 2026-12-22

### 新增

- `roles/` 下的共用角色契約：協調者（`cd`）、架構師（`ar`）、開發者（`pg`）、審查與驗收者（`gk`）、維運者（`op`）與執行者（`ex`）。
- `workflows/` 下的共用跨角色工作流程：
  - 核心工程：新功能開發（`FD`）、Bug 修復（`BF`）、程式審查（`CR`）、部署作業（`DP`）與測試案例與自動化測試（`TC`）。
  - 設計與文件：多 Agent 討論（`DS`）、系統分析與設計提案（`SA`）、文件撰寫與審查（`DC`）與文件重構（`DR`）。
  - 協調與查證：工單管理（`IM`）、資料查證與調研（`RS`）、投票（`VT`）、任務交接（`HF`）與互動協作（`IC`）。
- 跨方案套用指引，區分框架共用內容與各方案專屬的 `## 專案補充` 同步邊界。
- 雙語 README 入口（`README.md` 與 `docs/i18n/readme/README.zh-TW.md`）、雙語版本歷程（`CHANGELOG.md` 與 `docs/i18n/changelog/CHANGELOG.zh-TW.md`）與 MIT `LICENSE`。

[尚未發布]: https://github.com/Frankaze/Agentic-Framework/compare/prod-afk-core-v0.0.0...HEAD
[0.0.0]: https://github.com/Frankaze/Agentic-Framework/releases/tag/prod-afk-core-v0.0.0
