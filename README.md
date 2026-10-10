# Oscar Kate — portfolio site (v0)

Plain static HTML/CSS. No build step, no JavaScript, no trackers. Works on GitHub Pages and Cloudflare Pages as-is.

```
index.html              # all sections
assets/style.css
assets/resume-placeholder.pdf   # TODO(Oscar): replace with real resume
_headers                # security headers (Cloudflare Pages reads this; GitHub Pages ignores it)
.nojekyll               # tell GitHub Pages not to run Jekyll
evidence/               # domain check notes (exclude from deploy if you want: see below)
preview.png / preview-mobile.png  # local screenshots
```

Before publishing: fill every `TODO(Oscar)` (`grep -n "TODO(Oscar)" index.html`), replace the resume PDF, and remove `<meta name="robots" content="noindex">`.

## Local preview
```
python3 -m http.server 8080   # open http://localhost:8080
```

## Deploy option A — GitHub Pages (free)
1. Create a **public** repo (e.g. `ecs7723158/ecs7723158.github.io` for a root URL, or `portfolio`).
2. `git remote add origin git@github.com:ecs7723158/<repo>.git && git push -u origin main`
3. Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
4. URL: `https://ecs7723158.github.io/` (user-site repo) or `https://ecs7723158.github.io/<repo>/`.

Custom domain on GitHub Pages:
1. Settings → Pages → Custom domain → `www.<domain>`; this commits a `CNAME` file.
2. DNS at your registrar:
   - `www`  CNAME → `ecs7723158.github.io`
   - apex `@` A → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     (AAAA → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`)
3. Verify the domain in GitHub account settings (Pages → Verified domains) to prevent takeover, then tick **Enforce HTTPS**.

## Deploy option B — Cloudflare Pages (free)
1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick the repo.
2. Framework preset: **None**; build command: *(empty)*; output directory: `/`.
3. URL: `https://<project>.pages.dev`.
   Or without git: `npx wrangler pages deploy . --project-name <project>`.

Custom domain on Cloudflare Pages:
- If the domain is registered at / uses Cloudflare DNS: Pages project → Custom domains → add `<domain>` and `www.<domain>`; Cloudflare creates the records and the certificate.
- If DNS is elsewhere: add `www` CNAME → `<project>.pages.dev` (an apex domain requires moving DNS to Cloudflare).
- `.dev` domains are HSTS-preloaded — HTTPS is mandatory, which both hosts provide automatically.

## Privacy rules for this site
Only verified facts. Never add: student ID, employer/military/org details, advisor email, personal Gmail, health data, tokens, stock content framed as advice, or unmeasured thesis numbers.
