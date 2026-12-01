# robotdojo.ai

The public site, served by Vercel from `apps/` (`vercel.json`; `middleware.js` sends the retired app paths home).

- Pages: `apps/index.html` and the legal pages (`privacy`, `terms`, `licensing`, `auth-google-guidance`).
- Crawlers: `apps/static/robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`.
- `apps/hosted.json`: hosted dojo's operator settings (price, payment and billing links, the join service, the GitHub
  sign-in app, the repo customers clone), which a customer's clone of dojo fetches. They live here, never in dojo.

Moved here on 2026-12-01 from the retired Robot Dojo repo's `apps/` folder, as built at its commit 091cab4, without
that system's personal job templates (`static/launch-agents/`).
