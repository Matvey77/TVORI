<div align="center">

<p>
  <a href="./README.md">🇷🇺 Русский</a> &nbsp;·&nbsp; <strong>🇬🇧 English</strong>
</p>

<img src="./assets/media/favicon.svg" alt="TVORI" width="76" height="76" />

# TVORI

**A browser-based AI media studio with ready-to-use workflows for photo, video, and audio — no prompt engineering, no installs.**

<p>
  <a href="https://matvey77.github.io/TVORI/?lang=en"><img src="https://img.shields.io/badge/Live_Showcase-Open_Interactive_Demo-c2410c?style=for-the-badge" alt="Open Interactive Showcase" /></a>
  <a href="./VERIFICATION.md"><img src="https://img.shields.io/badge/Authorship-SHA--256_Verified-2a173b?style=for-the-badge" alt="SHA-256 Verified Authorship" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Node.js-LTS-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Fastify-Web_API-000000?style=flat-square&logo=fastify&logoColor=white" alt="Fastify" />
  <img src="https://img.shields.io/badge/SQLite-WAL-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite WAL" />
  <img src="https://img.shields.io/badge/Tests-617_passing_(45_suites)-065f46?style=flat-square" alt="617 passing tests" />
  <img src="https://img.shields.io/badge/License-All_Rights_Reserved-4b4459?style=flat-square" alt="All Rights Reserved" />
</p>

<br />

<a href="https://matvey77.github.io/TVORI/?lang=en#promo" title="Watch the Full HD promo video with sound">
  <img src="./assets/video/tvori-preview.webp" alt="TVORI web service promo preview — click to watch with audio" width="900" />
</a>

<p>
  <strong><a href="https://matvey77.github.io/TVORI/?lang=en">▶ Open Interactive Showcase (Full HD video with audio + live Before / After sliders)</a></strong><br />
  <sub>
    Promo videos:
    <a href="https://matvey77.github.io/TVORI/assets/video/tvori-promo-1920x1080.mp4">Landscape 16:9 (1920×1080)</a> ·
    <a href="https://matvey77.github.io/TVORI/assets/video/tvori-promo-1080x1920.mp4">Vertical 9:16 (1080×1920)</a>
  </sub>
</p>

</div>

---

## Product Overview

Most generative AI tools expect end users to choose models, write technical prompts, tune resolution limits, and transcode files manually. **TVORI** abstracts the entire pipeline behind a calm, consumer-friendly web interface.

Users open a browser page, pick a concrete task, drop a file, see clear constraints before running anything, and download the finished asset — on desktop or mobile, with zero software installation.

---

## 5 Active AI Workflows

| Workflow | Purpose | Input → Output |
|---|---|---|
| **🎬 Animate Photo** | Gentle natural blinking, breathing, and facial motion for portraits | JPEG / PNG → MP4 (H.264, 5–15 s, 768p) |
| **✨ Photo Restoration** | Removes creases, cracks, and dust from vintage photos with face recovery & optional colorization; single or batch queue | JPEG / PNG → PNG |
| **🔍 Upscale & Enhance** | Crisp texture & detail enhancement; up to 2×/4× (4096 px cap) or automatic *quality-only* mode for large `≥ 4096 px` originals | JPEG / PNG → PNG |
| **🎨 Edit Photo by Text** | Change background, outfit, or remove unwanted objects using plain natural language | JPEG / PNG + prompt → PNG |
| **💬 Auto Subtitles** | Speech transcription, accurate timestamps, translation, speaker options, and burned-in karaoke captions for Reels / Shorts | MP4 / MOV / WebM / MP3 / WAV → SRT / VTT / MP4 |

---

## Live Web Interface Screenshots

