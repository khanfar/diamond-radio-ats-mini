# Diamond Radio ATS Mini 1.1.0 — Build 12

Diamond Radio ATS Mini **v1.1.0 build 12** introduces a much larger Internet Radio experience, with **119 built-in stations**, simple station-group browsing, favorites, saved custom stations, and playback and reconnection improvements.

**Internet TV is coming soon. It is not included in this release.** This package contains only the Diamond Radio receiver application.

## Internet Radio

- **119 built-in stations** are ready to browse on the radio.
- **Seven language groups** make it easy to find stations without an extra category screen.
- **Ten station-group choices** are available: **BBC WORLD SERVICE, ALL LANGUAGES, ARABIC, ENGLISH, TURKISH, RUSSIAN, GERMAN, FRENCH, ITALIAN, and CUSTOM STATIONS**.
- Selecting a language opens its complete station list directly.
- **Favorites** can be added or removed from the playback actions menu and are saved on the radio.
- **Up to 16 custom MP3 stations** can be stored on the radio. Custom stations can be added, edited, played, and deleted through the radio's local LAN page.
- **More reliable listening** through improved buffering, connection recovery, and handling of short stream interruptions.
- **Cleaner playback screen** with the station, stream title, state, and volume kept easy to read.
- The previous station-list memory problem has been corrected, including when opening large groups.

### Station library by language

| Language group | Built-in stations |
| --- | ---: |
| Arabic | 20 |
| English | 24 |
| Turkish | 15 |
| Russian | 22 |
| German | 12 |
| French | 14 |
| Italian | 12 |
| **Total** | **119** |

The dedicated BBC World Service group is an additional way to reach its included service; it is not an extra station beyond the total above. **ALL LANGUAGES** shows the complete library. Station availability and stream quality depend on each provider and your internet connection. This player supports compatible **MP3 streams**, not every streaming format.

## Before listening

1. Connect the ATS Mini to a Wi-Fi network with **active internet access**.
2. Open **Settings → WI-FI DEMAND** and set it to **OFF**. Internet Radio needs a continuous connection while listening.
3. Keep the radio close to the router. If your radio has a **metal case**, use it in the **same room as the router** where practical for a stronger connection.
4. For cleaner Internet Radio audio, it is recommended to **remove the telescopic RF antenna while using Internet Radio** to reduce interference from local FM broadcasts. Reconnect it for normal radio reception.

Internet Radio uses your network connection. Ordinary radio reception and locally running decoders do not depend on Internet Radio being active.

## Listen on the ATS Mini

1. Open **MENU → INTERNET RADIO**.
2. Rotate to choose a station group and press to open it.
3. Rotate through the station list and press to start listening.
4. While playing:
   - **Rotate:** change volume.
   - **Single click:** return to the station list.
   - **Hold:** open **INTERNET RADIO ACTIONS**.
5. From the station list, **hold** to return to station groups.

The playback actions menu provides **STATION LIST, STATION GROUPS, ADD/REMOVE FAVORITE, STREAM INFORMATION, CHANGE LOCAL FM, EXIT INTERNET RADIO, and BACK TO PLAYBACK**.

If local FM interference is present, try **CHANGE LOCAL FM**. Use **EXIT INTERNET RADIO** to restore the previous receiver state.

## Add or manage custom stations

1. Connect your phone or computer to the same local network as the ATS Mini.
2. Open the radio's displayed IP address, followed by **`/iradio`**, in a browser. For example: `http://RADIO-IP/iradio`.
3. Under **Add custom station**, enter a name, a compatible primary MP3 URL, and an optional alternate URL.
4. Saved stations appear in **CUSTOM STATIONS** on the radio and under **My stations** on the LAN page.
5. Use the LAN page to **PLAY, EDIT, or DELETE** saved custom stations. Stop a custom station before editing or deleting it.

Custom stations and favorites are stored inside the ATS Mini and remain available without rebuilding the firmware. Their streams still require internet access when played.

## Internet TV status

**Internet TV will be released soon.** The separate TV companion is still being tested and improved and is deliberately **not included** in v1.1.0. No TV application image is attached to this release.

## Existing decoder and PC Control notices

- **JTTY** remains available as an experimental feature for testing.
- **WSPR** remains incomplete and unavailable; its visible entry is intentionally non-clickable.
- ATS Mini PC Control and FT8 browser integration remain under development. Closing or reloading the final browser tab that owns the Mini USB connection can reboot the radio. Keep the original control tab open while using it and open other website links in new tabs. This notice concerns the Mini integration, not ATS-25 support.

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

Older releases remain available. No Diamond source code and no Internet TV application are included in this binary release repository.
