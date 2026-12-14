# mirsam

**Draw a whole set of icons in one consistent style, with your own AI key.**

Give mirsam a list of words (in any language) and one reference picture. It writes what to draw for each word, draws every icon in the reference's style, and cuts each one to a transparent square of the size and weight you set.

[العربية](README.ar.md)

![Ten icons drawn by mirsam in the style of one reference picture](examples/basic/preview.png)

- **Your key, your machine.** mirsam has no server and no account. It reads your key from the environment and calls the provider directly. Nothing passes through anyone else.
- **One style.** Every request carries your reference picture, so the set looks like one family.
- **Ready to ship.** Transparent background, trimmed, padded, square, WebP or PNG, under a size budget.
- **Pay once per picture.** Pictures with the same description are drawn once; raw drawings are kept, so cutting again costs nothing.
- **You stay in charge.** Words the describer would not draw (verbs, ideas, names) are listed for you to decide, and a review page lets you mark what to redraw.

## Providers

| Role | Provider | Key |
| --- | --- | --- |
| Draws | Google Gemini (`gemini-3.1-flash-image` by default) | `GEMINI_API_KEY` |
| Draws | Gemini on Google Cloud, `vertex` (same models) | see [Gemini Enterprise](#gemini-enterprise-vertex-ai) |
| Draws | OpenAI images (the API's default image model unless you set one) | `OPENAI_API_KEY` |
| Describes | Google Gemini (`gemini-flash-latest`) | `GEMINI_API_KEY` |
| Describes | Gemini on Google Cloud, `vertex` | see [Gemini Enterprise](#gemini-enterprise-vertex-ai) |
| Describes | OpenAI (`gpt-5.4-nano`) | `OPENAI_API_KEY` |
| Describes | Anthropic Claude (`claude-opus-5-5`) | `ANTHROPIC_API_KEY` |

Claude writes descriptions; it does not draw. Every model can be changed (`--model` or `"model"` in the config). Model names change over time: check your provider's model list if a default is refused.

### Gemini Enterprise (Vertex AI)

The `vertex` provider sends the same requests to Gemini on Google Cloud, so use is billed to your Google Cloud project under its terms. Set `"provider": "vertex"` (or `--provider vertex`) and sign in one of these ways, checked in this order:

| Sign-in | Set |
| --- | --- |
| An express-mode API key | `GOOGLE_CLOUD_API_KEY` (no project needed) |
| A service account | `GOOGLE_APPLICATION_CREDENTIALS=/path/to/key.json` |
| Your Google or company account, **including company SSO** | `gcloud auth application-default login` |
| Your gcloud login | `gcloud auth login` (used through the `gcloud` command) |

No key is needed with a company account: the `gcloud` sign-in opens your company's SSO page in the browser. If your company signs in through workforce identity federation, use the login config your administrator gives you: `gcloud auth application-default login --login-config=/path/to/login-config.json`. Your account needs the Vertex AI User role (`roles/aiplatform.user`) on the project, and the project needs the Vertex AI API turned on; a Gemini Enterprise seat alone does not give API access.

`GOOGLE_CLOUD_PROJECT` names the project (a service account key, the SSO login or gcloud's config may already hold one), and `GOOGLE_CLOUD_LOCATION` the region (`global` by default). From code, `vertex({ project, location, credentials, accessToken })` takes the same settings.

## Quick start

Node.js 20 or later.

```bash
npm install --save-dev mirsam
export GEMINI_API_KEY=...            # from https://aistudio.google.com/apikey

npx mirsam init                      # icons.config.json, and .mirsam/ and .env added to .gitignore
# put your reference picture beside it as reference.png

npx mirsam describe words.txt --language ar   # one word per line
npx mirsam draw --dry                         # what will be drawn, and how many requests
npx mirsam draw
npx mirsam review                             # open .mirsam/review.html
npx mirsam check
```

To use Claude as the describer, also install its SDK: `npm install --save-dev @anthropic-ai/sdk`, then `npx mirsam describe words.txt --provider anthropic`.

## The config file

```json
{
  "$schema": "https://unpkg.com/mirsam/schema.json",
  "reference": "reference.png",
  "out": "icons",
  "size": 256,
  "format": "webp",
  "maxKB": 25,
  "padding": 0.08,
  "style": "flat cartoon icon, thick dark outline, bright saturated flat colours",
  "painter": { "provider": "gemini" },
  "describer": { "provider": "anthropic", "model": "claude-opus-5-5" },
  "icons": {
    "animals/cat.webp": { "word": "قطة", "draw": "a friendly orange cat head with pointy ears" },
    "animals/kitten.webp": { "word": "هرة", "draw": "=animals/cat.webp" }
  },
  "text": [{ "word": "يكتب", "reason": "verb" }]
}
```

| Field | Default | Meaning |
| --- | --- | --- |
| `reference` | none | The picture whose style every drawing follows. Without it, `style` alone sets the look. |
| `out` | `icons` | Where the pictures go. Paths in `icons` are inside it. |
| `size` | `256` | Side of the square pictures, in pixels. |
| `format` | `webp` | `webp` or `png`. Every path in `icons` must end with it. |
| `maxKB` | `25` | Largest picture allowed. Quality is lowered step by step to fit; a picture that still does not fit is reported, not written. |
| `padding` | `0.08` | Space around the drawing, as a share of its longer side. |
| `style` | flat cartoon | The look every picture shares, added to every request. |
| `painter`, `describer` | `gemini` | `{ "provider": ..., "model"?: ... }` |
| `icons` | | `draw` is an English description, or `=path` to copy another picture. `word` is for you. |
| `text` | | Words the describer left as text. mirsam never draws them; move one to `icons` to draw it. |

All paths are relative to the config file.

## Commands

| Command | What it does |
| --- | --- |
| `mirsam init [--provider gemini\|vertex\|openai]` | Creates `icons.config.json` and keeps `.mirsam/` and `.env` out of git. |
| `mirsam describe <words.txt> [--provider ...] [--model ...] [--language ar] [--folder animals]` | Asks the describer about words not yet in the config, adds a picture for each word it would draw, and lists the rest under `text`. |
| `mirsam draw [--only a.webp,b.webp] [--force] [--from-raw] [--dry] [--jobs 2] [--provider ...] [--model ...]` | Draws what is missing. `--dry` shows the plan and the number of requests and draws nothing. `--from-raw` cuts again from `.mirsam/raw/` with no request. |
| `mirsam review` | Writes `.mirsam/review.html` (mark each picture good or redo, with a note; copy the redo list) and numbered contact sheets. |
| `mirsam check` | Every picture is there, square at `size`, in `format`, under `maxKB`; a copy whose source looks like a text card is flagged. Exits 1 on a problem, for CI. |
| `mirsam prompts [--only ...] [--force]` | Prints each missing drawing's full request and the `raw` file to save it to, as JSON, for your own image tool. Then run `mirsam draw --from-raw`. |
| `mirsam describe --answers answers.json` | Adds descriptions you or an agent wrote, with no request. `mirsam describe words.txt --instructions` prints the rules to follow. |
| `mirsam skill [--dir .agents/skills]` | Installs the agent skill described below. |
| `mirsam mcp` | Serves the commands to an AI agent as MCP tools. See below. |

## Without an API key: your agent draws

If your coding agent can make pictures itself (Google Antigravity, for example, signed in with your company account), it can draw the set with no API key: mirsam writes the requests, the agent draws each one with its own image tool, and mirsam cuts, reviews and checks the result. The agent also writes the descriptions itself.

```bash
npx mirsam skill                     # writes .agents/skills/mirsam/SKILL.md in this project
```

Then ask the agent, for example: "Draw icons for these words with mirsam: قطة، شمس، كتاب". The skill takes it through `describe --answers`, `prompts`, `draw --from-raw`, `review` and `check`. Use `--dir` for another skills folder (`.claude/skills` for Claude Code, `~/.gemini/config/skills` for every Antigravity project).

The set stays alike only if the agent's image tool takes the reference picture; if it does not, the skill tells the agent to say so, and `style` alone holds the set together.

## From an AI agent (MCP)

`mirsam mcp` is an MCP server over stdio, so an agent such as Google Antigravity, Claude Code or Cursor can describe, draw, review and check for you. Add it to the agent's MCP config (in Antigravity: Agent panel, MCP servers, Manage, View raw config):

```json
{
  "mcpServers": {
    "mirsam": {
      "command": "npx",
      "args": ["-y", "mirsam", "mcp"],
      "env": { "GOOGLE_CLOUD_API_KEY": "..." }
    }
  }
}
```

Put the key for your provider in `env` (here for `vertex`; or `GEMINI_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`). This file lives on your machine, outside any repository; an agent started from your shell can use the shell's variables instead.

| Tool | Does |
| --- | --- |
| `mirsam_init` | Creates the config. |
| `mirsam_describe` | Words (a list or a file) to descriptions in the config. |
| `mirsam_draw` | Draws what is missing; `dry: true` counts the requests first. Reports progress. |
| `mirsam_review` | Writes the review page and returns the contact sheets as pictures, so the agent can look at the set. |
| `mirsam_check` | The same checks as `mirsam check`. |

Every tool takes `config`: give the absolute path, since the agent may start the server in another folder. The server tells the agent to run `mirsam_draw` with `dry: true` and ask you before any paid drawing.

All commands take `-c, --config <file>`.

## From code

```ts
import { claude, describeWords, draw, gemini, readWords } from 'mirsam';
import { readFileSync } from 'node:fs';

await describeWords({
  config: 'icons.config.json',
  describer: claude(),
  words: readWords(readFileSync('words.txt', 'utf8')),
  language: 'ar',
});

const report = await draw({
  config: 'icons.config.json',
  painter: gemini({ model: 'gemini-3.1-flash-image' }),
  onProgress: (event) => console.log(event),
});
console.log(report.drawn.length, 'drawn,', report.failed.length, 'failed');
```

Also exported: `review`, `check`, `init`, `planIcons`, `processDrawing`, `openaiImage`, `openai`, and the types.

## Add your own provider

A painter is any object with a `name` and a `draw` method that returns PNG bytes; a describer has `describe`. No change to mirsam is needed:

```ts
import { draw, type Painter } from 'mirsam';

const myPainter: Painter = {
  name: 'my-service',
  async draw({ prompt, reference, size, signal }) {
    const response = await fetch('https://example.com/draw', {
      method: 'POST',
      headers: { authorization: `Bearer ${process.env.MY_KEY}` },
      body: JSON.stringify({ prompt, reference: reference?.toString('base64'), size }),
      signal,
    });
    return Buffer.from(await response.arrayBuffer());
  },
};

await draw({ config: 'icons.config.json', painter: myPainter });
```

A describer returns, for each word, `{ word, name, draw, reason? }`: `name` is a short English file name, and `draw` is `null` for a word that should stay text.

## Getting good pictures

- **The reference sets the style** more than any words. Use one clear, simple picture on a white background, in the look you want.
- **Describe the thing and one detail that tells it apart:** "a classic round soccer ball with black and white patches" rather than "a ball", which may come back as another kind of ball.
- **Abstract words come out vague.** The describer leaves verbs, ideas and names as text; draw them only when you can name one concrete thing that shows them.
- **Always look at the set.** `mirsam review` and its contact sheets make it quick. Redraw with `mirsam draw --only path --force`, after improving the description if needed.
- **Fix the cut, not the drawing:** if a picture is cut badly, change `padding` and run `mirsam draw --from-raw --force`. It costs nothing.

## Cost

Every drawing and every describe batch (40 words) is one request to your provider, billed to your key. Run `mirsam draw --dry` first to see the number. Prices: [Gemini](https://ai.google.dev/pricing), [Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/pricing), [OpenAI](https://openai.com/api/pricing), [Anthropic](https://www.anthropic.com/pricing).

## Security

- Keys are read from the environment only. mirsam never writes, logs or prints a key; error messages carry the provider's status and a short, key-free part of its answer.
- Keep keys out of the config file. `mirsam init` adds `.env` and `.mirsam/` to `.gitignore`.
- You are responsible for following each provider's usage policies for what you draw.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| `no API key. Set GEMINI_API_KEY ...` | Export the key named in the message in the same shell. |
| `vertex: no Google Cloud credentials` | Use one of the sign-ins under [Gemini Enterprise](#gemini-enterprise-vertex-ai). |
| `vertex: HTTP 403` | Your account lacks the Vertex AI User role on the project, or the Vertex AI API is off. Ask your Google Cloud administrator. |
| `vertex: HTTP 404` | The model is not offered in that location: set `GOOGLE_CLOUD_LOCATION`, or another model with `--model`. |
| `HTTP 429` after retries | The provider's rate or daily limit. Wait, or lower `--jobs`. |
| A picture with text in it | Add the detail to its description, then `mirsam draw --only path --force`. |
| A white fringe or a cut edge | Raise `padding`, then `mirsam draw --from-raw --force`. |
| `still N KB at the lowest quality` | Raise `maxKB`, lower `size`, or ask for a simpler drawing. |
| `is not in "icons"` | `--only` takes the picture paths as written in the config. |

## License

[MIT](LICENSE)
