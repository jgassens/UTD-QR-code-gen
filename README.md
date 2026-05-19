# UTD QR Code Generator

A small static web app for generating UT Dallas themed QR codes as high-resolution PNG files.

The app runs entirely in the browser. The URL you enter is encoded locally into a canvas; it is not sent to a server or third-party QR API.

## Features

- Accepts any `http` or `https` URL.
- Adds `https://` automatically when a scheme is omitted.
- Uses UT Dallas orange for the QR finder blocks and UT Dallas green for the data modules.
- Lets users choose either the UT Dallas emblem or Temoc as the center image.
- Keeps the emblem's round white backing and draws Temoc as artwork only, with no square badge.
- Exports PNG files at 1024, 2048, 3072, or 4096 px.
- Uses high QR error correction to improve scan tolerance with the center mark.

## Files

- `index.html` - the single-page app.
- `style.css` - standalone page styling.
- `assets/utd-qr-generator.js` - QR rendering and PNG download logic.
- `assets/qrcodegen-v1.8.0-es6.js` - vendored QR encoder from Project Nayuki.
- `assets/utd-emblem.svg` - UT Dallas emblem used as one center image.
- `assets/temoc-secondary-2.svg` - Temoc artwork used as one center image.

## Local Use

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit:

```text
http://localhost:8000/
```

## Deployment

This is a plain static site. It can be published with GitHub Pages, Cloudflare Pages, Netlify, or any static file host. No build step is required.

## Attribution

UT Dallas colors are from the official UT Dallas brand palette:

https://brand.utdallas.edu/graphics-visual-identity/color-palette/

The included UT Dallas emblem SVG is from Wikimedia Commons:

https://commons.wikimedia.org/wiki/File:UT_Dallas_2_Color_Emblem_-_SVG_Brand_Identity_File.svg

QR code generation uses Project Nayuki's QR Code generator library, which is included with its MIT license header:

https://www.nayuki.io/page/qr-code-generator-library

This is an unofficial utility and is not an official UT Dallas project.
