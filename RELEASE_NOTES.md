# Diamond Radio ATS Mini 1.0.9 — Build 11

Diamond Radio ATS Mini **v1.0.9 build 11** is a feature and usability release. It adds flexible band-plan and tuning options, new signal visualizations, decoder improvements, easier location and Wi-Fi control, expanded Quick List actions, and a collection of receiver and online-service fixes.

## Tuning, bands, and reception

- **Optional band plan** — choose **Settings → BAND PLAN → OFF, SCALE, or AUTO**. **AUTO** is the default for a fresh installation. **OFF** restores the previous behavior.
- **Regional band-plan selection** — **Settings → BAND PLAN AREA** offers **ALL REGIONS, REGION 1, REGION 2, and REGION 3**.
- **Clear band and mode captions** — the activity LED remains visible, with band and mode captions placed beside it.
- **Smarter band transitions** — applicable band and modulation boundaries are handled automatically, including AM/SSB changes while tuning.
- **Manual bandwidth retained** — changing bandwidth while using the band plan no longer unnecessarily restores the previous value.
- **Smoother tuning and reduced tuning noise** — tuning response and audio behavior have been refined. **TUNE MUTE** defaults to **OFF** and remains optional.
- **Invertible tuning direction** — use **Settings → INVERT TUNING → NORMAL or INVERT**. The choice is saved.
- **Per-band reception memory** — compatible bands retain their reception settings, including tuning step and bandwidth choices.
- **AIR band with downconverter support** — select the AIR band and set the converter's local-oscillator value through **Settings → AIR LO OFFSET**. The displayed frequency can therefore follow the converted AIR frequency.
- **Improved seek behavior** — shortwave seeking is more predictable, and seek support is available for SSB reception.
- **Existing defaults retained where appropriate** — Wi-Fi on Demand defaults to **OFF**, and existing user preferences remain selectable.

## New spectrum and waterfall presentations

Five new views join the existing **GRAPH**, **WATERFALL**, and **SPECTRUM** displays:

- **RIDGE 3D** — a three-dimensional ridge-style spectrum presentation.
- **NEON BARS** — a bright, responsive bar-spectrum presentation.
- **DUAL TRACE** — two signal traces for comparing current and recent activity.
- **ZERO CENTER** — a dial-referenced audio spectrum with the tuned signal at the center. The scale reads **2 | 1.5 | 1 | .5 | 0 | .5 | 1 | 1.5 | 2**. USB appears on the positive/right side, LSB on the negative/left side, and AM can show both audio sidebands. In FM, this represents demodulated audio rather than a wideband RF display.
- **BAND FLOW** — a blue/cyan spectrum and waterfall presentation with frequency-end labels and a gold dial marker. It is also a dial-referenced demodulated-audio view, not a wideband RF/IQ receiver display.

### Use the views on the main screen

Open **Settings → SIGNAL BOX** and choose:

**GRAPH → WATERFALL → SPECTRUM → RIDGE 3D → NEON BARS → DUAL TRACE → ZERO CENTER → BAND FLOW**

The selected presentation appears inside the main screen's signal box and is saved for subsequent use.

### Use the full-screen views

1. From the normal receiver screen, **double-press the tuning knob** to open **WATERFALL**.
2. **Hold the knob** to move through the views in this order:

   **WATERFALL → SPECTRUM → RIDGE 3D → NEON BARS → DUAL TRACE → ZERO CENTER → BAND FLOW**

3. **Rotate the knob while a visual view is open** to tune the receiver.
4. After **BAND FLOW**, another hold returns to the existing color/full-screen controls. When the color prompt is shown, **rotate to preview the waterfall palettes**; hold again to continue through the existing display controls.
5. **Single-click** to exit back to the receiver.

The existing **DIAMOND, PHOSPHOR, AMBER, ICE, BLUE, VIOLET, and SUNSET** palettes remain available where applicable.

## Decoder improvements

- **FT8 + WF, FT4 + WF, and FT2 + WF** retain their waterfall decoding and station maps.
- **Detailed FT8-family presentation** — **DISPLAY STYLE 2 - DETAILED** is now the default. It provides six message rows and country flags while retaining the waterfall. Hold the knob, open **DISPLAY STYLE**, and choose **STYLE 1 - COMPACT** if preferred.
- **The obsolete legacy FT8 entry is hidden** — use **FT8 + WF** instead.
- **RTTY DWD added** — open **MENU → DECODER → RTTY DWD** and use its dedicated presets and settings.
- **Faster switching between related decoders** — while using RTTY, RTTY DWD, NAVTEX, PSK31, or WEFAX, a single click advances to the next of these modes without returning to the main decoder list.
- **Full-text message view** — hold the knob to open **DECODER ACTIONS**, then select **FULL TEXT**. Rotate to scroll and click to return to the decoder.
- **Favorites inside decoders** — open **DECODER ACTIONS → FAVORITES** to jump directly to a saved compatible HF favorite.
- **Text-layout corrections** — CW, RTTY, PSK31, NAVTEX, and related text screens use the available display area more consistently.
- **Existing NAVTEX support retained** — on-radio presets, direct frequency entry, tuning steps, message scrolling, and PC Control integration remain available.

