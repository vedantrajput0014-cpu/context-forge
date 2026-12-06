# Contributing to Context Forge

Thanks for taking the time to improve Context Forge. This project is intentionally small: vanilla JavaScript, no build step, no runtime dependencies, and no network calls.

## Ground rules

1. **Keep the core offline.** Compression, refinement, packing, compaction, and evaluation must work without an API key or network access.
2. **Do not add remote code.** Manifest V3 forbids it, and it breaks the privacy promise. Vendor anything you need.
3. **Keep engines pure.** Files in `extension/lib/` should be importable by Node and testable without a browser. DOM and `chrome.*` access belongs in the page scripts.
4. **Preserve user data.** Never delete a saved prompt or evaluator suite without an explicit user action.
5. **Match the existing style.** Two-space indentation, single quotes, semicolons, ES modules, and small exported functions.

## Local setup

Requirements: Node.js 20 or newer and a Chromium browser (Chrome or Edge 114+).

```bash
git clone <your-fork-url>
cd context-forge
npm test
```

There is nothing to install. `npm test` runs the four engine suites directly with Node.

To load the extension:

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Choose **Load unpacked** and select the `extension/` directory.
4. Pin Context Forge and open the side panel.

After changing extension code, click **Reload** on the extension card and reopen the side panel. Changes to a content script also require refreshing the chat tab.

## Where things live

| Path | Purpose |
|---|---|
| `extension/lib/compress.js` | Compression passes and `structurePrompt()` refiner |
| `extension/lib/pack.js` | Packer scoring, budget, and truncation |
| `extension/lib/compact.js` | Transcript parsing and brief extraction |
| `extension/lib/evaluate.js` | Constraint extraction, A/B comparison, suite aggregation |
| `extension/content/composer.js` | Insert + grab bridge for supported chat sites |
| `extension/panel.js` | Workbench UI and state |
| `extension/tests/*.test.mjs` | Node test suites |
| `extension/tests/dom-harness.html` | Browser harness for insert + grab |

## Adding a compression pass

1. Add a pass object to `PASSES` in `extension/lib/compress.js` with an `id`, label, description, and transform function.
2. Make the transform a pure string-to-string function.
3. Never transform inside fenced code blocks. The `compress()` pipeline protects them; keep new passes inside that pipeline.
4. Add a check to `extension/tests/core.test.mjs`, including a case that proves code fences are untouched.
5. Update the pass count and examples in `README.md` if the user-visible behavior changes.

## Adding a test

Each suite uses a tiny local `ok(name, fn)` helper and `node:assert/strict`. A failed assertion exits non-zero, which is what CI relies on.

```js
ok('describes the expected behavior', () => {
  assert.equal(myEngine('input'), 'expected');
});
```

Run one suite with `npm run test:core`, `npm run test:pack`, `npm run test:compact`, or `npm run test:evaluate`.

## Browser harness

Open `extension/tests/dom-harness.html` in Chromium. It loads the real `content/composer.js`, simulates the three supported editors, and prints a JSON report with `passed` and `total`. All checks should pass.

## Versioning and releases

1. Bump `version` in `extension/manifest.json` and `package.json`.
2. Update every visible version pill in the extension pages (`v0.6.1` today).
3. Add a `CHANGELOG.md` entry.
4. Run `npm test` and the DOM harness.
5. Reload the unpacked extension and smoke-test all five pages: workbench, packer, compactor, evaluator, and the side panel itself.

## Pull requests

- Keep each pull request focused on one behavior.
- Explain the problem, the change, and how you verified it.
- Include test output or a short screen recording for UI changes.
- Do not commit `node_modules`, build output, personal prompts, API keys, or local data.

## Reporting bugs

Open a GitHub issue with:

- Chrome/Edge version and operating system.
- What you expected and what happened.
- Exact steps to reproduce, including the prompt or folder shape when relevant.
- Console errors from the extension page (`chrome://extensions` → **Inspect views**).
- A screenshot when the problem is visual.

Please do not include private prompts, API keys, or proprietary source code in an issue.
