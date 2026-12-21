# HEIC to JPG / PNG Converter

English | [简体中文](README.zh-CN.md)

A browser-only image format converter. Drop in HEIC photos from an iPhone, or any PNG / JPG / WebP / AVIF / GIF, pick a target format and download. Your files never leave your device — no uploads, no queues, no sign-up.

[Open the app](https://heic.dalewang1995.workers.dev/)

![Image Converter screenshot](docs/screenshot-en.png)

## Features

- HEIC / HEIF, PNG, JPG, WebP, AVIF, GIF, and BMP input, up to 64MP per image
- HEIC decoding runs locally with a WebAssembly decoder (~700 KB, loaded on first use) and Canvas; images never leave the device
- Batch conversion runs through a local queue that respects device memory, with single-file download or one-click ZIP download
- Output files carry no EXIF, so location data is stripped too
- Chinese / English UI switch; first visit follows the browser language
- No server, no database — close the tab and nothing is left behind

## Repository contents

This repository mirrors the built static site as deployed. There is no build step here: `index.html` loads the hashed CSS / JS files under `assets/`, and the HEIC decoder chunk is fetched on demand when the first HEIC file is converted.

```text
.
├── index.html
├── favicon.svg
├── assets/
│   ├── index-DtsBs515.js           # App bundle
│   ├── react-Br0ptrPz.js           # React bundle
│   ├── rolldown-runtime-4tVxZq34.js
│   ├── style-Dv1QfNO_.css
│   └── heic-decoder-DW_0uCfD.js    # Lazy-loaded HEIC decoder (WebAssembly)
├── docs/
│   ├── screenshot-en.png
│   └── screenshot-zh.png
├── .assetsignore
├── wrangler.toml                   # Cloudflare Worker static-assets config
├── README.md
└── README.zh-CN.md
```

## Run locally

Serve the repository root with any static file server:

```bash
npx serve .
```

Opening `index.html` straight from `file://` will not work because the app uses ES modules and fetches assets.

## Deploy

The site is plain static files. To deploy to Cloudflare Workers static assets:

```bash
npx wrangler deploy
```

`wrangler.toml` sets the asset directory to the repository root; `.assetsignore` keeps README files, screenshots, and config out of the uploaded site.

## Tech

Static HTML / CSS / JS built with React and Vite (Rolldown), a WebAssembly HEIC decoder, and Canvas re-encoding, hosted on Cloudflare. No backend.
