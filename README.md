# DeployWise — Static HTML Template

A minimal static HTML, CSS, and JavaScript starter, pre-configured for one-click deployment to your VPS with [DeployWise](https://deploywise.dev).

## What's Included

- Clean HTML5 boilerplate
- CSS with modern styling
- No build step required
- Optimized for Nginx static hosting

## Quick Start

Open `index.html` in your browser, or use a local server:

```bash
npx serve .
```

## Deploy with DeployWise

1. Push this repo to GitHub
2. Open [deploywise.dev/dashboard](https://deploywise.dev/dashboard)
3. Add your VPS → Create a project → Select this repo
4. Click **Deploy**

DeployWise serves the files directly via Nginx with gzip compression, cache headers, and a free SSL certificate. No build step needed.

## Project Structure

```
├── index.html    # Main page
├── style.css     # Styles
└── README.md
```

## Learn More

- [DeployWise Docs](https://deploywise.dev/docs)

---

Deployed with [DeployWise](https://deploywise.dev) — free, open source.
