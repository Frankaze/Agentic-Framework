# Agentic-Framework

English · [繁體中文](docs/i18n/readme/README.zh-TW.md)

Version: [v0.1.0](https://github.com/Frankaze/Agentic-Framework/releases/tag/prod-afk-core-v0.1.0) · [Changelog](CHANGELOG.md) · [MIT License](LICENSE)

Reusable role contracts, workflows, and skills for structured multi-agent software development and collaboration.

This repository is a **documentation-first** orchestration framework (not an LLM execution runtime). It defines role boundaries, cross-role workflows, review gates, and handoff contracts so multiple AI coding assistants (such as Claude, Codex, and Antigravity) can collaborate consistently across repositories.

## Directory layout

- `roles/` — Role contracts (`AGENT.md`) defining responsibilities, boundaries, inputs, deliverables, and completion criteria.
- `workflows/` — Reusable multi-role workflows identified by two-letter codes (such as `FD`, `BF`, `CR`, `RS`, `VT`).
- [`bots/`](bots/README.md) — Public contract model for bots that act as the user's delegated requesters: identity, static authorization levels, execution modes, and safety guardrails.
- `docs/i18n/` — Translated documentation (`readme/README.zh-TW.md`, `changelog/CHANGELOG.zh-TW.md`).

## Adopting into a project

1. Copy `roles/` and `workflows/` into `agents/` at the root of the target repository (`agents/roles/`, `agents/workflows/`).
2. Create `agents/README.md` in the target repository with a `## Project settings` section covering:
   - Project name, abbreviation, and synced `Agentic-Framework` version (for example `v0.0.0`)
   - Project conventions, documentation index, and architecture links
   - Common check commands, verification environments, and constraints
   - Project management tool and conventions (used by [Issue management](workflows/issue-management.md))
   - Default participants for [Multi-agent discussion](workflows/discussion.md), [System analysis and design proposals](workflows/system-analysis.md), [Research and fact-checking](workflows/research.md) (multi-agent mode), [Visual proposal](workflows/visual-proposal.md) (parallel proposals), and [Voting](workflows/vote.md)
   - Location of, or reference to, the cross-project workspace-level `bots/README.md`, if bots initiate work on the user's behalf
3. Keep all shared sections of `roles/*/AGENT.md` and `workflows/*.md` aligned with this repository; place project-specific notes only in the final `## 專案補充` (Project additions) section of each file.

Code indexing tools mentioned in the roles and workflows (any index that speeds up code browsing and call-path tracing for agents, including but not limited to CodeGraph) are optional accelerators; skip them if not installed, with no impact on the workflows.

`bots/` is adopted once per user at the cross-project workspace level; do not copy it into each repository's `agents/`. This repository holds only the public contracts, while activation settings and the static authorization table stay in the user's private configuration. Cloning this repository grants no authorization. See [bots/README.md](bots/README.md).

## Roles

| Code | Role | Role contract |
| --- | --- | --- |
| `cd` | Coordinator | [Coordinator](roles/coordinator/AGENT.md) |
| `ar` | Architect | [Architect](roles/architect/AGENT.md) |
| `pg` | Developer | [Developer](roles/developer/AGENT.md) |
| `gk` | Gatekeeper | [Gatekeeper](roles/gatekeeper/AGENT.md) |
| `op` | Operations | [Operations](roles/operations/AGENT.md) |
| `ex` | Executor | [Executor](roles/executor/AGENT.md) (general-purpose role; use only when none of the roles above fits) |

Use the two-letter codes in conversations and handoffs, and include relative paths to the role contract and workflow when dispatching work.

## Workflows

- [Feature development](workflows/feature-development.md) (`FD`) — Add features, expand public interfaces, or design cross-layer behavior.
- [Bug fixes](workflows/bug-fix.md) (`BF`) — Reproduce deviations from specification, analyze root cause, fix, and verify.
- [Code review](workflows/code-review.md) (`CR`) — Read-only inspection of changes or existing code for conventions, architecture, and logic, delivering a severity-ranked report.
- [Deployment](workflows/deployment.md) (`DP`) — Apply an accepted release or approved infrastructure change to the target environment.
- [Multi-agent discussion](workflows/discussion.md) (`DS`) — Independent analysis by multiple `ar` agents producing conclusions and optional documentation edits without modifying code.
- [System analysis and design proposals](workflows/system-analysis.md) (`SA`) — Multi-`ar` design proposals with independent `gk` feasibility review for large requirements, handing off to `FD` after approval.
- [Documentation writing and review](workflows/documentation.md) (`DC`) — Standalone documentation authoring with cross-agent independent `gk` review.
- [Document refactoring](workflows/document-refactor.md) (`DR`) — Cross-file merging, splitting, indexing, and reading-path restructuring without changing active rule semantics.
- [Issue management](workflows/issue-management.md) (`IM`) — Tool-independent issue creation and workflow event status synchronization.
- [Research and fact-checking](workflows/research.md) (`RS`) — Read-only external or internal research by one or more `ex` agents (with independent `gk` source verification on key conflicts or suspected hallucinations), delivering a sourced report.
- [Voting](workflows/vote.md) (`VT`) — Multi-agent voting when options are ready and the user has no preference, producing only a selection result; initiated by the user, or by a bot the user has authorized through the static authorization table in [bots/README.md](bots/README.md).
- [Handoff](workflows/handoff.md) (`HF`) — Package current state, uncommitted-change protections, and authorization boundaries to hand off ongoing work or spun-off topics from any role to another thread or agent (same or different AI, same or different role) without polling for completion.
- [Interactive collaboration](workflows/interactive-collaboration.md) (`IC`) — Ongoing conversation between the user and `cd` with on-demand sub-action dispatch to appropriate roles, bringing results and diffs back to the main conversation until session wrap-up.
- [Test case & test automation](workflows/test-case.md) (`TC`) — Standalone test case design (`gk`, consulting `ar` when boundaries are unclear), automation implementation (`pg`), and independent review/execution (`gk`) when test assets or verification evidence are the primary deliverable; also holds the shared layering (`Unit`/`Integration`/`E2E`/`Stress`), tagging (`Smoke`/`Regression`), and Case ID conventions.
- [Visual proposal](workflows/visual-proposal.md) (`VP`) — Parallel visual proposals by multiple `ex` agents, user selection and style anchoring, then batch production and single-image rework in the chosen style (transferable across tools and agents), checked against task-specific requirements with independent `gk` verification when needed.

Workflow steps are identified by `<workflow code><step number>` (for example `BF2`, `SA4`, `RS3`). When adding a new workflow, pick an unused two-letter code and register it above.

## Shared content and project additions

- In every role and workflow document, all sections outside the final `## 專案補充` (Project additions) are shared content maintained in this repository.
- Propose changes to shared content here first, then sync updates out to adopting repositories without overwriting their project-specific additions.

## Dispatch and handoff principles

- Dispatches specify task ID, objective, acceptance criteria or review basis, working directory, baseline version, changes to verify, permitted edit scope, and reference documents.
- Reports reuse the task ID and list changes, verification commands and results, unverified items, and open decisions.
- Assign clear file ownership before parallel writes. After edits to material awaiting review, Gatekeeper re-verifies the affected scope.
- Starting agents, Git commits, pushes, and environment operations require explicit authorization for the current task. A static authorization table explicitly signed off by a human also counts as authorization within its listed scope (see [bots/README.md](bots/README.md)).

## License

This project is licensed under the [MIT License](LICENSE).
