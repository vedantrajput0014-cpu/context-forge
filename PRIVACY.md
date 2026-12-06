# Privacy

Context Forge is designed to work entirely on your computer.

## What it does not do

- No analytics, telemetry, crash reporting, or usage tracking.
- No network requests from any extension page, service worker, or engine.
- No remote code, CDN imports, or dynamically loaded scripts.
- No accounts, sign-ups, API keys, or paid services.
- No selling, sharing, or transmitting of prompts, source code, or chat history.

## What is stored locally

| Data | Where | Why |
|---|---|---|
| Saved prompts | `chrome.storage.local` (fallback: `localStorage`) | Prompt library |
| Evaluator suites | `chrome.storage.local` | Save and reload A/B runs |
| Temporary chat handoff | `chrome.storage.session` | Pass a grabbed conversation from the tab to the compactor |

You can delete individual library entries in the panel. To remove everything, uninstall the extension or clear its storage from `chrome://extensions` → Context Forge → **Inspect views** → Application → Storage.

## Permissions

| Permission | Use |
|---|---|
| `storage` | Save prompts, evaluator suites, and the temporary chat handoff |
| `sidePanel` | Open the workbench in Chrome's side panel |
| `clipboardWrite` | Copy buttons |

The content script runs only on the origins declared in `extension/manifest.json`:

- `https://chatgpt.com/*`
- `https://chat.openai.com/*`
- `https://claude.ai/*`
- `https://gemini.google.com/*`

It reads the visible conversation when you press **Brief →**, and writes into the composer when you press **Insert →**. It does not run on any other site.

## Folder access

The Context Packer uses the browser's directory picker. It reads only the folder you select, only while packing, and keeps the result in the page. Nothing is uploaded or copied outside the extension.

## Changes

If a future version adds an optional online feature, it will be off by default, require the user's own key, and be documented here before release.

Questions or concerns: open an issue in the repository.
