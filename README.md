<p align="center">
  <a href="https://mixy.ca">
    <img src="https://mixy.ca/og-image.jpg" alt="Mixy.ca — One Playlist. Press Play. Free Music." width="720" />
  </a>
</p>

<h1 align="center">Mixy</h1>

<p align="center">
  <strong>One Playlist. Press Play. Free Music.</strong>
</p>

<p align="center">
  Non-stop music from one curated SoundCloud playlist.<br />
  Easy back, play, and next — on any device. 100% free forever.
</p>

<p align="center">
  <a href="https://mixy.ca"><img src="https://img.shields.io/badge/Live-mixy.ca-3dbeb0?style=for-the-badge" alt="Live site" /></a>
  <a href="https://mixy.ca/privacy"><img src="https://img.shields.io/badge/Privacy-Policy-0c0f14?style=for-the-badge" alt="Privacy" /></a>
  <a href="https://buymeacoffee.com/denislopdev"><img src="https://img.shields.io/badge/Support-Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge" alt="Buy Me a Coffee" /></a>
</p>

<p align="center">
  <a href="https://mixy.ca"><strong>→ Open Mixy</strong></a>
</p>

---

## What is Mixy?

**Mixy** is a minimal online music player. No accounts. No clutter. Open the site, press play, listen.

Default station: **Deep House — DJ Denis Lop** on [SoundCloud](https://soundcloud.com/djdenislop/sets/deep-house-dj-denis-lop).

> Mixy does **not** host audio files. Playback uses the official SoundCloud Widget. Mixy is not an official SoundCloud product.

---

## Features

### Search — Playlist

Tap the **Mixy** title (search) → **Playlist**. Type at least 2 characters, hit Search, and tap a result. That SoundCloud playlist loads in the player right away. Recent playlist/track searches are remembered in your browser only.

### Search — Track

Same search panel → **Track**. Find individual SoundCloud tracks (full tracks, not short previews). Tap a result to play it in Mixy.

### Top-50

Same search panel → **Top-50**. A curated list of featured playlists loads immediately — no SoundCloud search required. Filter by name or artist, tap a row, and it plays.

**Want your playlist in Top-50?** Contact the project author ([Denis Lop](https://buymeacoffee.com/denislopdev)) with your SoundCloud playlist link. Featured spots are curated by hand.

---

## How to use the player

| Control | What it does |
|--------|----------------|
| **Play / Pause** | Start or pause the current track |
| **Previous / Next** | Jump to the previous or next track in the playlist |
| **Progress bar** | Seek within the current track (click or keyboard arrows when focused) |
| **Mixy** (title) | Opens search — **Playlist**, **Track**, or **Top-50** |
| Status line | Shows *Loading*, *Ready*, *Playing*, *Paused*, or *Error* |

### If something goes wrong

- **Playlist unavailable** — use **Try again**, or **Open on SoundCloud** to listen on SoundCloud directly.
- Playlist / Track search needs at least **2 characters**. Recent searches are remembered in your browser only.

### Tips

- Browsers block autoplay with sound — you start playback with **Play**.
- Works on phone and desktop; no app install required.

---

## How it works

```text
┌─────────────────────────────────────┐
│  mixy.ca — your custom player UI    │
│  (cover, title, controls, search)   │
└───────────────┬─────────────────────┘
                │
                ▼
┌─────────────────────────────────────┐
│  SoundCloud Widget (hidden iframe)  │
│  Official play / pause / seek API   │
└───────────────┬─────────────────────┘
                │
                ▼
┌─────────────────────────────────────┐
│  SoundCloud CDN — actual audio      │
└─────────────────────────────────────┘

Search paths:
  Playlist / Track → mixy.ca/api/search → SoundCloud API → results
  Top-50           → mixy.ca/api/djs    → curated list (editor-managed)
```

1. The page shows a custom UI (brand, artwork, transport controls).
2. A SoundCloud Widget iframe loads the playlist (or track) and streams audio.
3. The UI talks to the Widget API (ready, play, pause, progress, next, prev).
4. Playlist and track search go through a small server API on the same domain so SoundCloud credentials stay on the server — never in the browser.
5. Top-50 is a curated catalog served by the same API; entries are added by the project author.

---

## Project structure (overview)

This GitHub repo is a **public showcase** (docs only). The live product is at [mixy.ca](https://mixy.ca).

| Piece | Role |
|-------|------|
| **Static frontend** | Next.js app exported to static files (`out/`), hosted on the web root |
| **Player UI** | Custom React interface over the SoundCloud Widget |
| **Default playlist** | Configured SoundCloud set URL (Deep House — DJ Denis Lop) |
| **Search API** | Node.js app on the host (`/api/search`, `/api/djs`, `/api/track-access`) |
| **Top-50 catalog** | Curated playlist list (editor-managed), shown in the Top-50 tab |
| **SEO** | Open Graph, sitemap, robots, JSON-LD |
| **Legal** | [Privacy](https://mixy.ca/privacy) · [Terms](https://mixy.ca/terms) |

---

## Stack

- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS  
- **Playback:** SoundCloud Widget JavaScript API  
- **Search:** SoundCloud API via secure server-side client credentials  
- **Top-50:** Curated playlist catalog via the Mixy API  
- **Hosting:** Static site + cPanel Node.js API  
- **Analytics:** Google Analytics 4  

---

## Links

- **Live:** [https://mixy.ca](https://mixy.ca)
- **Creator / contact:** [Denis Lop](https://buymeacoffee.com/denislopdev) — reach out to request a Top-50 listing
- **Default playlist:** [Deep House — DJ Denis Lop](https://soundcloud.com/djdenislop/sets/deep-house-dj-denis-lop)

---

<p align="center">
  Built and managed by <a href="https://buymeacoffee.com/denislopdev">Denis Lop</a><br />
  <sub>Music powered by SoundCloud</sub>
</p>
