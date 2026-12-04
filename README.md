# Diamond Radio ATS Mini

Official firmware releases for the **Diamond Radio ATS Mini** receiver.

- Product and Diamond-specific modifications: **M Khanfar**
- Distribution: **freeware**; Diamond-specific source code is not distributed
- Official website: **[diamondradio.web.app](https://diamondradio.web.app/)**
- Current public firmware version: **1.1.0 — Build 12**

This repository contains release binaries, update metadata, checksums, and license notices only. It is not a source-code repository.

## Latest update — Build 12

Diamond Radio ATS Mini **v1.1.0 build 12** introduces **119 built-in Internet Radio stations**, seven language groups, direct station lists, favorites, up to 16 saved custom stations, and improved playback and connection recovery.

Choose from **BBC WORLD SERVICE, ALL LANGUAGES**, the seven language groups, and **CUSTOM STATIONS**. Open **MENU → INTERNET RADIO**, select a group, then press a station to listen. Rotate for volume, click for the station list, and hold for playback actions.

Before listening, ensure Wi-Fi has active internet and set **Settings → WI-FI DEMAND → OFF**. Stay close to the router; with a metal case, use the radio in the same room where practical. Removing the telescopic RF antenna during Internet Radio listening is recommended to reduce local FM interference; reconnect it for normal radio reception.

Custom MP3 stations can be added, edited, played, and deleted from the radio's local **`/iradio`** LAN page and are saved inside the radio.

**Internet TV is coming soon and is not included in this release.** No TV application image is published here.

**JTTY remains experimental. WSPR is incomplete and unavailable.**

See [`RELEASE_NOTES.md`](RELEASE_NOTES.md) for the complete station totals, usage instructions, known limitations, and installation guidance.

## Online USB tools

- [PC Control](https://diamondradio.web.app/pc-control.html) — receiver control, live FM FFT bars, scrolling audio waterfall, and NAVTEX USB decoding.
- [FT8 Live Map](https://diamondradio.web.app/ft8.html) — live FT8/FT4 + WF station data and map.

NAVTEX also runs directly on the radio. Open **MENU → DECODER → NAVTEX**, choose a channel, and use the on-screen controls for volume, tuning step, direct frequency entry, and message scrolling. In PC Control, open **NAVTEX**, select a preset or enter the USB dial frequency, and click **TUNE NAVTEX**. **SAVE LOG** exports the received message as TXT; **NAV SCHED** provides the offline broadcast timetable and distance sorting.

For ATS Mini, **radio volume 38** (approximately **60% in PC Control**) is a tested starting point, not a universal setting. Adjust during an active transmission for stable SYNC/LOCK and low ERR. Antenna, signal strength, interference, and environment affect the best setting; excessive volume can overload the decoder just as insufficient volume can make reception unreliable.

These Mini integrations are under active development. Closing or reloading the final browser tab that owns the Mini USB connection can reboot the radio; see the current release notes for the recommended temporary workflow.

## Downloads

For offline backup, restore, dual-boot installation, and slot maintenance, use the **[Diamond Radio ATS Mini Offline Tool for Windows](https://github.com/khanfar/diamond-radio-ats-mini-offline-tool)**.

Choose the application image matching the radio's actual flash capacity:

| File | Flash capacity | Maximum application size |
| --- | ---: | ---: |
| `diamond-mini-16mb.bin` | 16 MB | 3,670,016 bytes |
| `diamond-mini-8mb.bin` | 8 MB | 2,621,440 bytes |

Always verify the downloaded file against `SHA256SUMS.txt` before installation. The two images are not interchangeable: an image larger than the radio's application partition must not be installed.

## Installation and dual boot

Diamond Radio ATS Mini uses the Diamond dual-boot layout with two application slots and a separate factory boot manager.

1. Back up the radio's existing firmware and settings.
2. Open the official installation tools on [diamondradio.web.app](https://diamondradio.web.app/).
3. Select the correct 16 MB or 8 MB application image.
4. Install it into an application slot through the Diamond dual-boot tools. **Never overwrite the factory boot-manager partition.**
5. Start the new slot from the Diamond boot manager.

Keep a known-good firmware in the other application slot when testing a new release.

## OTA updates

With **Diamond Dual Boot v2.0 or newer** and Diamond Radio **v1.0.2 or newer**, connect Wi-Fi to an internet-enabled network and open **Settings → OTA UPDATE**. Diamond hands the update to the boot manager, which downloads the official release into the **current slot only**, verifies its exact size and SHA-256, and checks that the other slot stayed unchanged.

The manager's **OTA UPDATE → PUBLIC ATS MINI - SAFE OTA** path installs the latest public release into a user-selected slot and displays its version before installation. **SETTINGS → WIFI SETUP** scans networks and saves a manager-owned connection, so OTA also works into empty slots after a clean install. Typed password characters are visible for correction, saved passwords are not displayed, and the manager shows the connected IP address plus a green main-screen status indicator. Receiver-saved credentials can be reused too. A failed or cancelled installation does not select the incomplete image, but the selected slot may need reinstallation; the other slot is not intentionally modified. Keep the radio powered throughout installation.

Diamond Radio **v1.0.4** adds **Settings → WI-FI POWER**: NORMAL preserves the existing default/adaptive behavior, while SAFE - 13 dBm fixes the transmit limit for radios that need reduced Wi-Fi current. Dual Boot **v2.1** has an independent **SETTINGS → WIFI POWER** choice for manager connections and OTA. Reducing transmit power can reduce Wi-Fi range.

**Do not use the OTA button inside PUBLIC ATS MINI when you want to preserve the other slot.** Its built-in updater writes the opposite slot and will overwrite Diamond Radio if Diamond is installed there. Dual Boot cannot intercept that write. Always update PUBLIC ATS MINI through the manager's **SAFE OTA** path, selecting the same slot where it currently runs. Older manager and Diamond versions also lack the slot-preserving path.

## Companion projects

- [Diamond Radio ATS Mini Offline Tool](https://github.com/khanfar/diamond-radio-ats-mini-offline-tool) — offline dual-boot installation, backup, restore, and slot maintenance.
- [Diamond Radio ATS-25 Offline Tool](https://github.com/khanfar/diamond-radio-ats25-offline-tool) — ATS-25 firmware installation, backup, restore, maintenance, and offline EiBi Manager.
- [Diamond Radio ATS-25 USB PC Control](https://github.com/khanfar/diamond-radio-ats25-pc-control) — offline receiver control, decodes, favorites, and FT8 map.

## Community

- Telegram: https://t.me/+aftBqV_qRMlkZDVi
- Facebook: https://www.facebook.com/share/g/1EpCchUdzj/
- YouTube: https://www.youtube.com/@DiamondRadioOfficial

## Legal and third-party notices

Diamond Radio ATS Mini is based on the MIT-licensed GNBD/miniradio receiver framework and includes third-party components. Their copyright and license notices are preserved in:

- [`LICENSE`](LICENSE) — upstream MIT license
- [`DIAMOND_FREEWARE_NOTICE.txt`](DIAMOND_FREEWARE_NOTICE.txt) — Diamond binary distribution terms
- [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) — component attribution
- [`THIRD_PARTY_LICENSES/`](THIRD_PARTY_LICENSES/) — accompanying third-party license texts

Unmodified binary releases may be redistributed free of charge with these notices. Diamond names, logos, and visual identity are not licensed for branding derivative products. No rights of upstream or third-party authors are replaced or removed.