> Captured directly from the running local TVORI web application. Explore interactive Before / After sliders and live video playback on the **[Interactive Showcase](https://matvey77.github.io/TVORI/?lang=en)**.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/screenshots/catalog-desktop.png" alt="TVORI landing page and workflow catalog" />
      <p align="center"><sub><strong>Home & Catalog</strong> — warm sunset-cloud visual system, sticky workflow ladder, and live cards</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/screenshots/animate-photo-desktop.png" alt="Animate Photo dedicated scenario workspace" />
      <p align="center"><sub><strong>Animate Photo Page</strong> — file upload, 5–15s duration selector, and live preview</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/screenshots/restoration-desktop.png" alt="Photo Restoration page with Before/After comparison slider" />
      <p align="center"><sub><strong>Photo Restoration Page</strong> — interactive Before / After comparison and multi-file queue</sub></p>
    </td>
    <td width="50%" valign="top" align="center">
      <img src="./assets/screenshots/catalog-mobile.png" alt="Responsive mobile web UI of TVORI" width="230" />
      <p align="center"><sub><strong>Mobile Browser (390 px)</strong> — full responsive layout with zero horizontal overflow</sub></p>
    </td>
  </tr>
</table>

---

## Architecture & Engineering Depth

TVORI is engineered as a **modular monolith** with two decoupled processes (`Web/API` + `Worker`) sharing **SQLite in WAL mode** — keeping operations lean while enforcing strict financial, media, and security invariants.

```mermaid
flowchart LR
    B["Browser (Desktop / Mobile)<br/>Nunjucks · TypeScript · esbuild"] --> W["Web / API (Fastify)<br/>OAuth · CSRF · Origin · Range Media"]
    W --> DB[("SQLite WAL<br/>24 Migrations · Immutable Ledger")]
    DB --> WK["Background Worker<br/>Lease · Heartbeat · Crash Recovery"]
    WK --> AI["External AI Models<br/>Video · Image · Speech-to-Text"]
    WK --> MP["Local Media Engine<br/>FFmpeg · FFprobe · Sharp"]
    W <--> PAY["Payment Flow (YooKassa)<br/>Idempotency · Webhook Recheck"]
    W <--> BOT["Support Bots<br/>Telegram · MAX · Quality Review"]
```

### Production-Grade Engineering Highlights

- **Immutable Financial Ledger & FIFO Accounting** — append-only ledger enforced at the database level, atomic balance reservation on job creation, automatic hold release on model failure, and deterministic FIFO balance consumption.
- **Idempotent Billing & Refund Reconciliation** — YooKassa payment and refund flows protected by persistent idempotency keys, versioned terms acceptance, server-side webhook re-verification against the gateway API, and exact integer accounting.
- **Crash-Safe Background Worker** — long-running AI & FFmpeg jobs execute outside HTTP using job leases, heartbeats, and pre-dispatch attempt logging to prevent duplicate charges on crashes or timeouts.
- **Media Validation & Resolution Budgeting** — server-side file signature validation, `FFprobe` stream checks, model-aware resolution scaling, automatic *quality-only* preservation for large originals, and lossless PNG outputs.
- **Security Hardening** — Yandex ID & VK ID OAuth, `HttpOnly / SameSite=Lax` sessions, strict `Origin`, CSRF, and TLS checks, isolated admin permissions, query sanitization in analytics, and automated expiration of temporary user media.
- **Omnichannel Support Bots (Telegram + MAX)** — one-time order binding codes from the user cabinet, protection against duplicate compensations, and owner review controls.

### Verified Private Codebase Scale

| Metric | Value |
|---|---|
| Automated Test Suite | **617 tests across 45 suites** (`Vitest`, isolated local harness) |
| TypeScript / MJS Modules | **173** files (`strict` + `tsc --noEmit` + `Prettier`) |
| Templates & Styles | **38** Nunjucks templates · **31** modular CSS stylesheets |
| Database Schema | **24** sequential SQLite migrations |
| Development History | **163** commits in the private repository |

---

## Authorship Verification & Contact

This repository is a **public portfolio showcase** for a proprietary commercial product; full source code, AI prompts, and private configurations live in the author's private repository.

- **Cryptographic Proof of Authorship:** [VERIFICATION.md](./VERIFICATION.md) and [proof/build-manifest.json](./proof/build-manifest.json) publish SHA fingerprints of the private repository's `HEAD` commit, Git tree, and tracked source structure. During a live technical interview or NDA review, the author can verify bit-for-bit hash equality and run the live app & 617-test suite in seconds.
- **Contact:** Reach out via GitHub **[@Matvey77](https://github.com/Matvey77)** (or open an Issue in this repository to request a live walkthrough or private code review).

---

<sub>
  <strong>Transparency Note:</strong> TVORI is currently a completed local prototype preparing for production server deployment and live payments. Showcase portraits, video clips, and before/after examples are prototype demonstration assets. <a href="./LICENSE">All Rights Reserved</a>.
</sub>
