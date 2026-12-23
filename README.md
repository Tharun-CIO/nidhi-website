# Nidhi website

The website of Nidhi, a GST billing app for Mac and Windows. It shows what the app does, lets visitors try a bill, plays a two-minute tour and gives the downloads.

![A frame from the Nidhi tour video: making an invoice](public/tour.jpg)

## What is on it

- **Home:** a bill you can edit, the tour video in eight parts, app screens, a drag and drop bill design, GST dates and an HSN code search.
- **Download:** installers for Mac and Windows, their size and SHA-256 code, and install steps.
- **Help and Privacy:** short answers, and what the app and website keep.
- **Thozhil:** a tour of the factory app from the same platform.

The site follows light and dark mode, works on phones, respects reduced motion, and has no cookies or tracking.

## Run it

You need Node.js 22 or newer.

```bash
npm install
npm run dev
```

Open `http://localhost:5192`.

## Put it online

1. Put the installers in a folder named `installers/`. Git ignores this folder because the files are over 100 MB each. The build reads their size and SHA-256 code for the download page.
2. Build with your address:

   ```bash
   SITE_URL=https://your-domain npm run build
   ```

3. Upload `dist/`, and place the installers in `downloads/` beside it. Use HTTPS, and show `404.html` for missing pages.

Without the installers the site still builds, but the download buttons have no file to give.

The installers are not signed yet. When they are, remove the warning part from `download.html`.

## Check it

Needs Google Chrome.

```bash
npm run build
npm run preview
```

In a second terminal:

```bash
npm run check
```

It uses every page on several screen sizes, tests every link and both videos, and saves pictures in `check/`. It reports the installers as missing if `installers/` is empty.

## Folders

| Path | What it is |
|---|---|
| `*.html`, `partials/` | The pages and their shared header and footer |
| `src/` | Styles and scripts |
| `public/` | App pictures and videos, shown with sample data |
| `brand/` | The Nidhi logo and one picture |
| `vendor/nidhi-core.js` | The part of the app that draws bills and counts GST, already built. The app's source code is private |
| `vite.config.ts` | Build settings, search tags and sitemap |

Built with plain HTML, CSS, TypeScript and Vite.

## Credits

Illustrations by Katerina Limpitsouni, [unDraw](https://undraw.co/license). Font: Anek Latin, SIL Open Font Licence.

The code has no open-source licence yet, so please ask before you reuse it.
