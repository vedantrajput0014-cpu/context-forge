# Context Forge — Plan

## 0. Locked decisions

| Decision | Choice |
|---|---|
| Form factor | **Chrome extension (Manifest V3)**, side panel |
| Stack | **Vanilla JS + ES modules**, no build step, vendor everything |
| Compression | **Offline rules by default**, optional AI pass later |
| Build order | Workbench → library/inject → packer → compactor → evaluator |

---

## 1. Goal

A **local, daily-use context-engineering workbench** that reduces the tokens we feed to AI agents while *increasing* output quality — easy enough to open every day.

It is not a one-off. It should be the thing you reach for **before** you send a prompt, start an agent task, or continue a long chat.

---

## 2. Why this matters (the math)

```
tokens_sent = system + tools + memory + retrieved docs + chat history + your message
cost        = tokens_sent × input_price  +  tokens_out × output_price
```

For **agents**, the same context is re-sent on *every step*. A 20-step run can send the system prompt + history 20 times.

| Lever | Effect |
|---|---|
| Fewer input tokens | Directly cuts cost and latency |
| Less noise in context | Better attention → fewer wrong answers and retries |
| Tighter output contract | Shorter answers, fewer clarifications |

**Key insight:** compression is only good if it is *lossless for the task*. Keep constraints, output format and edge cases; cut filler, duplication and irrelevant material. That is why the tool measures and diffs instead of blindly summarizing.

---

## 3. What "context engineering" covers

```
A. PROMPT      the words you write        → rewrite tighter
B. CONTEXT     what docs/history you add  → select, pack, compact
C. OUTPUT      what comes back            → constrain format, length
D. SYSTEM      how it is delivered        → caching order, routing, evaluation
```

Full technique catalog with before/after examples: [`docs/approaches.md`](docs/approaches.md).

---

## 4. Ways to do this (summary)

| # | Approach | Layer | Effort | Impact | Phase |
|---|---|---|---|---|---|
| 1 | Token counter + section breakdown | A | Low | High | ✅ v0.1 |
| 2 | Rule-based compressor (filler, dedupe, verbose→short) | A | Low | High | ✅ v0.1 |
| 3 | Output-contract generator (terse / JSON / bullets / code / table) | C | Low | High | ✅ v0.1 |
| 4 | Prompt library (save, load, token counts) | A | Low | Medium | ✅ v0.1 |
| 5 | Inject optimized prompt into the chat composer | A | Medium | High | ✅ v0.2 |
| 6 | Prompt-caching layout helper (static first, dynamic last) | D | Low | Very high | later |
| 7 | Context packer (folder + task → budgeted bundle) | B | Medium | Very high | ✅ v0.3 |
| 8 | History compactor (rolling summary + facts + tasks) | B | Medium | High | ✅ v0.4 |
| 9 | Evaluator / A-B harness (tokens vs quality) | D | Medium | High | ✅ v0.5 |
| 10 | Optional AI polish (constraint-preserving rewrite) | A | Medium | Medium | later |
| 11 | Retrieval instead of dumping (RAG-lite) | B | Medium | High | later |
| 12 | Local proxy / middleware | D | High | High | not planned |
| 13 | Vague-prompt refiner (role + requirements + steps + output) | A | Low | High | ✅ v0.6 |

---

## 5. What is built now — v0.1 through v0.6

`extension/` is a working unpacked Chrome extension:

- **Live token meter** — exact o200k count (GPT-4o family) of your prompt.
- **4 compression passes**, each toggleable: Whitespace, Verbose, Filler, Duplicates.
- **Never touches fenced code blocks** — text passes only run outside code.
- **Before/after token counts + % saved**, with a word-level diff view.
- **Output contracts** — Terse / Bullets / JSON / Code-only / Table, appended on copy.
- **Local prompt library** — save, load, delete; stored in `chrome.storage.local`.
- **Insert → ChatGPT / Claude / Gemini (v0.2.1)** — one generic content script writes the result into the composer via `execCommand`; React/ProseMirror (ChatGPT, Claude) and Quill (Gemini) treat it as real typing.
- **Context Packer (v0.3)** — full-page tool: pick a folder, describe the task, and get a token-budgeted markdown bundle of the most relevant files, plus an include/exclude report. Filters ignored/binary/oversized files, scores by task keywords, and truncates a top file when needed.
- **History Compactor (v0.4)** — **Brief →** grabs the open ChatGPT/Claude/Gemini conversation into a `User:`/`Assistant:` transcript, then distils it into goal, decisions, constraints, open tasks, key facts and recent turns. Older turns are summarised; the last N turns stay verbatim. Copy, download, or insert the brief back into the same chat.
- **Prompt Evaluator (v0.5)** — offline A/B comparison with a constraint ledger, token economy, clarity and structure signals, a pass/warn/fail verdict, and suite aggregation.
- **Prompt Refiner (v0.6)** — **Refine ✨** turns a vague 2–3 word prompt into a professional brief with a role, cleaned request, context, requirements, steps, constraints and output contract. Deterministic, offline, and category-aware (code / design / writing / analysis / planning / learning / general).
- **Runs fully offline.** Nothing leaves the browser.
- **Light + dark** themes follow the OS.

Tested with `node extension/tests/core.test.mjs` → 17 checks pass. A messy 38-token prompt compresses to 17 tokens (55% saved), and the refiner's 5 checks cover structure, filler removal, category selection, de-duplication and determinism. The composer bridge is verified separately in `tests/dom-harness.html` — ChatGPT, Gemini and Claude editors all return `ok: true` for append/replace, and all three return a clean transcript for grab (7/7 checks). The packer engine passes 10 checks, the compactor 10, and the evaluator 15. The panel was also smoke-tested in a real Chromium page: typing updates tokens and the result box, Refine produces all seven sections, saving adds to the library, and every page reports zero console errors.

