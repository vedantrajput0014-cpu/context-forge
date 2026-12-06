# Context Forge

**A local context-engineering workbench for Chrome.**

Turn a three-word prompt into a complete brief. Compress what you send. Pack only the files that matter. Compact a long chat. Prove that a rewrite kept every constraint.

No API key. No build step. No network calls. Everything runs inside your browser.

[![Version](https://img.shields.io/badge/version-0.6.1-blue)](CHANGELOG.md)
[![Tests](https://img.shields.io/badge/tests-52%20engine%20%C2%B7%207%20DOM-2ea44f)](extension/tests)
[![Manifest](https://img.shields.io/badge/Chrome-MV3%20%C2%B7%20114%2B-4285F4)](extension/manifest.json)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

```text
vague prompt ──Refine──► structured brief ──Compress──► fewer tokens
long chat ────Brief───► compact brief
folder + task ─Packer─► token-budgeted context
prompt A / B ─Eval────► kept / lost constraints + verdict
```

## What it does

| Tool | What it gives you |
|---|---|
| **Refine ✨** | Expands a vague prompt into a role, request, context, requirements, steps, constraints, and output contract. Category-aware and deterministic. |
| **Compress** | Four toggleable passes — whitespace, verbose phrases, filler, duplicates — with a live token count, word diff, and optional output contract. Never edits fenced code. |
| **Context Packer** | Pick a folder, describe the task, get a Markdown bundle of the most relevant files inside a token budget, plus an include/exclude report. |
| **History Compactor** | Grabs the open ChatGPT, Claude, or Gemini conversation and distils it into goal, decisions, constraints, open tasks, key facts, and recent turns. |
| **Prompt Evaluator** | Compares two prompts offline: constraint ledger, token economy, clarity, structure, pass/warn/fail verdict, report export, and suite runs. |
| **Prompt Library** | Saves prompts locally so recurring tasks start from a known-good version. |

## Quick start

**Requirements:** Chrome or Edge **114+** (Manifest V3 side panel).

1. Clone or download this repository.
2. Open `chrome://extensions` (or `edge://extensions`).
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the **`extension/`** folder — not the repository root.
5. Pin **Context Forge** to the toolbar and click the icon to open the side panel.

There is no `npm install` step. The extension is plain HTML, CSS, and ES modules. The only vendored dependency is the tokenizer.

> After pulling changes, click **Reload** on the extension card and reopen the side panel. Refresh any open chat tab if you changed the content script.

## The tools

### 1. Refine — vague prompt to professional brief

Type a short request and press **Refine ✨**. The result is a structured prompt you can edit, copy, save, or insert into a chat.

**Before**

```text
make my code better
```

**After (excerpt)**

```text
Act as a senior software engineer.

Task
Solve the engineering request below and deliver production-quality code.

Request
make my code better

Context
- Domain: software engineering.

Requirements
- State your assumptions before writing code and flag anything ambiguous.
- Keep the solution minimal: no unnecessary dependencies, abstractions, or rewrites.
...
```

<details>
<summary>See the full refined prompt</summary>

```text
Act as a senior software engineer.

Task
Solve the engineering request below and deliver production-quality code.

Request
make my code better

Context
- Domain: software engineering.

Requirements
- State your assumptions before writing code and flag anything ambiguous.
- Keep the solution minimal: no unnecessary dependencies, abstractions, or rewrites.
- Preserve existing behavior and public interfaces unless the request requires a change.
- Handle edge cases and invalid input explicitly.

Steps
1. Restate the goal in one sentence and list the constraints you infer.
2. Outline the approach and name the files or functions involved.
3. Write the complete implementation, not a sketch.
4. Verify the result against every requirement and note any follow-up work.

Constraints
- Do not invent missing facts; mark every assumption clearly.
- Prefer specific, testable statements over general advice.
- Remove filler, repetition, and unnecessary preamble.
- Stay within the requested scope and ask only if the task cannot proceed safely.

Output
A short plan, the complete code in fenced blocks, and a verification checklist.
```

</details>

The refiner classifies the request into code, design, writing, analysis, planning, learning, or general, then fills the matching template. It strips filler, removes duplicate lines, and never calls a model.

### 2. Compress — fewer tokens, same instructions

Four passes run locally. Toggle each one to see its effect.

| Pass | Removes |
|---|---|
| **Whitespace** | Excess blank lines and trailing spaces |
| **Verbose** | Wordy phrases such as “in order to” → “to” |
| **Filler** | “please”, “I was wondering if”, “thank you so much” |
| **Duplicates** | Repeated lines |

Example — **38 tokens → 17 tokens (55% saved)**:

```text
Before: Hey, I was wondering if you could please help me write a Python function.
        It is really important that you handle empty lists. Please add type hints.
        Thank you so much in advance!

After:  Hey, help me write a Python function. handle empty lists. add type hints.
```

Fenced code blocks are protected: text passes run only outside them. You can inspect every change with **show diff**, append an output contract (terse, bullets, JSON, code-only, or table), then copy, save, or insert the result.

### 3. Context Packer — the right files, inside a budget

Open **Tools ▾ → Context packer**.

1. Describe the task, e.g. “fix the login redirect bug”.
2. Choose a folder.
3. Set a token budget (default **8,000**).
4. Optionally add extra ignore patterns such as `tests, fixtures`.
5. Press **Pack context**.

The packer filters `node_modules`, lockfiles, `.git`, binaries, and oversized files; scores the rest against your task keywords; and emits a Markdown bundle with file markers. A report shows what was included, what was excluded, and why. Copy the bundle or download it as `.md`.

### 4. History Compactor — a long chat in one brief

Open a conversation on a supported site, open the side panel, and press **Brief →**.

The compactor extracts:

- Goal
- Decisions
- Constraints
- Open tasks
- Key facts
- Recent turns (verbatim)

Keep the last **N** turns verbatim and cap each section. Copy the brief, download it, or insert it back into the same chat to continue with far less context.

You can also paste a transcript manually. `User:` / `Assistant:` lines work best.

**Supported sites:** ChatGPT, Claude, Gemini.

### 5. Prompt Evaluator — did the rewrite lose anything?

Open **Tools ▾ → Prompt evaluator**.

1. Paste the baseline prompt as **A**.
2. Paste the candidate as **B**.
3. Optionally add required checks, one per line, such as `JSON`, `no new deps`, `mobile`.
4. Press **Evaluate**.

You get a constraint ledger (kept vs lost), token growth or savings, clarity and structure signals, and a pass/warn/fail verdict. Save pairs into a suite and run the whole suite at once. Reports export as Markdown.

The evaluator is heuristic and offline — it does not ask a model whether the prompt is “good”. It checks that explicit constraints, formats, limits, paths, URLs, and required terms survived the rewrite.

### 6. Prompt Library

Press **Save**, name the prompt, and it appears in the library. Load or delete entries from the side panel. Stored with `chrome.storage.local`; a `localStorage` fallback keeps the page usable outside the extension runtime.

## Insert into your chat

With a supported tab open, press **Insert →** in the side panel. The result is appended to the current draft through a single content script that understands React, ProseMirror, and Quill editors.

| Site | Editor |
|---|---|
| ChatGPT | React / `#prompt-textarea` |
| Claude | ProseMirror |
| Gemini | Quill / `.ql-editor` |

The manual **Copy result** button is always available as a fallback if a site changes its DOM.

## Privacy

- **No network requests.** No analytics, telemetry, remote code, or CDNs.
- **No API keys.** Every engine is deterministic and offline.
- **Local storage only.** Prompts and evaluator suites stay in `chrome.storage.local`; the chat handoff uses `chrome.storage.session`.
- **Limited site access.** The content script runs only on ChatGPT, Claude, and Gemini origins declared in the manifest.
- **Folder access is scoped.** The packer reads only the folder you pick, only while packing.

Read the full policy in [PRIVACY.md](PRIVACY.md).

## How it works

```text
extension/
├─ manifest.json              MV3: side panel, storage, content script
├─ background.js              opens the side panel on toolbar click
├─ panel.html / .css / .js    workbench: compress, refine, contracts, library
├─ packer.html / .css / .js   folder → budgeted Markdown bundle
├─ compact.html / .css / .js  conversation → structured brief
├─ eval.html / .css / .js     A/B prompt comparison and suites
├─ lib/
│  ├─ tokens.js               o200k token counting wrapper
│  ├─ compress.js             4 passes + structurePrompt() refiner
│  ├─ contract.js             output-contract templates
│  ├─ diff.js                 word-level diff
│  ├─ library.js              storage + localStorage fallback
│  ├─ pack.js                 scoring, budget, truncation
│  ├─ compact.js              transcript parsing + brief extraction
│  └─ evaluate.js             constraints, comparison, suites
├─ content/composer.js        insert + grab bridge for chat sites
├─ vendor/tokenizer.js        vendored gpt-tokenizer (o200k_base)
└─ tests/
   ├─ core.test.mjs           17 checks
   ├─ pack.test.mjs           10 checks
   ├─ compact.test.mjs        10 checks
   ├─ evaluate.test.mjs       15 checks
   └─ dom-harness.html        7 checks for insert + grab
```

The engines in `extension/lib/` are pure ES modules with no DOM or `chrome.*` dependency. That is why they run directly under Node in CI and why the UI stays a thin layer on top.

**Design principles**

- Measure before claiming a saving: every prompt shows tokens before and after.
- Compress only what is lossless for the task: keep constraints, formats, and edge cases.
- Never rewrite code: fenced blocks are off-limits to text passes.
- Prefer deterministic rules over model calls: same input, same output, every time.

## Testing

```bash
npm test
```

Expected output: **17 + 10 + 10 + 15 = 52 checks passed** across the four engine suites.

Individual suites:

```bash
npm run test:core
npm run test:pack
npm run test:compact
npm run test:evaluate
```

For the browser bridge, open [`extension/tests/dom-harness.html`](extension/tests/dom-harness.html) in Chromium. It loads the real `content/composer.js`, simulates the three editors, and prints a JSON report. Expected: **7 / 7**.

CI runs `npm test` and validates the manifest on Node 22 and 24 via [`.github/workflows/tests.yml`](.github/workflows/tests.yml).

## Permissions

| Permission | Why |
|---|---|
| `storage` | Prompt library, evaluator suites, temporary chat handoff |
| `sidePanel` | The workbench itself |
| `clipboardWrite` | Copy buttons |

No `<all_urls>`, no host permission beyond the chat origins used by the content script, no `tabs`, no `scripting`, no `webRequest`.

## Status and roadmap

**v0.6.1** is the stable offline build. All six capabilities are implemented and tested; the UI is smoke-tested in Chromium.

Planned and explicitly **not** built yet:

- Optional AI polish using the user's own provider key, guarded by the evaluator's constraint checks.
- Prompt-caching layout helper (static prefix first, dynamic context last).
- Retrieval instead of dumping (RAG-lite) for the packer.
- Per-model tokenizers for Claude and Gemini. Counts are exact for OpenAI's `o200k_base` family and approximate elsewhere.
- Library tags, search, and import/export.

See [PLAN.md](PLAN.md) for the full architecture and decision log, and [docs/approaches.md](docs/approaches.md) for the technique catalog behind the tools.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first — the short version is: keep the core offline, keep engines pure, add a test, and do not commit keys or local data.

## License

[MIT](LICENSE) © 2026 Context Forge contributors.

The bundled tokenizer is [gpt-tokenizer](https://github.com/niieani/gpt-tokenizer) by Bazyli Brzoska, also MIT. Full attribution is in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Context Forge is an independent project. ChatGPT, Claude, and Gemini are trademarks of their respective owners.
