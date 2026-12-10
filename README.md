# Portfolio — Production Build

The compiled, deploy-ready build of Sulthanul Arief's 3D developer portfolio (React, Vite, Three.js), kept as a static bundle for hosting.

## Overview

This repository contains only the `dist/` output of the portfolio site, not its source code. It is a static bundle that any static host or CDN can serve as is. The site presents an interactive 3D hero, experience timeline, tech stack, project showcase, testimonials, a blog section and a contact form.

The build is configured for **https://arief.info** (canonical, Open Graph and sitemap URLs in `dist/index.html`, `dist/sitemap.xml` and `dist/robots.txt`).

## What the build includes

- **3D scenes** — Three.js canvases (desktop computer model, rotating planet and star field) rendered with React Three Fiber
- **Sections** — Hero, About, Experience, Tech, Works (projects), Feedbacks, Blog and Contact, lazy-loaded as separate chunks
- **Blog** — blog list and blog detail pages with comments and a newsletter sign-up, loaded from a separate blog API
- **Contact form** — sent through EmailJS from the browser
- **SEO** — meta description and keywords, Open Graph and Twitter cards, JSON-LD structured data, `sitemap.xml` and `robots.txt`
- **Loading UX** — loading screen, spinner and card shimmer placeholders

## Tech stack (as compiled into the bundle)

| Area | Technology |
| --- | --- |
| UI | React, Tailwind CSS |
| Build | Vite |
| 3D | Three.js, React Three Fiber |
| Animation | Framer Motion |
| Routing | React Router |
| Email | EmailJS |

## Structure

```
dist/
  index.html          entry page with SEO meta tags and structured data
  assets/             hashed JS chunks, CSS, images and icons
  desktop_pc/         glTF desktop computer model (CC BY 4.0)
  planet/             glTF planet model (CC BY 4.0)
  sitemap.xml         sitemap for arief.info
  robots.txt          crawler rules
  favicon.png
```

## Running locally

No install or build step is needed. Serve the `dist/` folder with any static server, for example:

```bash
git clone https://github.com/sulthanularief148/portfolio-buildfile.git
cd portfolio-buildfile
npx serve dist
```

Open the address the server prints. Client-side routes such as `/blogs` need the host to fall back to `index.html` for unknown paths.

## Deployment

Upload the contents of `dist/` to any static host (for example Netlify, Vercel, GitHub Pages, Cloudflare Pages or an S3 bucket behind a CDN) and enable single-page-app fallback to `index.html`.

## 3D model credits

- "Gaming Desktop PC" by Yolala1232 on Sketchfab, licensed under CC BY 4.0
- "Stylized planet" by cmzw on Sketchfab, licensed under CC BY 4.0

Full attribution is in `dist/desktop_pc/license.txt` and `dist/planet/license.txt`.

## Author

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
