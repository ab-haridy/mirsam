# Changelog

This project follows [Semantic Versioning](https://semver.org/). Until 1.0.0, a minor version may change the API.

## 0.1.1 (2026-12-09)

- The package holds only built code: minified, without source maps.

## 0.1.0 (2026-12-09, withdrawn)

First release.

- `init`, `describe`, `draw`, `review` and `check` commands, and the same from code.
- Painters: Google Gemini and OpenAI images. Describers: Google Gemini, OpenAI and Anthropic Claude (through the optional `@anthropic-ai/sdk`).
- Keys from the environment only; nothing is written or printed.
- One drawing per distinct description; copies with `=path`; raw drawings kept for `--from-raw`.
- Transparent background from the edges inward, trim, padding, square, WebP or PNG under a size budget.
- Review page with good/redo marks and numbered contact sheets; `check` flags copies of text cards.
