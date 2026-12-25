# Hosting knightstables.net

This is a static site (a single `index.html`), so it can be hosted for free.
The easiest path is **GitHub Pages**, since the code already lives in this
GitHub repository.

## Option 1: GitHub Pages (recommended, free)

### 1. Publish the site

1. Merge this branch into `main` (or push it directly to `main`).
2. On GitHub, open the repository → **Settings** → **Pages**.
3. Under **Build and deployment**, set:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)`
4. Click **Save**. Within a minute or two the site is live at
   `https://stealthsilent1.github.io/Knight-stables-website/`.

### 2. Connect the knightstables.net domain

1. In GoDaddy, open the DNS settings for `knightstables.net` and replace
   the existing `@` A records and `www` record with these:

   | Type  | Host/Name | Value                 |
   |-------|-----------|-----------------------|
   | A     | `@`       | `185.199.108.153`     |
   | A     | `@`       | `185.199.109.153`     |
   | A     | `@`       | `185.199.110.153`     |
   | A     | `@`       | `185.199.111.153`     |
   | CNAME | `www`     | `stealthsilent1.github.io` |

2. Back in GitHub **Settings → Pages**, enter `knightstables.net` under
   **Custom domain** and save. (The `CNAME` file in this repo keeps that
   setting from being lost on future deploys.)
3. Once the DNS check passes (can take from minutes up to ~24h), tick
   **Enforce HTTPS**. GitHub provisions a free SSL certificate
   automatically.

### 3. Updating the site later

Edit `index.html`, commit, and push to `main` — GitHub Pages redeploys
automatically within a minute.

## Option 2: Netlify or Vercel (also free)

1. Sign up at netlify.com or vercel.com with your GitHub account.
2. Click **Add new site → Import from Git** and pick this repository.
3. No build command is needed (it's plain HTML) — deploy.
4. Add `knightstables.net` under the site's **Domain settings** and follow
   their DNS instructions (they also provide free HTTPS).

## Before pointing the domain here

Changing the GoDaddy DNS records takes the old GoDaddy-built site offline,
so do that step last, after checking the new page at
`https://stealthsilent1.github.io/Knight-stables-website/`.
Leave any MX records in GoDaddy DNS alone; they handle email.
