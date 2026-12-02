# AudiobookDrop — Verified Full-Length Audiobook Samples & Benchmarks

Public-domain, unmodified full-length `.m4b` and `.mp3` audiobooks generated end-to-end by **[AudiobookDrop](https://audiobookdrop.com)** — a pay-per-book EPUB, PDF, and TXT to chaptered M4B & MP3 converter with no monthly subscription.

- **Try free (30s preview of your own book, no signup):** [https://audiobookdrop.com](https://audiobookdrop.com)
- **Live 6-voice comparison & sample player:** [https://audiobookdrop.com/#verified-samples](https://audiobookdrop.com/#verified-samples)
- **78-second end-to-end walkthrough video:** [Watch on YouTube](https://www.youtube.com/watch?v=dg9IgygrIBk)
- **Complete downloadable release (`v1.0-the-time-machine`):** [GitHub Release & SHA-256 Checksums](https://github.com/juan-xin-cai/audiobookdrop-samples/releases/tag/v1.0-the-time-machine)

---

## Why This Repository Exists

Most TTS audiobook tools only show cherry-picked 15-second clips. Multi-hour audiobooks fail in ways short demos hide: chapter drift, missing cover art, broken MP4 atoms, non-monotonic DTS muxer errors across dozens of chunks, or front/back matter accidentally narrated.

Every release in this repository is a **complete, unabridged public-domain novel** processed through AudiobookDrop's exact production pipeline (client-side EPUB3 parsing → 12-way parallel Kokoro-82M neural synthesis → FFmpeg `FFMETADATA1` M4B + MP3 ZIP packaging) alongside raw `ffprobe` output and SHA-256 checksums so you can inspect chapter markers, pacing, and player compatibility yourself before paying a cent.

---

## Featured Benchmark: *The Time Machine* (Complete Unabridged)

| Metric | Measured Value |
|---|---|
| **Source Book** | *The Time Machine* by H. G. Wells (1895, Public Domain — Standard Ebooks EPUB3) |
| **Sections Detected → Kept** | `17` detected → `4` boilerplate auto-skipped (`Imprint`, `Endnotes`, `Colophon`, `Uncopyright`) → **`13` story chapters** |
| **Book Length** | `178,635` characters (`~32,450` words) across `153` TTS chunks |
| **Narrator & Engine** | **Clara** (US English, `af_heart`) · **Kokoro-82M** |
| **Audio Duration** | **`3h 01m 35s`** (`10,895s`) |
| **End-to-End Build Time** | **`7m 23s`** (`5m 14s` parallel TTS + `2m 09s` FFmpeg chapter packaging) |
| **Audio Format & Container** | `AAC 64 kbps · 24 kHz`, embedded cover art (`attached_pic`), `+faststart` MP4 atom |
| **Published One-Time Order Cost** | **`$2.99`** (`$0.008 / 1,000 chars`, `$2.99` minimum, no subscription) |

### Direct Downloads (Permanent, Unmodified)

- **Full Chaptered Audiobook (`.m4b`, 88.4 MB):**
  [The-Time-Machine-Full-AudiobookDrop.m4b](https://github.com/juan-xin-cai/audiobookdrop-samples/releases/download/v1.0-the-time-machine/The-Time-Machine-Full-AudiobookDrop.m4b)
  `SHA-256: 70a4fa6d84eae30fbbcf16a41006c6f2c155e3ad637fc2fc9bfc32907a4a9b79`
- **Matching 13-Chapter MP3 Archive (`.zip`, 124.7 MB):**
  [The-Time-Machine-Full-MP3-Chapters-AudiobookDrop.zip](https://github.com/juan-xin-cai/audiobookdrop-samples/releases/download/v1.0-the-time-machine/The-Time-Machine-Full-MP3-Chapters-AudiobookDrop.zip)
  `SHA-256: 5e84017b30cf4bf86137f30ad4c4ce64b1606c4c0b2a8986938ed91fd185d55b`
- **Raw `ffprobe` Verification Report (`.json`):**
  [ffprobe-raw.json](https://github.com/juan-xin-cai/audiobookdrop-samples/releases/download/v1.0-the-time-machine/ffprobe-raw.json)

---

## Verified 13-Chapter M4B Map (`ffprobe`)

| # | Chapter | Start | End |
|---:|---|---:|---:|
| 01 | Chapter I | `0:00` | `17:37` |
| 02 | Chapter II | `17:37` | `28:43` |
| 03 | Chapter III | `28:43` | `40:34` |
| 04 | Chapter IV | `40:34` | `1:02:55` |
| 05 | Chapter V | `1:02:55` | `1:39:14` |
| 06 | Chapter VI | `1:39:14` | `1:51:08` |
| 07 | Chapter VII | `1:51:08` | `2:05:06` |
| 08 | Chapter VIII | `2:05:06` | `2:19:04` |
| 09 | Chapter IX | `2:19:04` | `2:33:05` |
| 10 | Chapter X | `2:33:05` | `2:39:05` |
| 11 | Chapter XI | `2:39:05` | `2:49:43` |
| 12 | Chapter XII | `2:49:43` | `2:59:56` |
| 13 | Epilogue | `2:59:56` | `3:01:35` |

### Verify Locally with `ffprobe`

```bash
ffprobe -v quiet -print_format json -show_format -show_streams -show_chapters \
  The-Time-Machine-Full-AudiobookDrop.m4b
```

Check for:
- `chapters`: 13 exact chapter entries spanning `0.000` → `10895.0`
- `streams[0]`: `aac` (`24000 Hz`, ~64 kbps)
- `streams[1]`: embedded cover image (`disposition.attached_pic = 1`)

---

## How to Load `.m4b` & `.mp3` on Your Device

- **iPhone & iPad (Fastest — no Mac needed):** Save the `.m4b` to iCloud Drive or Files, then tap **Share → [BookPlayer](https://apps.apple.com/app/bookplayer/id1138219998)** (free, open-source iOS app) for full clickable chapter navigation, embedded cover art, and sleep timers.
  *(Platform note: iOS Apple Books does not import `.m4b` files directly from the Files app. To listen inside Apple Books on iPhone, import the `.m4b` into Apple Books on a Mac first and sync via Finder.)*
- **Mac (Apple Books):** Double-click `The-Time-Machine-Full-AudiobookDrop.m4b` — it opens straight into Apple Books with embedded artwork and all 13 clickable chapters.
- **Android:** Move the `.m4b` (or unzipped numbered `.mp3` folder) into your audiobook folder and open **Smart AudioBook Player** or **Voice Audiobook Player**.
- **Windows / Linux / Self-Hosted / Car:** Play `.m4b` in **Audiobookshelf**, **Plex + Prologue**, or **VLC**, or copy the unzipped numbered `.mp3` files onto USB car stereos and standalone MP3 players.

---

## Engineering Note: Fixing Multi-Chunk FFmpeg Concat Drift

While generating this 3-hour benchmark, chapters containing 10+ Kokoro-82M MP3 chunks triggered FFmpeg's `Application provided invalid, non monotonically increasing dts to muxer in stream 0` error under `-f concat -c copy` due to subtle MP3 frame/Xing duration drift across chunks.

AudiobookDrop's production packager resolves this by assembling multi-chunk chapters through decoded PCM `filter_complex` concatenation (`concat=n=N:v=0:a=1,aresample=24000,asetpts=N/SR/TB[out]`, batched safely in groups of 40) before muxing chapters into a single `+faststart` `.m4b` with exact `FFMETADATA1` timestamps.

---

## Pricing & Explicit Boundaries

- **Pay-per-book pricing (no subscription, no account):** `$0.008 / 1,000 chars` (`$2.99` minimum, `$1.99` single-chapter trial under 60k chars, `~$4.00` for a typical 80,000-word / 500k-char novel). Every paid order includes **both** the chaptered `.m4b` and the matching numbered `.mp3` chapters ZIP.
- **Privacy:** Parsing, DRM detection (`META-INF/encryption.xml`), boilerplate skipping, and quoting run 100% locally in your browser. Free 30-second previews send only a ≤450-character excerpt. Cloud download links auto-delete after 7 days while your downloaded files are yours to keep offline forever.
- **Guarantee:** 14-day Successful Conversion Guarantee (free regeneration or full refund if synthesis fails or audio is unplayable).
- **Explicit limits:** Strictly **DRM-free** books only (no DRM stripping), **text-layer PDFs** only (no OCR yet), **preset voices** only (no voice cloning), up to `1,500,000` characters per order.

---

Built independently at **[audiobookdrop.com](https://audiobookdrop.com)** · [Pricing](https://audiobookdrop.com/#pricing-table) · [About](https://audiobookdrop.com/about) · [llms.txt](https://audiobookdrop.com/llms.txt)
