# Compassionate Hearts Home Healthcare — Landing Page

A single-page marketing site for **Compassionate Hearts Home Healthcare**, built as a
design example. Founded by Latrice Newson.

## About

Hand-built, dependency-free landing page: one `index.html` with inline CSS and a small
amount of vanilla JavaScript. No build step, no framework.

Highlights:
- Burgundy / blush / gold brand palette with glassmorphism accents
- Responsive layout with a mobile hamburger menu
- Scroll-reveal animations (IntersectionObserver)
- Sections: hero, trust strip, about, services, why-us, founder, gallery, testimonials, contact

## Structure

```
index.html      # the entire page (markup + styles + script)
assets/         # photography and the logo mark
```

## Run locally

Any static file server works, for example:

```bash
npx serve .
```

Then open the printed `localhost` URL.

## Deploy

Static site — deploys to Cloudflare Pages (or any static host) as-is.

```bash
wrangler pages deploy .
```
