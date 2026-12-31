# Agentic-Framework

[English](../../../README.md) · 繁體中文

版本：[v0.1.0](https://github.com/Frankaze/Agentic-Framework/releases/tag/prod-afk-core-v0.1.0) · [版本歷程](../changelog/CHANGELOG.zh-TW.md) · [MIT License](../../../LICENSE)

可重用的多 Agent 角色契約、工作流程與技能框架，用於結構化的軟體開發與跨 Agent 協作。

本方案以**文件與規範為核心**（不是 LLM 執行期程式框架），定義清楚的角色邊界、跨角色流程、審查關卡與交接契約，讓多個 AI 開發助理（例如 Claude、Codex、Antigravity）能在不同方案之間維持一致的協作方式。

## 目錄結構

- `roles/` — 角色契約（`AGENT.md`），定義各角色的職責、邊界、必要輸入、交付內容與完成條件。
- `workflows/` — 可重複使用的跨角色工作流程，以兩字母簡碼識別（例如 `FD`、`BF`、`CR`、`RS`、`VT`）。
- [`bots/`](../../../bots/README.md) — Bot（使用者的代理人）的公開契約模型，定義身分定位、靜態授權等級、執行模式與安全護欄。
- `docs/i18n/` — 多語系翻譯檔案（繁體中文 `readme/README.zh-TW.md`、`changelog/CHANGELOG.zh-TW.md`）。

## 套用到目標方案

1. 將本方案的 `roles/` 與 `workflows/` 複製到目標方案根目錄的 `agents/` 下（`agents/roles/`、`agents/workflows/`）。
2. 在目標方案建立 `agents/README.md`，補上該方案的「專案設定」段落：
   - 方案名稱、縮寫與目前同步的 `Agentic-Framework` 版本（例如 `v0.0.0`）
   - 專案規範、文件索引及架構說明連結
   - 常用檢查命令、驗證環境及限制
   - 專案管理工具與規範（[工單管理](../../../workflows/issue-management.md)使用）
   - 預設討論成員（[多 Agent 討論](../../../workflows/discussion.md)、[系統分析與設計提案](../../../workflows/system-analysis.md)、[資料查證與調研](../../../workflows/research.md)多方查證、[視覺提案](../../../workflows/visual-proposal.md)多案並行、[投票](../../../workflows/vote.md)未指定時）
   - 跨方案工作區層級 `bots/README.md` 的位置或參考入口（使用 Bot 代理發起工作時）
3. 各角色與流程文件中，「專案補充」以外的段落為共用內容，與本方案保持一致；目標方案的專屬規則只寫在各檔最後的 `## 專案補充`。

角色與流程提到的程式碼索引工具（任何可加速 Agent 瀏覽程式碼與追蹤呼叫路徑的索引工具，包含但不限於 CodeGraph）為可選的加速工具，未安裝時略過即可，不影響流程運作。

`bots/` 屬於每位使用者的跨方案工作區層級，只採用一份，不逐方案複製到各 repository 的 `agents/`。本方案只收錄公開契約，啟用設定與靜態授權表存於使用者的私人設定；clone 本方案不產生任何授權。詳見 [bots/README.md](../../../bots/README.md)。

## 角色

| 簡稱 | 角色 | 角色契約 |
| --- | --- | --- |
| `cd` | Coordinator | [協調者](../../../roles/coordinator/AGENT.md) |
| `ar` | Architect | [架構師](../../../roles/architect/AGENT.md) |
| `pg` | Developer | [開發者](../../../roles/developer/AGENT.md) |
| `gk` | Gatekeeper | [審查與驗收者](../../../roles/gatekeeper/AGENT.md) |
| `op` | Operations | [維運者](../../../roles/operations/AGENT.md) |
| `ex` | Executor | [執行者](../../../roles/executor/AGENT.md)（通用角色，以上角色都不適合時才使用） |

對話與交接可用簡稱。派工時附上角色契約與流程的相對路徑。

## 流程

- [新功能開發](../../../workflows/feature-development.md)（`FD`）：新增功能、擴充公開介面或設計跨層行為
- [Bug 修復](../../../workflows/bug-fix.md)（`BF`）：確認既有行為偏離規格、分析根因、修復並驗證
- [程式審查](../../../workflows/code-review.md)（`CR`）：唯讀檢查變更或既有程式的規範、架構與邏輯，交付分級報告
- [部署作業](../../../workflows/deployment.md)（`DP`）：將已驗收版本或核准的基礎設施變更套用到目標環境
- [多 Agent 討論](../../../workflows/discussion.md)（`DS`）：多位 `ar` 獨立討論需求、設計或規範，只產出結論與文件修改，不改程式
- [系統分析與設計提案](../../../workflows/system-analysis.md)（`SA`）：大型需求的多 `ar` 設計提案與 `gk` 可行性審查，核准後銜接 `FD`，不改程式
- [文件撰寫與審查](../../../workflows/documentation.md)（`DC`）：獨立文件撰寫與跨 Agent `gk` 審查
- [文件重構](../../../workflows/document-refactor.md)（`DR`）：不改有效規則語意下的跨檔合併、拆分、索引與讀取路由重構
- [工單管理](../../../workflows/issue-management.md)（`IM`）：到專案管理工具開單，以及其他流程依事件更新工單狀態；不綁特定工具
- [資料查證與調研](../../../workflows/research.md)（`RS`）：由一或多位 `ex` 唯讀收集外部或內部資料、查證事實與數據（關鍵衝突或疑似幻覺時由獨立 `gk` 複核），交付附來源與條件的查證報告
- [投票](../../../workflows/vote.md)（`VT`）：選項已整理好、使用者沒有偏好時由多個 agent 表決，只產出選擇結果；由使用者發起，或由使用者依 [bots/README.md](../../../bots/README.md) 靜態授權表授權的 Bot 代理發起
- [任務交接](../../../workflows/handoff.md)（`HF`）：由任一角色盤點現況、封裝交接包與未提交／並行保護提醒並派送給另一個對話或 Agent（可同 AI 換討論串降噪／聚焦主議題，或跨 AI／跨角色如 `ar → cd`），確認送達後即停止處理已移交項目，不等待接手方完成
- [互動協作](../../../workflows/interactive-collaboration.md)（`IC`）：使用者與 `cd` 持續對話探索，收斂出具體行動時由 `cd` 即時派工給對應角色執行並將結果與差異帶回主對話，直到收尾總盤點
- [測試案例與自動化測試](../../../workflows/test-case.md)（`TC`）：以測試資產或驗證證據本身為交付物時，由 `gk` 設計測項（遇複雜框架或邊界不清時經 `cd` 向 `ar` 釐清）、`pg` 實作自動化測試並由 `gk` 審查與驗收；同時作為跨流程共用的分層（`Unit`/`Integration`/`E2E`/`Stress`）、標籤（`Smoke`/`Regression`）與 Case ID 編碼單一來源
- [視覺提案](../../../workflows/visual-proposal.md)（`VP`）：由多位 `ex` 並行提出視覺方案，經使用者評選與風格定錨後，依選定風格批次產出與局部返修（可跨工具／跨 Agent 接力），並依本次專屬需求檢核交付（必要時由獨立 `gk` 核對）

流程步驟以「兩字母流程簡碼＋編號」標示，例如 `BF2`、`SA4`、`RS3`。新增流程時選用未使用的簡碼，並登記在上方清單。

## 共用內容與專案補充

- 角色與流程文件中，「專案補充」以外的段落為共用內容，統一由本方案維護。
- 共用內容需要調整時，先於本方案更新後再同步至各採用方案，不覆蓋各方案既有的專案補充內容。

## 派工與交接原則

- 派工提供任務識別、目標、驗收條件或審查依據、工作目錄、基準版本、待驗證差異、可修改範圍與依據。
- 回報沿用任務識別，列出變更、檢查命令與結果、未驗證項目及待決事項。
- 不同角色並行寫入時先分配檔案所有權。待審查內容修改後，由 Gatekeeper 重新核對受影響範圍。
- Agent 啟動、Git 提交、推送與環境操作依當次授權執行。真人明文簽署的靜態授權表，在其列明的範圍內亦視為授權（詳見 [bots/README.md](../../../bots/README.md)）。

## 授權

本方案採用 [MIT License](../../../LICENSE) 授權。
