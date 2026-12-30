# Cyberdeck — YO2LDK

A single-file radio launcher that runs in your web browser. `cyberdeck.html` (about 1 MB) bundles a **WebSDR receiver** and a **MeshCore communicator** behind an animated "cyberdeck" home screen. There is nothing to install: download the file and open it.

## Quick start

1. Download `cyberdeck.html`.
2. Open it in **Chrome, Edge or another Chromium-based browser** on a desktop.
3. Click **WebSDR** or **MeshCore**. Use the browser’s Back button to return to the launcher.

No radio at hand? The WebSDR has a **Start Demo (simulated)** button.

## Built-in applications

### WebSDR
- Direct USB access to RTL-SDR (R820T), Airspy R2/Mini, Airspy HF+ Discovery, HackRF, RX888/mkII and FUNcube Dongle Pro/Pro+
- IQ input over WebSocket (`rtl_tcp` or other bridge)
- AM, SAM, USB, LSB, CW, NFM, WFM, DSB and DRM modes, with noise blanker, noise reduction and auto notch
- Decoders: CW, RTTY, PSK31, APRS 1200, FT8, SSTV, WEFAX, DRM and RDS, plus a CW skimmer
- Spectrum display with adjustable FFT, averaging, zoom, band plan (CSV import) and custom background
- S-meter, space weather, HF propagation estimate, local weather and earthquake information

### MeshCore communicator
- Connects to a MeshCore node from the browser (serial or Bluetooth)
- Channel and direct messages, AES-128 private channels, region scope
- Radio settings (frequency, bandwidth, SF, CR, TX power) with EU 868 and USA/Canada presets
- Node list and map, message history with JSON/CSV export, raw serial view and CLI
- AlertBot with automatic replies, voice (text-to-speech) and weather/hazard alerts
- APRS-IS gateway (requires a licensed callsign and a valid passcode)

## Launcher options

| Option | What it does |
|---|---|
| **+ Add page** | Adds a shortcut to another HTML file or web address |
| **✎ / ✕** | Edits or deletes a shortcut (deleting asks for confirmation) |
| **Export / Import list** | Saves or restores your shortcuts as `cyberdeck-list.json` |
| **Launcher theme** | Green or Blue Navy / Cyan |
| **Theme for opened pages** | Green, Blue Navy / Cyan or Original |
| **Screensaver after** | 1, 3 (default) or 10 minutes, or never |
| **Start screensaver** | Starts it immediately |

The home screen shows local time, UTC and date, and a rotating Earth that you can drag. The screensaver mixes falling characters, radio messages, a radar sweep and a signal trace; any key, click or mouse movement closes it. Settings and shortcuts are stored in the browser (`localStorage`).

## Why a single HTML file instead of scripts, Java or an EXE?

- **No installation.** No Python, Node.js, Java runtime, installer or administrator rights for the app itself.
- **Portable.** Copy it to a USB stick or another computer and open it.
- **Cross-platform.** The same file works on Windows, Linux and macOS with a suitable browser.
- **No dependency setup.** No packages or library versions to manage.
- **Browser sandbox.** Unlike an EXE, the page reaches your USB, serial or Bluetooth device only after you choose and allow it.
- **Easy updates.** Replace one file. Export your shortcut list first as a backup.
- **Easy removal.** Delete the file; to remove saved settings, clear the browser’s site data.

## Requirements and limitations

- WebUSB, Web Serial, Web Bluetooth and WebHID are not available in every browser (Firefox and Safari lack most of them). Support on phones and tablets is limited.
- Some hardware still needs a system driver or permission: for example WinUSB (via Zadig) for RTL-SDR on Windows, or udev rules on Linux.
- **Not fully offline.** Fonts, the map library, map tiles, weather, space weather, earthquake data and APRS-IS need an internet connection.
- Weather and propagation features contact third-party services, and location may be derived from your IP address (ipwho.is) unless you enter one.
- A few optional features use a local helper program (bridge or CORS proxy) that is **not** included in this file.
- Pages you add yourself are only linked, not embedded: copy those files along with `cyberdeck.html`.

## Legal

Transmit only on frequencies and at power levels permitted by your licence and local regulations.

## Author

**YO2LDK** — 73!
