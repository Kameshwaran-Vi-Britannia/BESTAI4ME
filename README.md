# BestAI4Me

A single-file, browser-only app that helps you find which AI fits you best. Run a short guided session, paste (or generate) each AI's answer, let AI judges score the answers blind, confirm the winner yourself, and get a ranked verdict.

**Live website:** [Open BestAI4Me](https://kameshwaran-vi-britannia.github.io/BESTAI4ME/)

## What's new in v2

v2 adds judge-agreement and "too close to call" warnings, a plain-language summary of each result, and an optional reference answer for judges to check against. You can also edit your scoring criteria, start from ready-made presets (General, Coding, Customer support), and export results as CSV or JSON.

## How it works

1. **Setup:** list the AIs you use (up to 10), set what matters to you, and optionally connect judge APIs.
2. **Arena:** pick a scenario pack and number of rounds. For each round, send the prompt to every AI and paste each answer (or a whole chat), or tap **Generate** if an API connection is set up.
3. **Blind judging:** answers are shuffled and labelled A, B, C, so names stay hidden. Judges score them, and you confirm or override the suggested winner. Names are revealed only after you confirm.
4. **Verdict:** once the session is finished, you see the ranking, charts, and the best AI per scenario.

You are always the final decision maker. With no judge connected, you can read the answers and pick winners yourself.

## Scoring

- **Quality criteria** (higher is better): accuracy, reasoning, clarity, completeness, honesty about uncertainty, and practical usefulness. Sliders set how much each one matters to you.
- **Style criteria** (a position between two opposites): concise to detailed, precise to creative, casual to formal, cautious to direct. A separate slider sets how much style counts versus quality.
- **Presets:** one-click weight presets (Student, Coder, Writer) are available as starting points.
- Judges score every criterion from 0 to 10. A judge never scores its own AI's answer when other judges exist.
- With two passes enabled, each judge scores twice with the answer order flipped. If the scores change noticeably, the round is flagged as unstable.

## Verdict

- AIs are ranked by **Elo**, calculated from the winners you confirmed.
- An AI needs at least 3 rounds before it is ranked.
- The Verdict also shows win rate with a 95% interval, a pictograph of every round, how often you agreed with the judge panel, average scores under your current preferences, a strength radar chart, and the best AI per scenario.
- The verdict is locked until a fixed-length session is finished.
- Results from few rounds are labelled as a hint, not a final answer.

## Connect an AI API

1. In **Setup → API connections**, tap **Add API connection**.
2. Paste your key. The app guesses the provider from the key format, or you can choose a provider or a custom endpoint.
3. Tap **Detect models** to load the provider's model list, then check the **Model ID**.
4. Set the **AI name** to match a name in your list to get a **Generate** button in the Arena.
5. Tick **Use as a judge** to include the connection in the judge panel.

Supported formats are Google Gemini (`generateContent`), Anthropic Messages, and OpenAI-compatible chat completions (OpenAI, OpenRouter, Groq, xAI, Perplexity, DeepSeek, Mistral, Together, Cerebras, and similar). A custom endpoint works only if it follows one of these formats. Some providers block browser calls (CORS); in that case, paste the answers manually. For judging, choose a general chat model, not a guard, classifier, moderation, embedding, or speech model.

## API key handling

Keys are saved in this browser's local storage so the static app can use them. They are excluded from backups and exports, and they are not embedded in `index.html` or sent to GitHub. Browser storage is not secure secret storage: anyone with access to the browser may be able to read a key. Provider APIs receive the key with each request, and your prompts and answers are sent to them when you generate or judge.

This is convenient for a personal tool but not suitable for valuable production keys. Use keys with provider-side restrictions and low usage limits, and revoke a key if you think it was exposed.

## Backup, restore, and export

- **Download backup** saves your AI list, weights, criteria, rounds, and connection details, without API keys.
- **Import** adds new rounds from a backup and skips duplicates. Older backups remain compatible.
- **Export results** downloads your rounds and ranking as CSV or JSON.
- **Reset everything** clears all rounds, settings, and keys from this browser.

Data is stored in the browser under the `b4m3` key. Browsers can clear local storage, so keep a downloaded backup somewhere safe.

## Run on GitHub Pages

1. Add `index.html` and this `README.md` to your repository.
2. Open **Settings → Pages** and publish from the branch and folder that contain `index.html` (commonly `main` and `/ (root)`).
3. Open the site URL. There is no backend, build step, or package installation.

Chart.js loads from jsDelivr. If the CDN is unavailable, everything still works except the charts.

## Built-in tools

- **Demo data:** loads clearly labelled made-up rounds so you can explore the Verdict. Clear it before real use.
- **Self-test:** runs quick checks on the scoring, ranking, and export logic.

## API references

- [Gemini `generateContent` API](https://ai.google.dev/api/generate-content)
- [Anthropic Messages API](https://platform.claude.com/docs/en/api/messages)
- [OpenAI Chat Completions API](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)
- [OpenAI API key safety guidance](https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety)
- [OpenRouter API quickstart](https://openrouter.ai/docs/quickstart)
