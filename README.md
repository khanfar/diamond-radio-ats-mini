# Diamond Radio ATS Mini

Official firmware releases for the **Diamond Radio ATS Mini** receiver.

- Product and Diamond-specific modifications: **M Khanfar**
- Distribution: **freeware**; Diamond-specific source code is not distributed
- Official website: **[diamondradio.web.app](https://diamondradio.web.app/)**
- Current public firmware version: **1.1.1 — Build 13**

This repository contains release binaries, update metadata, checksums, and license notices only. It is not a source-code repository.

## Latest update — Build 13

Diamond Radio ATS Mini **v1.1.1 build 13** adds the generic **ADD-ONS** menu and one-time authenticated launching of compatible companions. Internet Radio, Internet TV, and IP Camera are distributed separately in the [ATS Mini Add-ons repository](https://github.com/khanfar/diamond-radio-ats-mini-addons).

Receiver improvements include persistent **VFO A/B**, corrected LSB tuning, larger AM/SW tuning steps, 15-minute UTC offsets, continuous SW ALL seek, persistent Quick Set options, AIR LO coverage from 100–117 MHz, and CB coverage through 27.995 MHz.

Only one add-on can occupy the slot opposite Diamond Radio at a time. Install a companion with Diamond Dual Boot **SETTINGS → INSTALL ADD-ONS**, then open **ADD-ONS** in Diamond Radio. Add-ons are not standalone receiver firmware.

**JTTY remains experimental. WSPR is incomplete and unavailable.** Internet TV and IP Camera remain test packages; TV audio underruns and video pauses are still known limitations.

See [`RELEASE_NOTES.md`](RELEASE_NOTES.md) for features, usage, limitations, and installation guidance.

## Online USB tools

- [PC Control](https://diamondradio.web.app/pc-control.html) — receiver control, live FM FFT bars, scrolling audio waterfall, and NAVTEX USB decoding.
- [FT8 Live Map](https://diamondradio.web.app/ft8.html) — live FT8/FT4 + WF station data and map.

NAVTEX also runs directly on the radio. Open **MENU → DECODER → NAVTEX**, choose a channel, and use the on-screen controls. In PC Control, **SAVE LOG** exports received text and **NAV SCHED** provides the offline broadcast timetable.

These Mini integrations are under active development. Closing or reloading the final browser tab that owns the Mini USB connection can reboot the radio. Keep the original control tab open and use new tabs for other website links.

## Downloads

Choose the application image matching the radio's actual flash capacity:

| File | Flash capacity | Maximum application size |
| --- | ---: | ---: |
| `diamond-mini-16mb.bin` | 16 MB | 3,670,016 bytes |
| `diamond-mini-8mb.bin` | 8 MB | 2,621,440 bytes |

Always verify the downloaded file against `SHA256SUMS.txt`. The two images are not interchangeable. For offline backup, restore, dual-boot installation, and slot maintenance, use the **[Diamond Radio ATS Mini Offline Tool for Windows](https://github.com/khanfar/diamond-radio-ats-mini-offline-tool)**.

## Installation and dual boot

1. Back up the radio's existing firmware and settings.
2. Install the correct application image into an application slot using the official Diamond tools.
3. **Never overwrite the factory boot-manager partition.**
4. Keep known-good firmware in the other application slot when testing a new release.

For OTA, connect to internet-enabled Wi-Fi and use **Diamond Dual Boot → OTA UPDATE** or **Diamond Radio → Settings → OTA UPDATE**. With Diamond Dual Boot v2.0 or newer, Diamond's update path writes the current Diamond slot only and preserves the other slot.

**Do not use the OTA button inside PUBLIC ATS MINI when preserving the other slot.** Its built-in updater writes the opposite slot. Update PUBLIC ATS MINI only through the manager's **PUBLIC ATS MINI - SAFE OTA** path, selecting the slot where it currently runs.

## Community

- Telegram: https://t.me/+aftBqV_qRMlkZDVi
- Facebook: https://www.facebook.com/share/g/1EpCchUdzj/
- YouTube: https://www.youtube.com/@DiamondRadioOfficial

## Legal and third-party notices

Diamond Radio ATS Mini is based on the MIT-licensed GNBD/miniradio receiver framework and includes third-party components. Their copyright and license notices are preserved in `LICENSE`, `DIAMOND_FREEWARE_NOTICE.txt`, `THIRD_PARTY_NOTICES.md`, and `THIRD_PARTY_LICENSES/`.

Unmodified binary releases may be redistributed free of charge with these notices. Diamond names, logos, and visual identity are not licensed for branding derivative products. No rights of upstream or third-party authors are replaced or removed.
