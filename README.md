# robotdojo.ai

The public site, served by Vercel from `apps/` (`vercel.json`, which also sends retired app paths home).

- Pages: `apps/index.html` and the legal pages (`privacy`, `terms`, `licensing`).
- Crawlers: `apps/static/robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`.
- `apps/hosted.json`: hosted dojo's operator settings (price, payment and billing links, the join service, the repo
  customers clone), which a customer's clone of dojo fetches. They live here, never in dojo.
- `apps/setup.html`: where the payment link sends a payer (its after-completion URL,
  `https://robotdojo.ai/setup?checkout={CHECKOUT_SESSION_ID}`; `/joined` redirects here): the line with their checkout code to paste into
  Claude Code.

Moved here on 2026-12-01 from the retired Robot Dojo repo's `apps/` folder, as built at its commit 091cab4, without
that system's personal job templates (`static/launch-agents/`).
