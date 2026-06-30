# Signature IT Solutions — Website

A fast, modern, fully static corporate website for **Signature IT Solutions**
(domain: **signatureit.in**), built to run for free on **Cloudflare Pages**.

Inspired in structure by a typical system-integrator site (Home, About,
Solutions, Products, Contact). No build step, no framework — just HTML, CSS and
a little vanilla JS, so it loads instantly and costs nothing to host.

## Project structure

```
signatureit/
├── public/                 ← everything Cloudflare Pages serves
│   ├── index.html          ← Home
│   ├── about.html
│   ├── solutions.html
│   ├── products.html
│   ├── contact.html
│   ├── _headers            ← security + cache headers
│   ├── robots.txt
│   ├── sitemap.xml
│   └── assets/
│       ├── css/styles.css
│       ├── js/main.js
│       └── favicon.svg
├── wrangler.toml           ← Cloudflare Pages config
├── package.json            ← dev/deploy scripts
└── README.md
```

## Preview locally

Any static server works. Two easy options:

```bash
# Option A — Cloudflare's own dev server (matches production)
npx wrangler pages dev public

# Option B — plain static server
npx http-server public -p 8080 -c-1
```

Then open http://localhost:8080 (or the URL wrangler prints).

## Deploy to Cloudflare Pages (free tier)

You have two paths. **Git-connected is recommended** (auto-deploys on every push).

### Path 1 — Connect a Git repo (recommended)

1. Push this folder to GitHub/GitLab.
2. In the Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
3. Pick the repo. Set:
   - **Build command:** *(leave empty)*
   - **Build output directory:** `public`
4. Click **Save and Deploy**. Done — you get a `*.pages.dev` URL.

### Path 2 — Deploy from your machine with Wrangler

```bash
# 1. Install deps (one time)
npm install

# 2. Log in to Cloudflare (opens a browser once)
npx wrangler login

# 3. Deploy
npm run deploy
# (equivalent to: npx wrangler pages deploy public --project-name=signatureit)
```

The first deploy creates the `signatureit` Pages project automatically and
prints a live `https://signatureit.pages.dev` URL.

## Point signatureit.in at the site

1. Add **signatureit.in** as a site/zone in Cloudflare (free plan), and set your
   domain registrar's nameservers to the ones Cloudflare gives you.
2. In your Pages project → **Custom domains → Set up a custom domain** → enter
   `signatureit.in` (and `www.signatureit.in`). Cloudflare adds the DNS records
   and provisions SSL automatically.

## Add the logo files (required)

The pages reference two logo images. Save the company logo files here (PNG with a
transparent or white background works best):

| Save as                          | Which logo                                         |
|----------------------------------|----------------------------------------------------|
| `public/assets/logo.png`         | Compact logo (the "Signature — IT Solutions" mark) |
| `public/assets/logo-full.png`    | Full logo with the tagline "Signing the new future of technology" |

> Until these files exist, the site automatically falls back to a clean text
> logo, so nothing looks broken — but add the real PNGs before going live.

## Before you go live — confirm the details

Real company details from the brochure are already baked in (offices, phones,
"since 2010" story, services, brands). Still worth a final check:

| Item                     | Notes                                              |
|--------------------------|----------------------------------------------------|
| `sales@signatureit.in`   | Live email used in the footer, contact page and form |
| Address                  | 810, Skylark Building, Nehru Place, New Delhi 110019 |
| Phone numbers            | +91-9958117168, 011-40374168, 011-26204680         |
| Social links (`href="#"`)| Add real LinkedIn / Facebook / Instagram URLs      |
| Client logos             | About-page "Satisfied Clients" shows names — drop logo files in `public/assets/clients/` to use images |
| Stats (`data-count`)     | "14+ years, 6 industries, 15+ partners" — adjust if needed |

### Make the contact form actually send (optional)

Right now the form opens the visitor's email client (a free, no-backend
fallback). To collect submissions instead, the easiest free options are:

- **Cloudflare Pages Functions + an email API** (Resend/MailChannels), or
- A free form service like **Formspree** / **Web3Forms** — paste their endpoint
  into the `<form action="...">` and remove the JS `preventDefault` handler.

## License

© Signature IT Solutions. All rights reserved.
