# LunarTrack 🌕🛰️

A live lunar mission tracker built as a single HTML file. No build tools, no dependencies to install, no backend. Just open it in a browser and go.

Built to track the Artemis II launch on April 1, 2026 — the first crewed lunar mission in over 50 years.

![LunarTrack Globe View](screenshot.png)

---

## What it does

**3D Globe** — powered by CesiumJS with live trajectory paths for all three upcoming lunar missions plotted over a real Earth. Zoom out far enough and the Moon appears as a body in space.

**Orbit Paths** — an animated canvas diagram showing the geometry of each mission's transfer trajectory. Artemis II's free-return figure-8, Chang'e 7's direct polar transfer, and ispace M3's low-energy swing via the L1 Lagrange point.

**Visibility Calculator** — type any city or address, it geocodes your location via OpenStreetMap Nominatim, fetches your elevation automatically, then calculates moonrise/moonset times, ISS pass predictions for the next 24 hours, and a naked-eye guide for watching the Artemis II launch and lunar flyby.

**Mission Profiles** — full specs, crew bios, spacecraft details and mission timelines for all three missions.

**Sidebar** — live countdown to Artemis II launch, real-time Moon phase/illumination/distance, per-mission event timelines, and direct links to NASA live streams and RSS feeds.

---

## Missions tracked

| Mission | Agency | Launch | Type |
|---|---|---|---|
| Artemis II | NASA / CSA | Apr 1, 2026 | Crewed lunar flyby |
| Chang'e 7 | CNSA | Late 2026 | Robotic south pole lander |
| ispace Mission 3 | ispace-U.S. / Draper / NASA CLPS | 2027 | Commercial lander (far side) |

---

## Setup

1. Clone or download the repo
2. Get a free Cesium Ion token at [cesium.com/ion](https://cesium.com/ion)
3. Open `lunar-tracker.html` and paste your token on line 757
4. Serve over HTTP (required for Cesium and geocoding APIs)

```bash
python3 -m http.server 8080
# then open http://localhost:8080/lunar-tracker.html
```

> Opening the file directly via `file://` will block Cesium's tile requests and the geocoder. Always use a local server.

---

## Stack

- [CesiumJS](https://cesium.com/cesiumjs/) — 3D globe and geospatial rendering
- [satellite.js](https://github.com/shashwatak/satellite-js) — SGP4 orbital mechanics and ISS pass prediction
- [OpenStreetMap Nominatim](https://nominatim.org/) — free address geocoding
- [Open-Elevation](https://open-elevation.com/) — free elevation lookup
- NASA CelesTrak — TLE data source for ISS tracking
- Vanilla HTML/CSS/JS — no framework, no build step

---

## Extending it

A few things worth building on top of this:

- Pull live TLE data from CelesTrak on page load instead of using the hardcoded ISS TLE
- Add real ephemeris data from JPL Horizons for precise Artemis II position once launched
- Embed a NASA YouTube live stream iframe during the launch window
- Add a WebSocket feed for live telemetry once NASA publishes one

---

## Notes

Trajectory paths on the globe and orbit diagram are schematic, not precisely computed from real ephemeris data. They represent the correct geometric shape and mission phases but are not suitable for navigation, obviously. For precise data I'll use [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/) or [CelesTrak](https://celestrak.org/).

---

## License

MIT. Build on it, fork it, share it. If you do something cool with it, open an issue and let me know.