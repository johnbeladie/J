# Fund Administration — Organizational Structure

A single-page static site laying out a fund administration operating model
(front/middle/back office, investor services, reporting, technology platform),
modeled on the structure of SS&C Technologies (ssctech.com).

## Local preview

```bash
npx serve .
```

Then open the printed localhost URL.

## Deploy: GitHub → Vercel

1. **Create a GitHub repo** (this folder is already a git repo — see below).

   ```bash
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```

   (Create the empty repo first at https://github.com/new — do NOT initialize it
   with a README, so the push doesn't conflict.)

2. **Import into Vercel**
   - Go to https://vercel.com/new
   - Click **Import Git Repository**, authorize GitHub if prompted, and select this repo
   - Framework preset: **Other** (it's a static site — no build step needed)
   - Leave build/output settings blank and click **Deploy**

3. **Done.** Vercel auto-builds a production URL immediately, and every future
   `git push` to `main` triggers a new deployment automatically. Pushes to other
   branches / PRs get their own preview URLs.

## Project structure

```
fund-admin-app/
├── index.html      # the full report — org chart, service lines, lifecycle, segments
├── vercel.json      # static site config (clean URLs)
├── package.json     # metadata + local preview script
└── README.md
```

## Source

Structure adapted from SS&C Technologies' public site:
- https://www.ssctech.com/
- https://www.ssctech.com/solutions/fund-administration
- https://www.ssctech.com/industry/hedge-fund/hedge-fund-administration
