# Backrooms — Mobile Companion & Video Pipeline for Stash

**Backrooms** is a fast, mobile-first companion web interface and media workflow hub for [Stash](https://github.com/stashapp/stash). Built specifically for phones and tablets over local Wi-Fi, Tailscale, or Cloudflare, it gives you a smooth streaming player, metadata/marker editor, and GPU-accelerated video ingest pipeline—all from one lightweight Windows app.

---

## Key Modules

1. **Hub** — Unified dashboard for launching Watch, Studio, themes, and host utilities.
2. **Watch** — Mobile-optimized media viewer with gesture controls (2× hold-to-speed, double-tap seek, pinch-to-zoom, swipe-back), library browse/search, and full-screen gallery viewer.
3. **Studio** — Touch-friendly metadata editor with Stash-Box scraping, frame-accurate scene marker creation, and gallery linking.
4. **Add Scenes** — Streamlined video ingest pipeline from phone upload (or remote download) straight into your Stash library. *(Present inside Studio)*

---

## Free vs. Pro

Backrooms is **free to use** with no time limits on core playback, tagging, and single-step importing. Upgrading to **Backrooms Pro** unlocks all power-user automation, customization, and batch tools with a **one-time 1-PC lifetime license**.

| Feature | Free | Pro |
| :--- | :---: | :---: |
| **Watch:** Mobile player, search, browse, galleries & ratings | ✅ | ✅ |
| **Studio:** Metadata editing, Stash-Box scraping & gallery linking | ✅ | ✅ |
| **Studio:** Scene marker creation | 10 saves / 24h | Unlimited |
| **Add Scenes:** 1-page direct upload → Stash folder + auto-scan | ✅ | ✅ |
| **Hub:** Custom Themes, Accent Colors & Liquid Glass UI | OLED Black | ✅ |
| **Hub:** Privacy Mode (Blur, Discreet Lock, Text Mask) | — | ✅ |
| **Hub:** Remote PC Shutdown & Cloudflare / Tailscale Switcher | — | ✅ |
| **Watch:** Scroll (Reels), O Stats Analytics & O-Cup Tracker | — | ✅ |
| **Watch:** Scene & Gallery ZIP Downloads + Gallery Background Music | — | ✅ |
| **Watch:** Card Appearance Customizer, Custom Lists & Tag Filters | — | ✅ |
| **Studio:** Per-Scene Media Generation, Tag Visibility & Gallery Downloader | — | ✅ |
| **Add Scenes:** Full 3-Step Pipeline & Trim / Middle-Cut Editor | — | ✅ |
| **Add Scenes:** Staged Batch Encoding (NVENC / QSV / AMF / CPU) | — | ✅ |
| **Add Scenes:** Lossless & Auto-Fit Video Merging + Batch Import | — | ✅ |
| **Add Scenes:** JDownloader 2 Remote Queue Integration | — | ✅ |

> **[Get Backrooms Pro →](https://checkout.dodopayments.com/buy/pdt_0Nv5M7qyAvlsJw2GKGAWL)** *(One-time purchase · 1-PC transferable license)*

---
## Detailed Features

### 1. Hub (Control Center)
- **Single Entry Point:** Access Watch and Studio from one clean mobile dashboard.
- **Themes & Liquid Glass (Pro):** Switch between Obsidian, OLED Black, Midnight, and custom accents—or enable translucent iOS Liquid Glass styling.
- **Privacy Mode (Pro):** One-tap media blur, discreet lock-screen metadata, and Lorem text masking for safe browsing or screenshots.
- **Host Controls (Pro):** Remotely shut down your host PC (with 15s cancel timer) or switch between **Cloudflare One** and **Tailscale** directly from your phone.

### 2. Watch (Mobile Streaming & Galleries)
- **Gesture-Driven Player:** Tap-hold anywhere for **2× speed**, double-tap left/right to seek ±10s, pinch-to-zoom, swipe-to-dismiss, and sprite scrub previews.
- **Library & Drill-Downs:** Browse scenes, performers, studios, tags, and galleries with custom sorting, live search, and instant preview clips on hover/swipe.
- **Scroll / Reels Feed (Pro):** Vertical full-screen swipe feed mixing scenes and images with pinch-zoom.
- **Gallery Viewer & Music (Pro):** Vertical continuous photo viewer with swipe/pinch lightbox, **ZIP downloads**, and shuffled background audio from your Music folder.
- **Card Customizer & Tag Filters (Pro):** Customize every badge/title/vignette corner on Video & Performer cards and pin favorite tag filter pills inside Performer/Studio pages.
- **O-Cup & O Stats Analytics (Pro):** Monthly & yearly tournament tracker plus detailed streaks, 12-month charts, and peak-time analytics.

### 3. Studio (Mobile Tagging & Scraping)
- **Scene Scraper & Editor:** Auto-match fingerprints or search **Stash Box**, compare cover previews, edit titles/dates/performers/studios/tags, and batch-edit multiple scenes.
- **Frame-Accurate Scene Markers:** Scrub with `.1s` / `1s` / `10s` step controls, mark start/end ranges, and save directly to Stash *(10 saves/24h on Free, unlimited on Pro)*.
- **Gallery Linker & Downloader (Pro):** Download galleries straight to your chosen Stash folder, auto-scan, and link scenes + metadata in one tap.

### 4. Add Scenes (Ingest & GPU Transcoding Pipeline)
- **Free 1-Page Direct Mode:** Upload from your phone straight into your Stash library folder with automatic Stash scan and customizable thumbnail/preview/sprite generation.
- **Full 3-Step Pipeline & Editor (Pro):** Trim intro/outro, cut out multiple middle sections cleanly, and pick per-clip Codec & CQ while editing.
- **Staged Batch Encoding & Video Merge (Pro):** Prep multiple videos with individual trims/cuts/CQs and encode sequentially via **NVENC / QuickSync / AMF / CPU**, or **Lossless / Auto-Fit Merge** multiple clips without exceeding combined original size.
- **Batch Import & JDownloader 2 (Pro):** Import multiple processed scenes in one single Stash scan + media generation pass, or send links straight to **JDownloader 2** on your PC.
## Quick Start (Windows)

### Requirements
- **Windows 10 / 11** PC running **Stash**
- **FFmpeg & FFprobe** in `PATH` *(required for encoding, trimming/cutting, and merging)*
- Phone/tablet on the **same Wi-Fi** (or connected via Tailscale / Cloudflare)

### Setup
1. Download the latest release from the **[Releases](https://github.com/<your-username>/backrooms/releases)** page and extract it to a folder.
2. Make sure **Stash** is running on your PC.
3. Run **`Backrooms.exe`** (or **`Start Backrooms.bat`**).
4. Open the displayed local URL (`http://<your-pc-ip>:8888`) on your phone's browser and sign in with your Stash credentials.
   - *Recommended: On iOS Safari or Android Chrome, tap **Add to Home Screen** for a full-screen app experience.*

---

## License Activation & PC Transfers

- Each **Backrooms Pro** key activates on **1 PC** at a time.
- **Activating:** Open **Hub → Upgrade to Pro**, paste your license key, and click **Activate License Key**.
- **Switching PCs:** Click **Backrooms Pro Active → Deactivate License** on your old PC to immediately release your activation slot, then activate on your new PC with the same key.

---

## Screenshots

<!-- Add your Hub, Watch, Studio, and Add Scenes screenshots here -->
> *Screenshots coming soon.*

---

## Support & Feedback

- Found a bug or need help with setup? Open an **[Issue](https://github.com/<your-username>/backrooms/issues)**.
