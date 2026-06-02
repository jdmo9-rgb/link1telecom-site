# Link 1 Telecom — Website

**Live site:** https://link1telecom.com  
**Hosting:** Cloudflare Pages  
**Repo:** github.com/[your-username]/link1telecom-site

## Structure

```
link1telecom/
├── index.html          # Homepage
├── services.html       # Services page
├── about.html          # About page
├── contact.html        # Contact / quote request page
├── assets/
│   ├── style.css       # Main stylesheet (shared across all pages)
│   └── logo.jpeg       # L1T logo (upload from original site)
└── README.md
```

## Deployment (Cloudflare Pages)

1. Push changes to `main` branch on GitHub
2. Cloudflare Pages auto-deploys on every push (once connected)
3. Custom domain `link1telecom.com` already configured in Cloudflare DNS

## Connecting GitHub → Cloudflare Pages

1. Log in to Cloudflare Dashboard → Pages
2. Select the `link1telecom` Pages project
3. Go to Settings → Build & Deployments
4. Connect to GitHub repo
5. Build settings: **no build command**, output directory: `/` (root)
6. Save — future pushes to `main` will auto-deploy

## Contact Form

The contact form uses Formspree. To activate:
1. Create a free account at formspree.io
2. Create a new form → copy your form endpoint (looks like `https://formspree.io/f/xxxxxxxx`)
3. Replace `placeholder` in `contact.html` line with your actual form ID
4. Formspree sends submissions to info@link1telecom.com

## Changes Made (v2)

- Fixed NFPA reference: 1225 → **1221** (correct standard for ERRCS)
- Added phone number **(925) 240-3054** to all pages (footer + contact page)
- Expanded certifications on About page: OSHA 10/30, RF Awareness, CPR, Aerial Work Platform, Climbing & Rescue, Rigging
- Removed "owner" language per company preference
- Refreshed design: new typography (Barlow Condensed + DM Sans), improved layout

## Contact

info@link1telecom.com | (925) 240-3054
