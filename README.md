# rupert-mini-ereader

Personal fork of Paul Lagier's mini e-reader firmware for the Heltec Wireless Paper (V1.2 board, Firmware 2.0).

## Goal

The physical e-ink display has been damaged on the left ~15% of the screen (dark blob + vertical lines from over-pressure during case assembly). This fork adds a configurable **left margin** so all rendered content avoids the damaged region, keeping the device usable.

## Upstream

- Original guide: <https://paullagier.craft.me/ereader2389232>
- Hardware: Heltec Wireless Paper V1.2 (ESP32-S3 + 2.13" e-ink, 250×122)

## Layout

- `firmware/HeltecV1_2_Pala_One_2_0/` — Arduino sketch (modified)
- `BUILD_GUIDE.md` — UK-focused build notes
- `bom.csv` — bill of materials
