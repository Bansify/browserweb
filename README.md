# browserweb

The official website for **Bansify Browser** — live at **https://browser.bansify.com**.

React + Vite single-page site. It reads the newest published release of
[`Bansify/browser`](https://github.com/Bansify/browser) from the GitHub API at load time, so
every download button always points at the latest signed APK, `.deb`, `.tar.gz`, Windows
`.zip` and macOS `.zip` without anyone editing the site.

## What is here

- **Hero** with the browser icon, live version badge and a platform-aware primary download.
- **Features** — remote-first navigation, Chromium WebView engine, ad blocker, file manager,
  notepad and clipboard.
- **Platforms** — Android TV/phone/tablet, Linux, Windows, macOS, each with its real file size.
- **Downloads** — every asset of the latest release with size and download count.
- **FAQ** — also emitted as `FAQPage` structured data.
- **SEO** — canonical URL, Open Graph and Twitter cards, `SoftwareApplication`, `Organization`
  and `WebSite` JSON-LD, `sitemap.xml`, `robots.txt`, PWA manifest and `_headers`.

If the GitHub API is rate-limited or unreachable, the page falls back to
`https://github.com/Bansify/browser/releases/latest` and says so instead of showing dead links.

## Local development

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
npm run preview  # serve the built site
```

## Deploy

Hosted on Cloudflare Pages as the project `browserweb` (production branch `main`,
`browserweb.pages.dev`), with the custom domain `browser.bansify.com` and a proxied CNAME
record in the `bansify.com` zone.

Deploy the current build:

```bash
npm run build
npx wrangler pages deploy dist --project-name=browserweb
```

Or connect the Pages project to this repository in the Cloudflare dashboard so every push to
`main` deploys automatically (build command `npm run build`, output directory `dist`).

## Assets

Icons, the web manifest and the social image come from the Bansify Browser icon kit
(`favicon.ico`, `icon-192.png`, `icon-512.png`, maskable variants, `apple-touch-icon.png`,
`og-image.png`). Keep them in `public/` so the site and the app always show the same mark.
