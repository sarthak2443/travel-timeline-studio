# Travel Timeline Studio

**Live App:** https://sarthak2443.github.io/travel-timeline-studio/  
**Repository:** https://github.com/sarthak2443/travel-timeline-studio

A zero-dependency, single-file **1080×1920 vertical travel timeline video generator** that runs 100% locally in your browser — no API keys, no server, and your location data never leaves your device.

## What's Inside
- `index.html` — The complete Travel Timeline Studio app
- `itinerary-sample.json` — Clean 3-trip starter template (Mumbai sample) for friends
- `LICENSE` — MIT License

## Quick Start (for Friends)
1. Open **[https://sarthak2443.github.io/travel-timeline-studio/](https://sarthak2443.github.io/travel-timeline-studio/)** in Chrome, Edge, Firefox, or Safari (or download this repo and double-click `index.html`).
2. Open the **Edit Itinerary** tab:
   - Click **Friends Sample Template** or **Clear All (Blank)** to start fresh.
   - Click **+ Add Trip** and type any city name worldwide — coordinates auto-fill via free **OpenStreetMap Nominatim** search with instant fallback to 60+ built-in Indian and global city presets.
   - **OR** click **Import Timeline.json** to load your Google Maps Timeline export (modern on-device format or legacy `Records.json` / Semantic Location History). It filters by your chosen year, strips GPS jumps and stationary drift, calculates Haversine distances from GPS points, and groups trips going farther than 75 km from your home city.
3. Click **Export itinerary.json** to save your custom itinerary and share it with others.
4. Open **Play & Export** → click **Record & Download Video** to capture a **1080×1920, 30 fps** vertical video.

## Export Your Google Maps Timeline
- **Android:** Settings → Location → Location services → Timeline → Export Timeline data
- **iPhone:** Google Maps → profile picture → Settings → Location & privacy → Export Timeline data

*(Timeline must already be turned on for older trips to be present.)*

## Convert `.webm` to `.mp4` for Reels / Shorts (Optional)
Safari records `.mp4` directly; Chrome, Edge, and Firefox record `.webm`. To convert cleanly with FFmpeg:
```bash
ffmpeg -i travel-timeline-2026.webm -c:v libx264 -pix_fmt yuv420p -crf 20 -r 30 travel-timeline-2026.mp4
```

## Host Free on GitHub Pages
1. Create a new public GitHub repository and upload `index.html`, `itinerary-sample.json`, `README.md`, `LICENSE`, and `.gitignore`.
2. Go to **Settings → Pages** → choose **Deploy from a branch** → `main` / `/(root)` → Save.
3. Share the URL with friends!

## Credits & CORS Note
- Satellite imagery: NASA GIBS **BlueMarble_ShadedRelief_Bathymetry** (`GoogleMapsCompatible_Level8`, zoom levels 1–8) with a built-in dark relief vector map fallback when offline or if a browser blocks CORS pixel reads on local `file://` URLs. Hosting via GitHub Pages or `python3 -m http.server` ensures clean canvas export with NASA tiles enabled.
- City coordinate search: Free **OpenStreetMap Nominatim** geocoding API with automatic fallback to built-in city presets when offline or unavailable.
