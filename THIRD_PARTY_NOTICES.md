# Third-party notices

Context Forge vendors the following third-party software. No other third-party
code is included in this repository.

## gpt-tokenizer

- **Project:** https://github.com/niieani/gpt-tokenizer
- **Package:** `gpt-tokenizer`
- **License:** MIT
- **Vendored file:** `extension/vendor/tokenizer.js`
- **What it provides:** Pure JavaScript BPE tokenization for OpenAI's `o200k_base` encoding, used for exact token counts in every tool. The bundled file is a minified ESM build with the `o200k_base` vocabulary embedded.
- **Modifications:** None. The file is used as a vendored build artifact.

```text
MIT License

Copyright (c) 2023-2024 Bazyli Brzoska

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## OpenAI tokenizer data

The `o200k_base` vocabulary is distributed by OpenAI as part of its
open-source tokenizer tooling. Token counts are exact for the GPT-4o family and
approximate for other model families. Context Forge is not affiliated with or
endorsed by OpenAI.

## Chat site names

ChatGPT, Claude, and Gemini are trademarks of their respective owners. Context
Forge is an independent project and is not affiliated with OpenAI, Anthropic, or
Google.
