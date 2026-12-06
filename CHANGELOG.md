# Changelog

All notable changes to Context Forge are documented here.
This project follows [Semantic Versioning](https://semver.org/).

## [0.6.1] - 2026-12-06

First public release. Chrome Manifest V3 side panel, no build step, no network calls.

### Added

- **Prompt Refiner** (`Refine ✨`): category-aware, deterministic expansion of a vague prompt into a role, request, context, requirements, steps, constraints, and output contract.
- **Prompt Workbench**: live o200k token counts, four toggleable compression passes (whitespace, verbose, filler, duplicates), code-fence protection, word-level diff, and output contracts (terse, bullets, JSON, code-only, table).
- **Context Packer**: folder + task → token-budgeted Markdown bundle with include/exclude report, keyword scoring, ignore rules, binary filtering, and truncation.
- **History Compactor**: grab the open ChatGPT, Claude, or Gemini conversation and distil it into goal, decisions, constraints, open tasks, key facts, and recent turns.
- **Prompt Evaluator**: offline A/B comparison with a constraint ledger, token economy, clarity and structure signals, pass/warn/fail verdict, report export, and suite aggregation.
- **Prompt library**: save, load, and delete prompts using `chrome.storage.local`.
- **Insert into chat**: append or replace the optimized prompt in ChatGPT, Claude, or Gemini from one generic content script.
- **Tests**: 52 engine checks across four suites plus a 7-check DOM harness for insert/grab.
- **Automation**: `npm test` and a GitHub Actions workflow that runs the suites and validates the manifest.

### Fixed

- Refine result no longer gets overwritten by the debounced re-compress timer.
- Copy, Insert, and Save now flush pending prompt input before acting.
- Evaluator no longer crashes on removed AI-only controls.
- Percentage formatting is consistent (`+36%` growth, `−36%` savings).
- Panel initialization syntax errors (`await` outside `async`) that blocked the side panel.
- Removed the unfinished AI-polish UI and unreferenced evaluator module.

### Security and privacy

- No analytics, telemetry, remote code, or API keys.
- Host access is limited to the four chat origins declared in `manifest.json`.

## Version history

| Version | Milestone |
|---|---|
| 0.1 | Prompt workbench, compression passes, contracts, diff, library |
| 0.2 | Insert into ChatGPT / Claude / Gemini |
| 0.2.1 | Hardened composer bridge for React, ProseMirror, and Quill editors |
| 0.3 | Context Packer |
| 0.4 | History Compactor |
| 0.5 | Prompt Evaluator |
| 0.6 | Prompt Refiner |
| 0.6.1 | Public release, UI fixes, tests, CI, documentation |
