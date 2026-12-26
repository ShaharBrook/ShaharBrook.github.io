# Agent guide — ShaharBrook.github.io

Static bilingual portfolio site (plain HTML/CSS/JS). No build step, no
framework. Push to `main` and GitHub Pages serves it from the branch root.

## Pull requests and auto-merge

Coding-agent PRs are merged by **GitHub Actions**, not by the agent.

1. Open the PR as a **draft** on a branch named `cursor/...`.
2. Run your own verification before asking for merge:
   - Confirm required files still exist (`index.html`, `assets/css/styles.css`,
     `assets/js/main.js`, `.nojekyll`).
   - `grep -c 'class="fill"' index.html` should be `0`.
   - Spot-check the site in a browser (or preview) for layout/RTL and links.
   - If you touched performance-sensitive markup/CSS, run Lighthouse when useful.
3. Only when everything you checked passes, mark the PR **Ready for review**.
4. Auto-merge (`.github/workflows/auto-merge.yml`) then merges into `main` once
   every CI check on the head SHA is green (success / neutral / skipped).

### When to add `needs-review`

Add the **`needs-review`** label so the PR waits for Shahar (auto-merge will
not touch it) when the change involves anything sensitive, including:

- Database migrations or schema (e.g. Prisma) — N/A for this static site today
- Authentication / authorization
- Payments
- Secrets or environment variables
- CI / GitHub Actions workflow files
- Deploy or infra config (GitHub Pages settings, DNS, Cloudflare, Railway, etc.)
- Deleting data or files that hold user data
- Anything Shahar asked to see first

When in doubt, add **`needs-review`**.

Use **`do-not-merge`** to block auto-merge for any other reason.

### Hard rules

- **Never merge the PR yourself.**
- **Never force-push to `main`.**
- Do not open agent work from forks; auto-merge only accepts same-repo
  `cursor/*` branches targeting `main`.

## Deploy

GitHub Pages serves from the `main` branch (`/` root). There is no Actions-based
deploy workflow; a merge to `main` is enough for Pages to update.
