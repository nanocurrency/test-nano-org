# Agent instructions — test-nano-org (test.nano.org)

Small static landing page. Live at **test.nano.org**, served by **GitHub
Pages** (Jekyll) from the repo root.

Task tracking is **beads** — run `bd prime` first.

## What's here

`index.html` + `css/` + `images/` + `js/` — a static Webflow-exported page.
No build step, no server code.

## Make a change and ship it

Edit the files and push to the branch GitHub Pages serves; the site updates
automatically. (A Cloudflare Pages workflow also exists in
`.github/workflows/deploy.yml` for a possible future move, but the live origin
is currently GitHub Pages — `server: GitHub.com`.)

## Infra

Static site, minimal shared infra. For the overall nano.org topology see the
**[shared infra map](https://github.com/nanocurrency/nano-org/blob/main/docs/agents/INFRA.md)**.

## Agent-doc policy — IMPORTANT (this repo is served from its root)

GitHub Pages publishes the repo root, so a root file like `README.md` is
publicly fetchable. To keep agent docs from leaking:

- **`_config.yml`** lists `AGENTS.md`/`CLAUDE.md` under `exclude:`, so Jekyll
  drops them from the built site (they return 404).
- **`_redirects`** is present too (inert on GitHub Pages — Jekyll ignores
  `_`-prefixed files — but it guards the docs automatically if this site is
  ever moved to Cloudflare Pages, which serves the root directly).

Verify: `curl -sI https://test.nano.org/AGENTS.md` → expect `404`.