---

## 6. Architecture

```
context-forge/
├─ extension/                 # the actual extension (load this folder unpacked)
│  ├─ manifest.json           # MV3, side panel, storage
│  ├─ background.js           # opens side panel on toolbar click
│  ├─ panel.html              # workbench UI
│  ├─ panel.css               # dark/light, compact side-panel layout
│  ├─ panel.js                # UI logic + state
│  ├─ packer.html             # context packer UI (v0.3)
│  ├─ packer.css              # full-page packer layout
│  ├─ packer.js               # folder reading + packer UI logic
│  ├─ compact.html            # history compactor UI (v0.4)
│  ├─ compact.css             # compactor-specific layout
│  ├─ compact.js              # compaction UI + grab handoff
│  ├─ eval.html               # prompt evaluator UI (v0.5)
│  ├─ eval.css                # report, criteria bars, ledger, signals
│  ├─ eval.js                 # evaluator UI + suite persistence
│  ├─ lib/
│  │  ├─ tokens.js            # token counting wrapper
│  │  ├─ compress.js          # 4 offline passes + structurePrompt() refiner
│  │  ├─ contract.js          # output-contract templates
│  │  ├─ diff.js              # word-level diff
│  │  ├─ library.js           # chrome.storage + localStorage fallback
│  │  ├─ pack.js              # packer engine (scoring, budget, truncation)
│  │  ├─ compact.js           # transcript parsing + brief extraction
│  │  └─ evaluate.js          # A/B comparison, constraint ledger, suite
│  ├─ content/
│  │  └─ composer.js          # generic bridge: insert + grab (ChatGPT / Claude / Gemini)
│  ├─ vendor/
│  │  └─ tokenizer.js         # bundled gpt-tokenizer (o200k), 2.7 MB
│  ├─ icons/                  # 16 / 48 / 128 px
│  └─ tests/
│     ├─ core.test.mjs        # node tests for the engine (17)
│     ├─ pack.test.mjs        # node tests for the packer (10)
│     ├─ compact.test.mjs     # node tests for the compactor (10)
│     ├─ evaluate.test.mjs    # node tests for the evaluator (15)
│     └─ dom-harness.html     # headless test for insert + grab (7)
├─ docs/
│  └─ approaches.md
├─ PLAN.md
└─ README.md
```

**Data flow (v0.1):**

```
paste prompt
   │
   ▼
tokens.js ──► before-count
   │
   ▼
compress.js ──► enabled passes ──► after-count + diff
   │
   ▼
contract.js ──► optional output contract
   │
   ▼
library.js ──► save / reload
   │
   ▼
content/composer.js ──► insert into the composer (v0.2.1)
```

No network calls in v0.1.

---

## 7. Roadmap

| Phase | Deliverable | Acceptance test |
|---|---|---|
| **v0.1 ✅** | Prompt Workbench | Paste → see tokens before/after + % saved → copy compressed text |
| **v0.2 ✅** | Inject into ChatGPT, Claude, Gemini | One click appends the optimized prompt to the current draft |
| **v0.3 ✅** | Context Packer | Pick a folder + task → budgeted bundle with include/exclude report |
| **v0.4 ✅** | History Compactor | Grab a long chat → <1k-token brief that keeps decisions and open tasks |
| **v0.5 ✅** | Evaluator | A/B compare two prompts offline; keep/lose constraints; verdict + report + suite |
| **v0.6 ✅** | Prompt Refiner | Vague prompt → structured brief with role, requirements, steps and output format; offline |
| later | AI polish (optional) | Key stored locally; rewrite keeps every constraint (verified by diff) |

---

## 8. Daily-use workflows

1. **Before sending any prompt** → paste, compress, copy. (30 seconds, 30–60% fewer tokens.)
2. **Before an agent/coding task** → pack the relevant folder into a budget, drop the bundle in.
3. **When a chat gets long** → compact history into a brief, start a fresh thread with it.
4. **Recurring tasks** → pull from the prompt library instead of rewriting.

---

## 9. How we know it works (metrics)

- **Token reduction %** on your real prompts (target 30–60%).
- **Quality must not drop** — evaluator rubric pass rate stays equal or improves.
- **Retry rate** — fewer clarifications / malformed outputs.
- **Time to send** — under a minute per prompt.

---

## 10. Constraints & risks (extension-specific)

| Risk | Mitigation |
|---|---|
| Chat sites change their DOM, breaking injection | Heuristic selectors + manual paste fallback always available |
| MV3 forbids remote scripts | Everything vendored; no CDN imports |
| Token counts are exact for OpenAI o200k, approximate for Claude/Gemini | Label clearly; add per-model encoders later if needed |
| Broad permissions scare users | Start minimal (`storage`, `sidePanel`); add host permissions only when a feature needs them |
| `eval`/inline scripts blocked by CSP | All logic in external modules; no inline handlers |
| Extension can't control provider-side caching | v0.2 helper reorders *your* context so the static prefix stays stable |

---

## 11. Open decisions (small)

1. **Next module** — optional AI polish, library tags/search/import-export, or per-model tokenizers?
2. **Context Packer input** — folder picker works; should zip/drag-drop be added?
3. **AI polish provider** — OpenAI, Anthropic, or provider-agnostic base URL?