### JTTY and WSPR status

- **JTTY is available for testing.** It is experimental in this release; reception reports and issue details are welcome. Use **MENU → DECODER → JTTY**, and hold the knob for its synchronization and reverse options.
- **WSPR is not complete and is not available.** Its menu entry is intentionally non-clickable in this release. Please do not interpret the visible entry as a functioning decoder.

## Location, Wi-Fi, EiBi, and Extra services

- **Manual Maidenhead QTH locator** — open **Settings → QTH LOCATOR** and enter a four- or six-character locator such as **KM72**. Leave it empty to return to automatic network-based location. The saved locator is used by FT8-family maps and distance calculations and by compatible EiBi/NAVTEX location features.
- **Decoders can operate locally** — Wi-Fi is not required for the actual audio decoding. Correct UTC time remains important for time-based digital modes; location-based maps and online schedules need either a saved/manual location or the appropriate online data.
- **Optional Wi-Fi on Demand** — **Settings → WI-FI DEMAND** allows Wi-Fi to be used when needed for supported online functions instead of remaining continuously active. It defaults to **OFF** for predictable behavior. Enabling it can add a short connection delay when an online feature opens.
- **Easier Wi-Fi remote access** — after joining Wi-Fi, the radio can show its current IP address and a QR code for opening the LAN remote-control page on a phone or computer.
- **More reliable EiBi downloads** — station data and transmitter information download more consistently.
- **Expanded Propagation information** — view the band-by-band day/night list and scroll through the available propagation pages.
- **Expanded Weather pages** — additional useful weather information is available by rotating through the pages.
- **Forecast and online-service reliability** — connection, refresh, and repeated-use behavior have been improved for Forecast, Weather, Propagation, and EiBi.

## Quick List and controls

- **Choose a band directly** — adding **BAND** to Quick List now opens a band picker instead of only advancing to the next band.
- **Up to seven Quick List actions** — configure as many as seven preferred shortcuts in the Quick List settings.
- **SPECTRUM quick action** — add **SPECTRUM** to Quick List for immediate access to the larger live spectrum display.
- **Frequency Lock retained** — when enabled, tuning is locked and the knob controls volume until Frequency Lock is disabled through the menu or Quick List.

## USB and LAN tools

- **Radio screenshots** — capture and save the ATS Mini screen from the supported PC Control and LAN remote-control interfaces.
- **Screen-capture freeze corrected** — the receiver returns to normal operation after a screenshot.
- **PC Control and FT8 integration retained** — supported receiver controls, live visualizations, FT8-family map data, and NAVTEX USB decoding remain available.

### PC Control development notice

ATS Mini PC Control and FT8 website integration remain under active development. The known issue where **closing or reloading the final browser tab that owns the Mini USB connection can reboot the radio** remains under investigation.

For now, keep the original PC Control or FT8 tab open while using the radio and open other website links in new tabs. This notice concerns the Mini browser integration; it does not describe a change to ATS-25 support.

## How to update

Connect the radio to an internet-enabled Wi-Fi network and use either:

- **Diamond Dual Boot → OTA UPDATE**, or
- **Diamond Radio → Settings → OTA UPDATE**.

Keep the radio powered and connected throughout the update. With **Diamond Dual Boot v2.0 or newer**, Diamond's OTA path updates the **current Diamond slot only** and preserves the other slot. Keeping known-good firmware in the other slot is still recommended.

For manual installation:

1. Download the application image matching the radio's actual **16 MB or 8 MB** flash capacity.
2. Verify it against `SHA256SUMS.txt`.
3. Install it into an application slot using the official Diamond tools.
4. **Never overwrite the factory boot-manager partition.** The two application images are not interchangeable.

The **[Diamond Radio ATS Mini Offline Tool](https://github.com/khanfar/diamond-radio-ats-mini-offline-tool)** provides offline dual-boot installation, backup, restore, and slot maintenance.

**Do not use the OTA button inside PUBLIC ATS MINI when you want to preserve the other slot.** Its built-in updater writes the opposite slot. Update PUBLIC ATS MINI only through the manager's **PUBLIC ATS MINI - SAFE OTA** path, selecting the same slot where it currently runs.

## Package

- `diamond-mini-16mb.bin` — application image for 16 MB radios
- `diamond-mini-8mb.bin` — application image for 8 MB radios
- `diamond-mini-ota.json` — OTA update metadata
- `SHA256SUMS.txt` — download verification hashes
- `diamond-mini-licenses.zip` — license and third-party notices

Older releases remain available. No Diamond source code is included in this binary release repository.
