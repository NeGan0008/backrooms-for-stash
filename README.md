# Backrooms — Mobile Companion & Video Pipeline for Stash

**Backrooms** is a fast, responsive companion web interface and media workflow hub for [Stash](https://github.com/stashapp/stash). Built to feel native on **iPhones, iPads, Tablets and Android Phone** over local Wi-Fi, Tailscale, or Cloudflare, it gives you a feature-packed streaming player, effortless metadata/marker editor, and GPU-accelerated video ingest pipeline—all from one lightweight Windows app.

---

## Why Backrooms?

- **Stop fighting Stash's clunky mobile UI:** Editing metadata, scraping scenes, or setting frame-accurate markers on a phone in stock Stash is painful—tiny inputs, awkward scrolling, and constant pinching/zooming. **Studio** is built from the ground up for touch screens so tagging, scraping, and creating markers on a phone feels effortless—like no other Stash client.
- **Way more than just another video player:** Plenty of clients offer basic playback. **Watch** packs a true full-featured experience: smooth vertical gallery viewing with pinch-zoom & background music, a gesture-driven video player with proper marker jumping & sprite scrubbing, custom card layouts, analytics, and deep library drill-downs.
- **Rarely touch your PC again:** With **Backrooms Pro**, you can upload or queue downloads, trim and cut middle sections, batch-encode on your GPU, merge clips, import to Stash, and even switch VPNs or shut down your PC—all from your **phone, iPad, tablet, or any PC browser**.

---

## Key Modules

1. **Hub** — Unified dashboard for launching Watch, Studio, themes, and host utilities.
2. **Watch** — Media viewer built for touch and widescreen alike, featuring gesture controls (2× hold-to-speed, double-tap seek, pinch-to-zoom, swipe-back), proper marker jumping, library browse/search, and a smooth gallery viewer.
3. **Studio** — Effortless touch-first metadata editor with Stash-Box scraping, frame-accurate scene marker creation, and gallery linking.
4. **Add Scenes** — Streamlined video ingest pipeline from phone upload (or remote download) straight into your Stash library. *(Present inside Studio)*

---

## Free vs. Pro

Backrooms is **free to use** with no time limits on core playback, tagging, and single-step importing. Upgrading to **Backrooms Pro** unlocks all power-user automation, customization, and batch tools with a **one-time 1-PC lifetime license**—so you almost never have to walk back to your PC or wrestle with stock Stash's mobile UI.

| Feature | Free | Pro |
| :--- | :---: | :---: |
| **Watch:** Mobile player, marker jumping, search, browse, galleries & ratings | ✅ | ✅ |
| **Studio:** Touch metadata editing, Stash-Box scraping & gallery linking | ✅ | ✅ |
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
- **Single Entry Point:** Access Watch and Studio from one clean dashboard across phone, iPad, tablet, or desktop.
- **Themes & Liquid Glass (Pro):** Switch between Obsidian, OLED Black, Midnight, and custom accents—or enable translucent iOS Liquid Glass styling.
- **Privacy Mode (Pro):** One-tap media blur, discreet lock-screen metadata, and Lorem text masking for safe browsing or screenshots.
- **Host Controls (Pro):** Remotely shut down your host PC (with 15s cancel timer) or switch between **Cloudflare One** and **Tailscale** directly from your device.

### 2. Watch (Streaming & Galleries)
- **Gesture-Driven Player & Proper Marker Jumping:** Tap-hold anywhere for **2× speed**, double-tap left/right to seek ±10s, pinch-to-zoom, swipe-to-dismiss, visual sprite scrubbing, and instant jump-to-marker drawer with end-timestamp tracking.
- **Library & Drill-Downs:** Browse scenes, performers, studios, tags, and galleries with custom sorting, live search, and instant preview clips on hover/swipe.
- **Scroll / Reels Feed (Pro):** Vertical full-screen swipe feed mixing scenes and images with pinch-zoom.
- **Smooth Gallery Viewer & Music (Pro):** Continuous vertical photo viewer with swipe/pinch lightbox, **ZIP downloads**, and shuffled background audio from your Music folder.
- **Card Customizer & Tag Filters (Pro):** Customize every badge/title/vignette corner on Scene & Performer cards, build custom Home lists, and pin favorite tag filter pills inside Performer/Studio pages.
- **O-Cup & O Stats Analytics (Pro):** Monthly & yearly tournament tracker plus detailed streaks, 12-month charts, and peak-time analytics.

### 3. Studio (Touch-First Tagging & Scraping)
- **Effortless Metadata Editing:** Built specifically to replace Stash's cramped mobile editing flow—auto-match fingerprints or search **Stash Box**, compare cover previews side-by-side, edit titles/dates/performers/studios/tags cleanly, and batch-edit multiple scenes.
- **Frame-Accurate Scene Markers:** Landscape split view + portrait controls with `.1s` / `1s` / `10s` step buttons, start/end range marking, and direct save to Stash *(10 saves/24h on Free, unlimited on Pro)*.
- **Gallery Linker & Downloader (Pro):** Download galleries straight to your chosen Stash folder, auto-scan, and link scenes + metadata in one tap *(requires `gallery-dl`)*.

### 4. Add Scenes (Ingest & GPU Transcoding Pipeline)
- **Free 1-Page Direct Mode:** Upload from your phone or tablet straight into your Stash library folder with automatic Stash scan and customizable thumbnail/preview/sprite generation.
- **Full 3-Step Pipeline & Editor (Pro):** Trim intro/outro, cut out multiple middle sections cleanly, and pick per-clip Codec & CQ while editing (with sticky split-screen landscape mode).
- **Staged Batch Encoding & Video Merge (Pro):** Prep multiple videos with individual trims/cuts/CQs and encode sequentially via **NVENC / QuickSync / AMF / CPU**, or **Lossless / Auto-Fit Merge** multiple clips without exceeding combined original size *(requires `FFmpeg`)*.
- **Batch Import & JDownloader 2 (Pro):** Import multiple processed scenes in one single Stash scan + media generation pass, or send links straight to **JDownloader 2** on your PC.

---
## Quick Start (Docker / Linux / Unraid / NAS)

The Docker edition comes as a compiled Linux binary with **`ffmpeg`**, **`ffprobe`**, and **`gallery-dl`** pre-installed.

1. Save this as **`docker-compose.yml`**:

```yaml
services:
  backrooms:
    image: ghcr.io/negan0008/backrooms:latest
    container_name: backrooms
    restart: unless-stopped
    ports:
      - "8888:8888"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    environment:
      - STASH_URL=http://host.docker.internal:9999   # Or your Stash IP/URL, e.g. http://stash:9999
      - HUB_PORT=8888
      - BACKROOMS_DATA_DIR=/data
      # Optional defaults (can also be changed inside Backrooms UI):
      # - STASH_SCENES_DIR=/scenes
      # - STASH_GALLERIES_DIR=/galleries
      # - DEFAULT_ENCODER_BACKEND=libx265          # or hevc_nvenc / hevc_qsv / libx264
    volumes:
      - ./data:/data
      # Uncomment & map to match your Stash library paths:
      # - /path/to/your/scenes:/scenes
      # - /path/to/your/galleries:/galleries
    # --- Optional Intel QuickSync GPU passthrough ---
    # devices:
    #   - /dev/dri:/dev/dri
    # --- Optional NVIDIA NVENC GPU passthrough (requires NVIDIA Container Toolkit) ---
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - driver: nvidia
    #           count: all
    #           capabilities: [gpu, video]
```

2. Start the container:

```bash
docker compose up -d
```

3. Open **`http://<your-server-ip>:8888`** on your phone, tablet, or browser and sign in with your Stash credentials.

> **Notes:**
> - All config, your **Backrooms Pro** license, queued videos (`New/`), and `Music/` persist inside `./data` across container updates.
> - Windows-only features (Remote PC Shutdown, Windows Recycle Bin, Cloudflare/Tailscale `.exe` switcher, and the local `JDownloader2.exe` launcher) are not included in Docker. Remote **My.JDownloader** queue control works normally.

## Quick Start (Windows)

### Requirements
- **Windows 10 / 11** PC running **Stash**
- Phone, iPad, tablet, or browser on the **same Wi-Fi** (or connected via Tailscale / Cloudflare)
- **Pro Features Only** *(not required for Free mode — auto-installed via `Setup_Tools.bat` or detected from `bin\` / `PATH`)*:
  - **FFmpeg & FFprobe** — required for Pro video encoding, trimming/cutting, and Auto-Fit merging
  - **gallery-dl** — required for the Pro Gallery Downloader

### Setup
1. Download the latest release `.zip` from the **[Releases](https://github.com/<your-username>/backrooms/releases)** page and extract the entire **`Backrooms`** folder to a permanent location (e.g. `C:\Backrooms` or `Documents\Backrooms`).
2. Make sure **Stash** is running on your PC.
3. *(Optional — Pro features only)* Double-click **`Setup_Tools.bat`** once to automatically check and download **FFmpeg** and **gallery-dl** into the `bin\` folder. Free users can skip this step.
4. Run **`Backrooms.exe`**.
5. Open the displayed local URL (`http://<your-pc-ip>:8888`) on your phone, tablet, or browser and sign in with your Stash credentials.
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

## Support & Feedback

- Found a bug or need help with setup? Open an **[Issue](https://github.com/<your-username>/backrooms/issues)**.
