# Led By Grace Landscaping & Lawn Care, LLC Website

Ready-to-use static website for Led By Grace Landscaping & Lawn Care, LLC.

## Files

- `index.html` - full landing page with local-business SEO markup
- `styles.css` - responsive styling
- `script.js` - mobile navigation and current year
- `assets/hero-landscape.png` - generated hero image
- `vercel.json` - Vercel static hosting settings

## Run Locally

Open `index.html` in a browser, or run a simple local server:

```bash
npx serve .
```

## Deploy To GitHub And Vercel

If GitHub CLI and Vercel CLI are installed and logged in:

```bash
git init
git add .
git commit -m "Create Led By Grace website"
gh repo create led-by-grace-website --public --source=. --remote=origin --push
vercel --prod
```

If Vercel asks for project settings, choose:

- Framework preset: Other
- Build command: leave blank
- Output directory: `.`

## Notes To Customize

- Replace the generated hero image with real job photos when available.
- The quote form opens a text message to the published business phone number.
- Add a real website domain in Vercel after deployment.
