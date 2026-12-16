<h1 align="center">🧰 DevToolbox</h1>

<p align="center"><strong>A fast, offline-first developer toolbox that runs entirely in your browser.</strong></p>
<p align="center">No sign-up. No build step. Tool inputs are processed locally in your browser.</p>

<p align="center">
  <a href="https://karthik1210100.github.io/dev-toolbox/"><img src="https://img.shields.io/badge/Live%20Demo-4f46e5?style=for-the-badge&logo=github&logoColor=white" alt="Live demo" /></a>
  <img src="https://img.shields.io/badge/dependencies-0-22c55e?style=for-the-badge" alt="Zero dependencies" />
  <img src="https://img.shields.io/badge/PWA-offline%20ready-6366f1?style=for-the-badge" alt="PWA" />
</p>

<p align="center">
  <a href="https://karthik1210100.github.io/dev-toolbox/"><img src="./devtoolbox-demo.gif" alt="DevToolbox demo — formatting JSON, decoding a JWT, checking colour contrast, the ⌘K command palette, and switching themes" width="840" /></a>
</p>

---

## Why DevToolbox?

The browser does the work using native APIs including `crypto.subtle`, `TextEncoder` and `URL`. You can inspect the JavaScript directly, install the app as a PWA or serve the same static files on localhost.

## ✨ Features

| Tool | What it does |
|---|---|
| **JSON Formatter** | Pretty-print, validate and minify JSON with clear error messages |
| **JWT Decoder** | Inspect a token's header & claims (decode only — never sent anywhere) |
| **Base64** | UTF-8-safe encode / decode |
| **URL Encode** | Percent-encode & decode URL components |
| **JSON → TypeScript** | Generate `interface` definitions from any JSON sample |
| **Hash** | SHA-1 / 256 / 384 / 512 via the Web Crypto API |
| **UUID Generator** | Bulk v4 UUIDs |
| **Timestamp** | Convert Unix epoch ↔ human dates (ISO / UTC / local) |
| **Colour + Contrast** | HEX ↔ RGB ↔ HSL with live WCAG contrast grading |
| **Case Converter** | camelCase, snake_case, kebab-case, PascalCase & more |
| **Cron Explainer** | Translate a cron expression into plain English |
| **Lorem Ipsum** | Placeholder words, sentences or paragraphs |

Plus: **⌘K / Ctrl-K command palette**, light & dark themes, keyboard navigation, one-click copy, and a fully responsive layout.

## 🚀 Live demo

**https://karthik1210100.github.io/dev-toolbox/**

Open it once online and it keeps working offline — or install it from your browser's address bar.

## Check offline behavior

Use sample data for this check. The first visit downloads the app files. The tools should continue to process input without a connection once the service worker has cached those files.

1. Open the [live demo](https://karthik1210100.github.io/dev-toolbox/) online. Wait for it to load and reload once while online.
2. In Chrome DevTools, open **Network**, choose **Offline** in the throttling menu and reload the page. The tool list should still appear.
3. Run the checks below without spaces or a trailing newline. Switch back to **No throttling** when finished.

| Tool | Input | Expected result |
| --- | --- | --- |
| Base64 → Encode | `foobar` | `Zm9vYmFy` |
| Base64 → Decode | `Zm9vYmFy` | `foobar` |
| Hash → SHA-256 | `abc` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |

If the app fails to reload, reconnect and check **Application → Service Workers** for an active worker controlling the page. For local development, use `http://localhost:8080` as described below. Opening the HTML file directly skips the normal service worker setup.

## 🧱 Tech & design choices

- **Vanilla JavaScript (ES modules)** — zero runtime dependencies, so there's no supply-chain surface and nothing to audit but the code itself.
- **No build step** — the repo *is* the deployable. Static hosting (GitHub Pages) serves it directly.
- **Native browser APIs** — hashing uses `crypto.subtle`; nothing is polyfilled or bundled.
- **Offline-first** — a small service worker caches the app shell.
- **Accessible & themeable** — semantic markup, keyboard support, `prefers-color-scheme` aware.

```
dev-toolbox/
├── index.html      # app shell
├── styles.css      # theme tokens + layout
├── app.js          # UI, routing, command palette
├── tools.js        # pure, testable helper functions
├── sw.js           # offline service worker
└── manifest.webmanifest
```

## 🐳 Self-hosting

DevToolbox is just static files, so you can run a **private, self-hosted instance in seconds** — on your own machine or server, air-gapped, with zero external calls. Because every tool runs client-side, a self-hosted instance never phones home, which makes it ideal for teams that can't send tokens, JSON or secrets to a public site.

**From source with Docker Compose** (one command):

```bash
git clone https://github.com/karthik1210100/dev-toolbox.git
cd dev-toolbox
docker compose up -d          # → http://localhost:8080
```

**Prebuilt image from the GitHub Container Registry** (no clone, no build):

```bash
docker run -p 8080:80 ghcr.io/karthik1210100/dev-toolbox   # → http://localhost:8080
```

A fresh image is published to GHCR on every change by the [Publish Docker image](.github/workflows/docker.yml) workflow.

**No Docker?** Any static server works:

```bash
python3 -m http.server 8080   # → http://localhost:8080
```

## 🤝 Contributing

Each tool is a small object in `app.js` with a `render()` method, backed by a pure function in `tools.js`. Adding a tool is a few lines in each file — PRs welcome.

## 📄 License

[MIT](./LICENSE) © Karthikeyan Subramanian

---

<div align="center">

Built by [Karthikeyan Subramanian](https://github.com/karthik1210100) &middot; [LinkedIn](https://www.linkedin.com/in/karthik-webdev/) &middot; [Portfolio](https://karthik1210100.github.io/portfolio_2026/)

**Open to full-stack / web developer roles** &middot; Rails · React · TypeScript

</div>
