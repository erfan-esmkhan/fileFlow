# FileFlow

**Small tools. Bigger flow.**

FileFlow is a browser-based toolkit for everyday file tasks. It brings practical PDF, image, text and developer utilities into one clean workspace — without accounts, paid APIs or unnecessary uploads.

![FileFlow](https://img.shields.io/badge/status-ready%20for%20local%20development-315c4d) ![React](https://img.shields.io/badge/React-18-20232a?logo=react) ![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript) ![License](https://img.shields.io/badge/license-MIT-green)

## Why FileFlow?

Small file operations often mean opening several websites, accepting upload prompts and navigating confusing interfaces. FileFlow collects common tasks in one place and processes supported files locally in the browser. The visual direction uses forest green, warm stone, terracotta and charcoal — intentionally avoiding the familiar purple AI-dashboard look.

## Features

### PDF
- **Merge PDF** — combine multiple PDF documents in the selected order.
- **Extract pages** — create a new PDF from selected page numbers.
- **Rotate PDF** — rotate every page by 90°, 180° or 270°.
- **Images to PDF** — create a PDF from PNG, JPEG and browser-decodable images.

### Images
- **Compress image** — reduce image size with browser-image-compression.
- **Convert image** — export as PNG, JPEG or WebP.
- **Resize image** — set exact output dimensions.

### Text and developer tools
- **Text cleaner** — normalize whitespace and inspect character, word and line counts.
- **Base64** — encode or decode UTF-8 text.
- **SHA-256** — calculate a digest for text or a selected file using Web Crypto.
- **QR Code** — generate a downloadable QR image.
- **File inspector** — inspect name, MIME type, size and last-modified date.

## Privacy

File processing is performed client-side. File contents are not sent to a FileFlow backend because this project does not include one. Browser capabilities and memory limits still apply; very large PDFs or images may fail on low-memory devices. Do not treat browser-only processing as a guarantee against extensions, malware or a compromised device.

## Tech stack

- React 18 + TypeScript
- Vite 6
- pdf-lib
- browser-image-compression
- qrcode
- lucide-react

## Getting started

Requirements: Node.js 18.18+ (Node.js 20 LTS recommended) and npm.

```bash
npm install --registry=https://registry.npmjs.org/
npm run dev
```

On Windows, you can alternatively double-click `install.bat` to install dependencies, then run `start.bat`.

Open the local URL printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

The production output is generated in `dist/`.

## Deploy to Vercel

1. Push this project to a GitHub repository.
2. Import the repository in Vercel.
3. Keep the framework preset as **Vite**.
4. Build command: `npm run build`.
5. Output directory: `dist`.

No environment variables are required.

## Current limitations

- PDF tools operate on PDF files; password-protected or malformed documents may not open.
- PDF extraction accepts one-based page numbers separated by commas. Repeated page numbers are allowed and preserve the requested order.
- Image-to-PDF supports PNG and JPEG directly; other browser-decodable image formats are rasterized through the browser canvas.
- Image resize uses exact dimensions and does not preserve aspect ratio automatically.
- Image compression currently targets a practical maximum output size and browser-supported formats; results vary by source image.
- The project intentionally does not advertise PDF-to-Word, OCR, or other conversions that need a dedicated conversion engine.
- Recent tools are kept in component state only and reset on page reload.

## Project structure

```text
FileFlow/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── src/
    ├── App.tsx
    ├── main.tsx
    └── style.css
```

## License

MIT — see [LICENSE](LICENSE).

---

If FileFlow saves you a little time, consider giving the repository a **GitHub Star**. It helps the project reach more developers.


## Troubleshooting installation

Use Node.js 20 LTS (or Node.js 18.18+) and npm 9 or newer. From the project root, run:

```bash
node --version
npm --version
npm install --registry=https://registry.npmjs.org/
```

If npm reports `ECONNRESET`, `ETIMEDOUT`, `EAI_AGAIN`, or a DNS/network error, the issue is connectivity to the npm registry rather than a package dependency conflict. Try another network or configure the proxy required by your network. Do not delete `package.json`.

If a previous install was interrupted, remove `node_modules` and `package-lock.json` (if present), then run the install command again.
# fileFlow
