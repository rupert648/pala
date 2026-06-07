# rupert-mini-ereader

Personal fork of Paul Lagier's mini e-reader firmware for the Heltec Wireless Paper (V1.2 board, Firmware 2.0).

## Goal

The physical e-ink display has been damaged on the left ~15% of the screen (dark blob + vertical lines from over-pressure during case assembly). This fork shifts all rendered content right of a configurable **`LEFT_MARGIN`** so the damaged region is hidden and the device stays usable.

## What changed vs upstream

Versioned as **`2.0.0-rcm1`** (visible on the About screen and Settings web page).

- New `LEFT_MARGIN = 38` constant near the top of the sketch (~15% of 250px display width). Bump if damage spreads.
- Text-wrap width recomputed as `SCREEN_W - LEFT_MARGIN - MARGIN_X`, so book pages auto-rewrap to fit the usable area.
- All left-anchored text/graphics now anchor at `LEFT_MARGIN`:
  - Reader body text
  - Toast overlay (text + background clear)
  - Splash/error messages (`drawCenter` recentred inside usable area)
  - Section headers + horizontal rule under them
  - Menu rows / to-do list rows / strikethroughs
  - About screen rows
  - Upload screen Wi-Fi/SSID/Password/URL rows
  - Reader progress bar
- Right-anchored UI (battery icon, page number) unchanged — right side of screen is intact.
- Sleep screen bitmap left as-is — its left edge falls inside the damaged region but is only visible briefly.
- **One-shot cache wipe on first boot of the new firmware**: deletes stale per-book page-offset caches (`/pc_*.bin`) because page boundaries depend on text-wrap width. Gated by a `cfg_cache_v` preference so it only runs once per `CACHE_SCHEMA` bump.

## Reverting

- `git checkout v2.0-upstream -- firmware/` — restore upstream firmware files only
- `git reset --hard v2.0-upstream` — wipe all changes, back to baseline

## Upstream

- Original guide: <https://paullagier.craft.me/ereader2389232>
- Hardware: Heltec Wireless Paper V1.2 (ESP32-S3 + 2.13" e-ink, 250×122)

## Layout

- `firmware/HeltecV1_2_Pala_One_2_0/` — Arduino sketch (modified)
- `BUILD_GUIDE.md` — UK-focused build notes
- `bom.csv` — bill of materials
