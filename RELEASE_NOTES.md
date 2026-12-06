# Diamond Radio ATS Mini 1.1.1 — Build 13

Diamond Radio ATS Mini **v1.1.1 build 13** adds generic companion add-on support and a set of receiver tuning, navigation, and persistence improvements. This package contains only the Diamond Radio receiver application.

## Receiver improvements

- **ADD-ONS** detects compatible ABI 1 companions in the opposite OTA slot and launches them through a checksummed one-time handoff.
- **VFO A/B** preserves each VFO's band, frequency, mode, and receiver state. The action is available after VOLUME and in Quick Set.
- Corrected **LSB BFO sign** and displayed tuning frequency.
- Added **25, 50, and 100 kHz AM/SW STEP** choices while preserving existing saved step indexes.
- Added **15-minute UTC offset** choices.
- Added continuous **SW ALL seek** and persistent Quick Set options.
- **AIR LO** covers 100–117 MHz; **CB** coverage extends through 27.995 MHz.
- Receiver state is restored after decoder sessions.

## Separate add-ons

Internet Radio, Internet TV, and IP Camera are available from [Diamond Radio ATS Mini Add-ons](https://github.com/khanfar/diamond-radio-ats-mini-addons). They are not embedded in this receiver image.

1. Install Diamond Radio v1.1.1 or newer.
2. In Diamond Dual Boot, configure Wi-Fi and open **SETTINGS → INSTALL ADD-ONS**.
3. Install the selected companion into the slot opposite Diamond Radio.
4. Boot Diamond Radio and open **ADD-ONS**.

Only one companion can occupy that slot at a time; installing another replaces the previous companion. Companions must be launched from Diamond Radio and are not standalone receiver firmware. Internet TV and IP Camera remain test packages, and TV audio underruns/video pauses remain open limitations.

## Existing decoder and PC Control notices

- **JTTY** remains experimental.
- **WSPR** remains incomplete and unavailable; its visible entry is intentionally non-clickable.
- ATS Mini PC Control and FT8 browser integration remain under development. Closing or reloading the final browser tab that owns the Mini USB connection can reboot the radio. Keep the original control tab open while using it and open other website links in new tabs.

## How to update

Connect the radio to an internet-enabled Wi-Fi network and use either:

- **Diamond Dual Boot → OTA UPDATE**, or
- **Diamond Radio → Settings → OTA UPDATE**.

Keep the radio powered and connected throughout the update. With **Diamond Dual Boot v2.0 or newer**, Diamond's OTA path updates the **current Diamond slot only** and preserves the other slot. Keeping known-good firmware in the other slot is recommended.

For manual installation:

1. Download the application image matching the radio's actual **16 MB or 8 MB** flash capacity.
2. Verify it against `SHA256SUMS.txt`.
3. Install it into an application slot using the official Diamond tools.
4. **Never overwrite the factory boot-manager partition.** The two application images are not interchangeable.

The **[Diamond Radio ATS Mini Offline Tool](https://github.com/khanfar/diamond-radio-ats-mini-offline-tool)** provides offline dual-boot installation, backup, restore, and slot maintenance.

**Do not use the OTA button inside PUBLIC ATS MINI when you want to preserve the other slot.** Its built-in updater writes the opposite slot. Update PUBLIC ATS MINI only through the manager's **PUBLIC ATS MINI - SAFE OTA** path, selecting the same slot where it currently runs.

## Package

- `diamond-mini-16mb.bin` — Diamond Radio application image for 16 MB radios
- `diamond-mini-8mb.bin` — Diamond Radio application image for 8 MB radios
- `diamond-mini-ota.json` — OTA update metadata
- `SHA256SUMS.txt` — download verification hashes
- `diamond-mini-licenses.zip` — license and third-party notices

Older releases remain available. No Diamond source code or companion application is included in this binary release repository.
