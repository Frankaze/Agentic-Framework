# 版本歷程

[English](../../../CHANGELOG.md) · 繁體中文

本文件記錄本方案的所有重要變更。

格式參考 [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)，版本號採用語意化版本控制（`0.0.0` 為初始基線、`0.0.x` 為修補、`0.x.0` 為向下相容的新增項目、`1.0.0+` 為正式版本）。

## [尚未發布]

## [0.1.0] - 2026-12-31

### 新增

- [`bots/README.md`](../../../bots/README.md) 公開 Bot 契約與三級靜態授權模型，並收錄 7 份內建 Bot 範本與 `512×512` 頭像（`chief-bot-officer`、`product-manager`、`customer-support`、`infrastructure`、`technical-advisor`、`internal-auditor`、`marketing`）。
- [視覺提案流程](../../../workflows/visual-proposal.md)（`VP`），涵蓋多案並行提案、風格定錨、批次產出、單張局部返修與必要時的獨立 `gk` 核對。

### 變更

- 擴充 Coordinator（`cd`）、Executor（`ex`）、Gatekeeper（`gk`）與投票流程（`VT`）契約，支援依靜態授權表由 Bot 代理發起流程與投票，以及 `VP` 視覺資產交付。
- 將各角色契約、工作流程與雙語 README 中的工具用語一般化（改以選用程式碼索引工具取代單指 CodeGraph，並統一「對話／分頁」與隔離工作區表述）。

## [0.0.0] - 2026-12-22

### 新增

- `roles/` 下的共用角色契約：協調者（`cd`）、架構師（`ar`）、開發者（`pg`）、審查與驗收者（`gk`）、維運者（`op`）與執行者（`ex`）。
- `workflows/` 下的共用跨角色工作流程：
  - 核心工程：新功能開發（`FD`）、Bug 修復（`BF`）、程式審查（`CR`）、部署作業（`DP`）與測試案例與自動化測試（`TC`）。
  - 設計與文件：多 Agent 討論（`DS`）、系統分析與設計提案（`SA`）、文件撰寫與審查（`DC`）與文件重構（`DR`）。
  - 協調與查證：工單管理（`IM`）、資料查證與調研（`RS`）、投票（`VT`）、任務交接（`HF`）與互動協作（`IC`）。
- 跨方案套用指引，區分框架共用內容與各方案專屬的 `## 專案補充` 同步邊界。
- 雙語 README 入口（`README.md` 與 `docs/i18n/readme/README.zh-TW.md`）、雙語版本歷程（`CHANGELOG.md` 與 `docs/i18n/changelog/CHANGELOG.zh-TW.md`）與 MIT `LICENSE`。

[尚未發布]: https://github.com/Frankaze/Agentic-Framework/compare/prod-afk-core-v0.1.0...HEAD
[0.1.0]: https://github.com/Frankaze/Agentic-Framework/compare/prod-afk-core-v0.0.0...prod-afk-core-v0.1.0
[0.0.0]: https://github.com/Frankaze/Agentic-Framework/releases/tag/prod-afk-core-v0.0.0
