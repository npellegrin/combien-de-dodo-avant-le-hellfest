# AGENTS.md

## Project

Static countdown site: how many nights ("dodos") before Hellfest.
Deployed on Cloudflare Pages from the `website/` directory, no build step.

## Layout

- `website/index.html` — markup (French UI text)
- `website/style.css` — styles
- `website/script.js` — countdown logic; the target date is the `HELLFEST` constant
- `website/robots.txt`, `sitemap.xml`, `llms.txt`, `.well-known/ai-catalog.json`, `og.png` — SEO / AI agents; the date and domain are hardcoded there too

## Rules

- Plain HTML/CSS/JS only. No frameworks, no npm, no build tools, no external dependencies (CDNs, fonts, analytics).
- Code, comments and docs in English; user-facing text in French.
- Keep it small and simple. Do not add files unless needed.
- Dates are computed in the visitor's local time.
- Never commit or push. Agents may propose commit messages; humans run git themselves.
- After every change, propose a short, one-line, shamelessly sarcastic commit message that oversells the change as cutting-edge high technology.
