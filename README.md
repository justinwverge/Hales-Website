# Hale's Heating & Cooling — haleshvac.com (production)

This branch is what Netlify publishes to haleshvac.com.

- `site/` — the live website (built output)
- `_source/` — generator: `cd _source && python3 build.py` writes `dist/`; copy it into `site/`
- Contact form submissions arrive in Netlify → Forms (set email notifications to office@haleshvac.com)

## Workflow
- `staging` = test site (Netlify branch deploy, noindex). All edits land here first.
- `production` = live haleshvac.com. Updated only by merging `staging` → `production` when approved.
- Every version is kept in Git history; Netlify also keeps every deploy for one-click rollback.
