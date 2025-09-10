# 5e AI Solutions — Static Site

A minimal, production-ready static site for 5e AI Solutions. Uses Tailwind via CDN for speed (no build step).

## Quick Deploy

### Netlify (fastest)
1. Create a site on Netlify and drag/drop this folder, or push to GitHub and **New site from Git**.
2. Build settings: **No build command**; **Publish directory** = `./`.
3. Add your domain in Netlify → **Domain management** and follow DNS prompts.

### Vercel
1. Import your GitHub repo into Vercel.
2. Framework: **Other** (static).
3. Output directory: `./` (defaults fine).

## Connect your domain (Porkbun)

**Netlify**
- `www` **CNAME** → `YOUR-SITE.netlify.app`
- Root `@` ALIAS/ANAME → `YOUR-SITE.netlify.app` (or Netlify A records)
- Enable HTTPS in Netlify.

**Vercel**
- Root `@` **A** → `76.76.21.21`
- `www` **CNAME** → `cname.vercel-dns.com`
- Add domain in Vercel → **Settings → Domains** and verify.

## Edit Content

Edit `index.html` directly and commit/push to GitHub. No tooling required.
To switch to a React build later, migrate the component from ChatGPT canvas into a Vite/Next app.

## Optional
- Replace Calendly link in the Contact section
- Swap in your logo and brand colors
- Add analytics (e.g., Plausible, GA4)
