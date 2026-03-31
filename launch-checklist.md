# Website Launch Checklist

Follow this exact order every time you launch a new site.

---

## Before You Ask Claude to Build

- [ ] Buy the domain (Porkbun, GoDaddy, Namecheap)
- [ ] Create GA4 account → copy G-XXXXXXXXXX ID
- [ ] Create a new GitHub repo for the site (name it the business domain, no spaces)

---

## Getting the Site Built

- [ ] Send Claude the vibe prompt
- [ ] Pick color/font option (1, 2, or 3)
- [ ] Fill out client-intake.md and send to Claude
- [ ] Claude builds and pushes 4 files to GitHub repo

---

## Verify GitHub Has All 4 Files

- [ ] `index.html` at root
- [ ] `_redirects` at root
- [ ] `sitemap.xml` at root
- [ ] `netlify.toml` at root
- [ ] No subfolders

---

## Deploy to Netlify

- [ ] Go to app.netlify.com → Add new site → Import from Git
- [ ] Connect GitHub → select the repo
- [ ] Branch: main | Build command: blank | Publish directory: blank
- [ ] Click Deploy site
- [ ] Rename site: Site configuration → General → Change site name → [businessname]
- [ ] Confirm site loads at [businessname].netlify.app

---

## Connect Custom Domain

- [ ] In Netlify: Domain management → Add a domain → enter domain → Verify
- [ ] Wait for SSL certificate (green padlock) — up to 10 minutes

---

## Update DNS at Registrar (Porkbun/GoDaddy/etc.)

- [ ] Delete old A records and CNAME records for @ and www
- [ ] Add A record: @ → 75.2.60.5
- [ ] Add CNAME record: www → [businessname].netlify.app
- [ ] Save — wait up to 2 hours for DNS to update
- [ ] Test: visit www.[domain].com in browser

---

## Google Search Console

- [ ] Go to search.google.com/search-console
- [ ] Add property → URL prefix → https://www.[domain].com
- [ ] Copy HTML verification meta tag
- [ ] Ask Claude to add it to index.html and push to GitHub
- [ ] Click Verify in Search Console
- [ ] Go to Sitemaps → type sitemap.xml → Submit

---

## Final Checks

- [ ] Open site on your phone — does it look good?
- [ ] Tap the phone number — does it call?
- [ ] Tap the address — does it open Google Maps?
- [ ] Check all social media links open correctly
- [ ] Run site through PageSpeed Insights (pagespeed.web.dev) — aim for 90+ mobile score
- [ ] Confirm GA4 is tracking (check Real-time in Google Analytics)

---

## Done! Tell Claude to push any final fixes if needed.
