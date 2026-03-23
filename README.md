# Krutons Net Speed

Live network upload and download speed monitor for [OpenDeck](https://github.com/nekename/OpenDeck). Shows current speeds with auto-scaling units, colour-coded arrows, and a scrolling bar graph of the last 20 seconds — all rendered in pure JavaScript.

![Net Speed](preview/netspeed.png)

---

## Features

- **Live download and upload speeds** — updates every 2 seconds
- **Auto-scaling units** — automatically switches between B/s, KB/s, MB/s, and GB/s as your speed changes
- **Colour-coded** — download and upload each have their own independently configurable colour
- **Scrolling history graph** — the bottom strip shows the last 20 samples for both download (solid) and upload (overlaid, semi-transparent) so you can see traffic patterns at a glance
- **Pure JS rendering** — no native binaries, no canvas module

---

## Layout

```
  ▼  6.5          ← download speed (teal arrow + white number)
     KB/S         ← auto-scaled unit

  ▲  8.9          ← upload speed (orange arrow + white number)
     KB/S

 ▓▓▓▓▒▒▓▓▓▓▓▓▓▓  ← 20-second history graph (down=teal, up=orange)
```

---

## Installation

1. Download `krutons-netspeed.sdPlugin.zip` from the [Releases](../../releases) page
2. Extract — you should have a folder called `com.kruton.netspeed.sdPlugin`
3. Copy it to your OpenDeck plugins directory:
   ```
   %APPDATA%\OpenDeck\plugins\
   ```
4. Restart OpenDeck
5. **Net Speed** will appear in the actions list under **Krutons Net Speed**

> **Note:** The folder must be named `com.kruton.netspeed.sdPlugin` exactly. OpenDeck uses the folder name to route button updates — a plain name like `netspeed.sdPlugin` will cause the button to show a static image.

---

## Customisation

Click the placed button to open its settings panel:

| Setting | Description |
|---------|-------------|
| **Download Colour** | Colour of the down arrow, unit label, and download bars in the graph. Default: teal `#00ffcc`. |
| **Upload Colour** | Colour of the up arrow, unit label, and upload bars in the graph. Default: orange `#ff9500`. |

A **Reset to defaults** button restores both colours.

---

## How it works

The plugin uses `systeminformation`'s `networkStats()` to read raw byte counters from all active network interfaces every 2 seconds. It takes the delta between ticks, divides by elapsed time, and renders a 144×144 PNG frame entirely in Node.js — pixel-level drawing with no native dependencies.

The history graph keeps the last 20 samples in a rolling buffer per button instance. Both download and upload bars share the same Y scale (based on the highest value seen in the window) so their relative sizes are always meaningful.

---

## Requirements

- **OpenDeck** (Windows 10+)
- Node.js 20+ (bundled with OpenDeck)

---

## Project structure

```
com.kruton.netspeed.sdPlugin/
├── index.js                  # Plugin backend — polling, rendering, WebSocket
├── manifest.json             # OpenDeck plugin manifest
├── images/
│   ├── plugin-icon.png
│   └── action-icon.png
├── propertyinspector/
│   └── index.html            # Settings panel (colour pickers)
└── node_modules/
    ├── ws/                   # WebSocket client
    └── systeminformation/    # Network stats
```

---

## Building from source

```bash
git clone https://github.com/kruton/krutons-netspeed
cd krutons-netspeed/com.kruton.netspeed.sdPlugin
npm install
```

Then zip the `com.kruton.netspeed.sdPlugin` folder and install as above.

---

## Credits

- System stats via [systeminformation](https://github.com/sebhildebrandt/systeminformation) by Sebastian Hildebrandt
- WebSocket via [ws](https://github.com/websockets/ws)
- Built for [OpenDeck](https://github.com/nekename/OpenDeck) by nekename

---

## License

MIT
