# C-Suite Partners - csuitep.com

The single-page website for C-Suite Partners, the fractional executive practice of Diana Shapiro.

## File structure

```
csuite-partners-site/
├── index.html                # The single-page site
├── styles.css                # All styling
├── vercel.json               # Vercel configuration (clean URLs, headers, caching)
├── robots.txt                # SEO crawler config
├── sitemap.xml               # SEO sitemap
├── README.md                 # This file
└── assets/
    ├── unicorn.png           # Hero image (Shutterstock licensed - must be added before deploy)
    ├── favicon.svg           # Browser tab icon
    └── wordmark.svg          # Brand wordmark for downloads or alternate use
```

## ⚠️ One thing you must do before deploying

The site references `/assets/unicorn.png` for the hero image. This file is not included in the package - you need to add it yourself.

1. Take your licensed Shutterstock unicorn image
2. Rename it to exactly `unicorn.png`
3. Place it in the `assets/` folder
4. Optimal dimensions: roughly 1000×1000px (square crop). The CSS will fit it.

If you skip this step, the hero section will show a broken image placeholder.

## Deploying to Vercel

### Option 1: Drag and drop (easiest, no command line)

1. Sign up for a free Vercel account at https://vercel.com if you don't have one
2. Go to your Vercel dashboard
3. Click "Add New..." → "Project"
4. Choose "Browse" and select the entire `csuite-partners-site` folder
5. Click "Deploy"
6. Vercel will give you a temporary URL like `csuite-partners-site-abc123.vercel.app`
7. Test the site at that URL
8. To use your custom domain `csuitep.com`, go to Project Settings → Domains and add it. Vercel will give you DNS records to point at Vercel

### Option 2: GitHub + Vercel (recommended for ongoing edits)

1. Create a new GitHub repository (private or public)
2. Push these files to it
3. In Vercel, click "Add New..." → "Project"
4. Connect the GitHub repo
5. Click "Deploy"
6. Every time you push changes to GitHub, Vercel will redeploy automatically

### Option 3: Vercel CLI (for command-line users)

```bash
# Install the Vercel CLI once
npm install -g vercel

# In the csuite-partners-site folder
cd csuite-partners-site
vercel

# Follow the prompts. To deploy to production:
vercel --prod
```

## Pointing csuitep.com at the new Vercel site

Since you already own csuitep.com (currently pointing at Gamma), you'll need to update the DNS:

1. In Vercel: Project Settings → Domains → add `csuitep.com` and `www.csuitep.com`
2. Vercel will show you DNS records to add
3. Log into your domain registrar (where you bought csuitep.com)
4. Update the DNS records as Vercel instructs (usually an A record and a CNAME)
5. DNS propagation takes 10 minutes to 24 hours
6. Once propagated, csuitep.com loads the Vercel site, not Gamma

⚠️ Before pointing the domain at Vercel, test the temporary Vercel URL thoroughly. Once you switch DNS, the Gamma site becomes unreachable through csuitep.com (Gamma's hosted version on a `.gamma.app` URL will still work).

## Editing content later

Edit `index.html` and `styles.css` directly. No build step required.

- All content (text, links) is in `index.html`
- All styling is in `styles.css`
- The CSS variables at the top of `styles.css` control the color palette and fonts

If you change anything, push to GitHub (Option 2) or re-deploy (Options 1 or 3).

## Customization quick reference

Common edits:

### Change colors
At the top of `styles.css`:
```css
:root {
  --spa-blue: #7FB3C1;        /* Primary brand color */
  --spa-blue-dark: #5A9BAD;   /* Hover state */
  --ink: #0E1419;             /* Body text */
  --paper: #FAF8F4;           /* Page background */
}
```

### Add a portfolio company
Find the `<div class="portfolio">` section in `index.html` and copy one of the existing `<article class="portfolio-item">` blocks. Update the company name, link, title, and description.

### Update bio
The "About" and "Before USF" sections are at the top of `<main>` in `index.html`. Just edit the paragraph text directly.

### Change the favicon
Replace `assets/favicon.svg` with your own. Keep the same filename.

## Tech notes

- **No build process** - pure HTML/CSS deployed as static files
- **No JavaScript** - fully functional without JS (good for SEO, fast loads, no JS frameworks to maintain)
- **No external dependencies** - uses system fonts only, no Google Fonts request
- **Fully responsive** - tested across mobile, tablet, desktop
- **Accessible** - semantic HTML, proper ARIA labels, focus states, reduced-motion support, print stylesheet
- **SEO optimized** - semantic structure, meta tags, Open Graph, Twitter card, sitemap, robots.txt
- **Fast** - single CSS file, no JS, properly cached static assets

## License

Content © 2026 Diana Shapiro / C-Suite Partners. All rights reserved.

The Shutterstock unicorn hero image is licensed separately from Shutterstock. Maintain that license for any use.
