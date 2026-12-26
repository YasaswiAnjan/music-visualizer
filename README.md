# Dot-Matrix Music Visualizer

A single-file, Spotify-aware **now-playing music visualizer** that renders a full-spectrum audio-reactive LED dot matrix on a canvas, with synced lyrics and a turntable whose spinning record is made from the current track's album art.

**Live site:** <https://yasaswianjan.github.io/music-visualizer/>

![Single file](https://img.shields.io/badge/single--file-index.html-f2b233) ![No build step](https://img.shields.io/badge/build-none-8c8472) ![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-181717)

---

## Features

- **Full-spectrum dot-matrix visualizer** — wide-spectrum frequency analysis rendered as an LED dot matrix on `<canvas>`, with soft bloom, smooth peak caps, and an ambient glow that reacts to the music.
- **Demo mode** — silent full-spectrum preview; no audio input or account needed.
- **Audio File** — drop in any local audio file and analyse it live in the browser.
- **Live Mic** — visualise sound from your microphone. Analysis only: audio is never played through the speakers and never uploaded. Requires HTTPS or `http://127.0.0.1`.
- **Spotify integration** (Authorization Code + PKCE, no client secret):
  - Shows and controls playback on your other Spotify app / web player (Prev, Play/Pause, Next, click-to-seek).
  - **Free accounts:** remote-controls the active Spotify player.
  - **Premium:** **Play here** plays inside the card in the browser via the Web Playback SDK.
  - **Share audio:** optional tab/system audio capture so the dots react to the real sound (Spotify's stream is DRM-protected).
- **Synced lyrics** — automatic time-synced lyrics from [LRCLIB](https://lrclib.net) whenever Spotify is connected and a track is playing. Cached locally in the browser.
- **Vinyl deck** — a two-column layout with the player on the left and a turntable on the right. The whole face of the spinning record is the album art (with grooves, sheen and a centre hub); the tonearm rides the disc while music plays and swings out to its arm rest when playback pauses or stops. Locally generated disc art fills in for Demo, Audio File, Live Mic, Spotify standby/ads, and tracks whose artwork is missing or fails to load. Cross-fades on track changes and stacks below the player on narrow screens.
- **Poster-matched accent** — the card's LED-dot outline, turntable glow, tonearm details, controls, lyrics and visualizer accent follow the current disc art — the generated poster's palette (ember, grove, coral or lagoon), or two dominant hues sampled in-browser from the playing track's cover art when cross-origin access allows. The sampled accent stays put across pause/resume. Purple/magenta tones are never used: they are excluded from the generated palettes and filtered out when sampling cover art.
- **Lower Third** — toggle a caption overlay. Press `Esc` to close the Spotify panel.

## Using the live site

1. Open <https://yasaswianjan.github.io/music-visualizer/>.
2. Pick a source:
   - **Demo** — preview the visualizer.
   - **Audio File** — analyse a local audio file.
   - **Live Mic** — visualise microphone input.
   - **Spotify** — connect your Spotify account (see setup below).
3. Optionally press **Lower Third** to toggle the caption.

## Spotify setup

Spotify requires the redirect URI to match **character-for-character** (scheme, host, port, path and trailing `/`).

1. Go to <https://developer.spotify.com/dashboard> and open (or create) your app.
2. Under **Settings → Redirect URIs**, add exactly:
   ```
   https://yasaswianjan.github.io/music-visualizer/
   ```
   Include the trailing slash, use `https`, and do **not** add `index.html`.
3. **Save** the app settings. Spotify can take a minute to apply changes.
4. On the live page, press **Spotify**, paste your app's **Client ID**, and press **Connect**.

> The page sends the origin it is running on as the redirect URI. If you registered a different host/port (e.g. `http://127.0.0.1:8888/music.html` vs `http://localhost:8888/music.html`), it will not match. The live HTTPS URL above is unambiguous. The page also treats `/music-visualizer/` and `/music-visualizer/index.html` as the same redirect URI.

## Run locally

No build step or server is required for the live site. To run the same app from your machine:

```bash
python3 -m http.server 8888 --bind 127.0.0.1
# then open http://127.0.0.1:8888/index.html
```

To use Spotify locally, add this exact redirect URI to the same Spotify app:

```
http://127.0.0.1:8888/index.html
```

and always open it via `127.0.0.1` (not `localhost`). Microphone access also requires `http://127.0.0.1:8888` (or HTTPS) rather than `file://`.

## How it works

- Everything lives in a single `index.html` — no frameworks, no build step, no backend.
- Audio is analysed in the browser with the **Web Audio API** (`AnalyserNode`) and drawn on a 2D `<canvas>` via `requestAnimationFrame`.
- Spotify auth uses **Authorization Code + PKCE**; tokens are stored only in the browser's `localStorage`.
- Synced lyrics are fetched from LRCLIB using the track title, artist, and duration reported by Spotify.
- Album art is loaded directly from Spotify's image CDN; when cross-origin access allows, a tiny local canvas sample picks its two main hues for the accent color (no extra service).

## Privacy & notes

- Spotify tokens stay in your browser's local storage; **Disconnect** removes them. No client secret is used.
- Microphone audio is analysed locally and is never played back or uploaded anywhere.
- Lyrics are cached in your browser's local storage; the response only uses track title, artist, and duration.
- No credentials are stored in this repository.
- Spotify's stream is DRM-protected, so in-card playback drives the dots with a beat-synced visual accompaniment unless you use **Share audio**.

## Deploying

This repository is published with **GitHub Pages** from the `main` branch. To redeploy, push an updated `index.html` to `main`; GitHub Pages rebuilds automatically.

## Credits

- Lyrics by [LRCLIB](https://lrclib.net)
- Music data and playback by [Spotify](https://developer.spotify.com/)
