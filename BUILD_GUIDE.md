# Mini E-Reader Build Guide (UK)

A working checklist for building Paul Lagier's mini e-reader (Case V2.0, Firmware 2.0). Tailored for ordering from the UK and printing via an online service.

Source guide: <https://paullagier.craft.me/ereader2389232>

---

## Quick overview

- **Brain:** Heltec Wireless Paper (ESP32-S3 + 2.13" e-ink, all on one board)
- **Power:** Single-cell 3.7 V LiPo with JST SH1.25 connector
- **Case:** 5x 3D-printed PETG parts (Case V2.0)
- **Fasteners:** 6x M2x8 self-tapping screws (or optional heat-set insert upgrade)
- **Cable:** USB-C for flashing + charging

Assembled size: ~89 × 41 × 22 mm (about a stack of 2 credit cards).

---

## Step 1 — Order parts

Track everything in [`bom.csv`](./bom.csv). Open it in Numbers / Excel / Google Sheets.

### Decision: which assembly route?

| Route | Pros | Cons | Pick if… |
|---|---|---|---|
| **A. Self-tapping screws** (recommended for first build) | No extra tools. Cheap. | Threads can wear out after many open/close cycles. | You're new, or won't open the case much. |
| **B. Heat-set inserts + machine screws** | Stronger, reusable threads. | Needs a soldering iron with a fine tip. More fiddly. | You want a "premium" build and have a soldering iron. |

If unsure → **Route A**.

### Critical compatibility check

The Heltec board uses a **JST SH 1.25 mm 2-pin** battery connector — **not** the more common JST-PH 2.0 mm. Before buying a battery, zoom into the listing photos and confirm the plug pitch is **1.25 mm**. If you end up with a 2.0 mm connector you'll have to swap it with a soldering iron, which defeats the simple-build goal.

### Heltec LoRa band

When buying the Heltec Wireless Paper choose the **863–870 MHz** option (sometimes listed as "868 MHz" or "EU868"). That's the legal LoRa band for the UK. We don't actually use LoRa in this firmware, but it determines which radio chip is fitted.

### Where to buy (UK)

| Part | Fastest UK | Cheapest | Creator's affiliate link |
|---|---|---|---|
| Heltec Wireless Paper | Amazon UK / eBay UK | AliExpress Choice or heltec.org direct | <https://geni.us/FuG9> |
| 1500 mAh LiPo (583460) | Amazon UK | eBay UK / AliExpress | <https://geni.us/Gr6RG> |
| 1000 mAh LiPo (503450) | Amazon UK | eBay UK / AliExpress | <https://geni.us/iDIh83> |
| M2 self-tapping screws | Amazon UK | eBay UK | <https://geni.us/q8dKF> |
| M2 heat-set inserts (optional) | Amazon UK | AliExpress | <https://geni.us/ffOvm1E> |
| M2 machine screws (optional) | Amazon UK | eBay UK | <https://geni.us/rqfPNBO> |

> The geni.us links are the creator's Amazon affiliates — using them sends a small commission their way at no extra cost. Use them if you want to support the project.

---

## Step 2 — Get the case 3D printed

You don't own a printer, so we'll send the files to an online service.

### Files to upload

All five `.3mf` files from [`case-v2/`](./case-v2):

- `ereader_back_housing.3mf`
- `ereader_front_housing.3mf`
- `ereader_spacer_plate.3mf`
- `ereader_button_cap.3mf`
- `ereader_button_plunger.3mf`

### Print settings to specify

| Setting | Value |
|---|---|
| Material | **PETG** (durable + slightly flexible — better than PLA for daily handling) |
| Layer height | **0.2 mm** |
| Infill | **15–20 %** |
| Supports | **None** |
| Colour | Any — pick what you like (light colours show e-ink branding nicely) |

### Recommended services

1. **[Craftcloud](https://craftcloud3d.com/)** *(recommended)* — aggregator that compares many printers including UK-based ones. Upload the 5 files in one quote, pick PETG, sort by price or speed. Usually £15–30 all-in for a set this small.
2. **[JLCPCB 3D Printing](https://jlcpcb.com/3d-printing)** — cheapest globally, ships from China (1–2 weeks). Often £8–15 for the whole set.
3. **Local UK Etsy printer** — search Etsy UK for "PETG print service" — supports a small UK maker and posts within a few days. Message them with the print settings above.
4. **[PCBWay 3D Printing](https://www.pcbway.com/3dprint.html)** — similar to JLCPCB.

### Tips when ordering

- Upload **all 5 files in one order** to share shipping cost.
- The button cap and plunger are tiny — some services have a minimum part fee. Craftcloud handles this best.
- If the service asks about orientation, leave it on **auto** — these files are pre-oriented for printing.
- Total filament used is tiny (probably <50 g), so the bottleneck on price is shipping/min-order, not material.

---

## Step 3 — Pre-assembly prep (Heltec board)

When the Heltec Wireless Paper arrives it'll have a few extras you can put aside:

- **LoRa antenna** — not used, ignore.
- **Acrylic protection plate + standoffs** — not used (the printed case replaces them).
- **SH1.25 battery pigtail** — only useful if you plan to make your own battery cable.

You should be left with just the bare PCB.

---

## Step 4 — Flash the firmware

> ⏳ Detailed instructions go here once I have the firmware-flashing page from the guide. The firmware files are already in [`mini-ereader-download/Firmware/Firmware 2.0/`](./mini-ereader-download/Firmware/Firmware%202.0/) — pick the folder matching your board revision (V1.1 or V1.2).

In summary you'll need:

- **Arduino IDE** (or PlatformIO)
- The **Heltec ESP32 board package** added to Arduino
- Libraries: `heltec-eink-modules`, `Adafruit_GFX`, `U8g2_for_Adafruit_GFX`
- Custom partition file `partitions.csv` (provided in the firmware folder)
- USB-C cable + the right serial driver (CP210x or CH9102, depending on board rev)

Open `HeltecV1_2_Pala_One_2_0.ino` (or the V1.1 variant), select board "Heltec Wireless Paper", set the partition scheme to the custom one, and upload.

---

## Step 5 — Assemble the case

> ⏳ Step-by-step assembly to be filled in once I have the assembly page from the guide. Open questions:
>
> - Does the **spacer_plate** sit between the PCB and the back housing, or behind the e-ink display?
> - Battery placement — taped to the spacer plate, or sits free in the back housing?
> - Order of screws (front-to-back through the housing, or each part separately)?
> - Does the LiPo wire route through a slot on the spacer plate?

Rough mental model based on the part names:

1. Place LiPo into the back housing (likely held with a small piece of double-sided foam tape).
2. Lay the spacer plate over the battery — protects it from the PCB pins underneath.
3. Drop the Heltec PCB onto the spacer plate, USB-C port aligned with the back-housing cutout.
4. Plug the battery into the SH1.25 socket on the PCB.
5. Drop the button plunger into its sleeve so it sits over the on-board boot button.
6. Place the front housing over the e-ink display.
7. Press the button cap into the front housing from the outside.
8. Drive M2 self-tapping screws through the bosses to clamp the whole sandwich together.

(I'll refine this once you paste the assembly pages.)

---

## Step 6 — First boot & loading books

> ⏳ To be filled in. Likely flow:
>
> 1. Hold boot button while plugging in USB-C → device powers on.
> 2. Device creates a Wi-Fi access point on first boot.
> 3. Connect from phone/laptop, open the captive web UI.
> 4. Drag-and-drop `.txt` files into the upload page.
> 5. Optionally upload a custom sleep image (`pala_one_sleep_black_icon_v4.h` is the default).

Firmware code already supports: bookmarks, folders, page jump, to-do list, deep sleep, low-battery indicator.

---

## Build checklist

- [ ] Decide assembly route (A: self-tapping / B: heat-set inserts)
- [ ] Order Heltec Wireless Paper (868 MHz / EU)
- [ ] Order 1500 mAh OR 1000 mAh LiPo (verify SH1.25 1.25 mm connector!)
- [ ] Order screws (and inserts, if Route B)
- [ ] Upload `case-v2/*.3mf` to print service in PETG
- [ ] Confirm USB-C **data** cable on hand
- [ ] Install Arduino IDE + Heltec board package + libraries
- [ ] Flash firmware to Heltec board (test it boots before assembling!)
- [ ] Plug in battery, verify charging works via USB-C
- [ ] Assemble case, screw shut
- [ ] Connect to device Wi-Fi AP, upload a test book
- [ ] Read first page 🎉

---

## Open questions for the guide

When you have them, paste these pages from the Craft guide and I'll fold them in:

1. **Assembly steps** (so Step 5 stops being guesswork).
2. **Firmware flashing** (Arduino IDE setup, exact board profile, libraries with versions).
3. **First-boot flow** (how to enter upload mode, default Wi-Fi AP name/password).
4. **Any safety / battery handling notes** you want included.
