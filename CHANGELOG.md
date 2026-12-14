# Changelog

This project follows [Semantic Versioning](https://semver.org/). Until 1.0.0, a minor version may change the API.

## 0.3.0 (2026-12-14)

- Draw with no API key, with your agent's own image tool: `mirsam prompts` (and the MCP tool `mirsam_prompts`) lists each missing drawing's request and the `raw` file to save it to; `mirsam draw --from-raw` then cuts them.
- `mirsam describe --answers answers.json` (and `answers` in `mirsam_describe`) adds descriptions an agent or a person wrote, with no request; `--instructions` prints the rules to follow.
- `mirsam skill` installs an agent skill (`SKILL.md`, shipped in the package) that runs the whole set this way, for Antigravity, Claude Code and other agents that read skills.

## 0.2.0 (2026-12-14)

- New `vertex` provider, painter and describer: Gemini on Google Cloud (Vertex AI, part of Gemini Enterprise). Signs in with an express-mode key (`GOOGLE_CLOUD_API_KEY`), a service account key file, gcloud's application-default login (a Google account or company SSO, including workforce identity federation), or the `gcloud` command line, with no new dependency.
- `mirsam mcp`: an MCP server over stdio with the tools `mirsam_init`, `mirsam_describe`, `mirsam_draw` (with progress and cancelling), `mirsam_review` (returns the contact sheets as pictures) and `mirsam_check`, for agents such as Antigravity, Claude Code or Cursor. No new dependency.
- Gemini requests now name the `user` role, which Vertex AI requires.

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
