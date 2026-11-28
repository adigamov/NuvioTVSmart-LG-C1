# Nuvio TV — LG C1 / webOS 6 tweaks (fork)

This is a personal fork of [NuvioMedia/NuvioTVSmart](https://github.com/NuvioMedia/NuvioTVSmart),
based on the **1.4.9** release (tag `1.4.9`). All changes are on the `lg-c1-tweaks` branch and
target an LG OLED C1 (webOS 6, Chromium 79). Other platforms are intended to behave as upstream.

## Changes

**Playback and subtitles**

- **Image subtitles (PGS / VobSub) on webOS 6** — libbitsub 1.12.1 rebuilt without
  reference-types, multivalue and SIMD (Chromium 79 cannot run the stock wasm), embedded in
  the bundle instead of fetched from `file://` (`vendor/libbitsub-compat/`,
  `scripts/gen-libbitsub-compat-wasm.mjs`).
- **MP4 built-in subtitles (tx3g / mov_text) on webOS** — the webOS service falls back to the
  Tizen tx3g reader when a file is not Matroska; the index and sample text are cached per source
  and HTTP 429/503 responses are retried with back-off. These subtitles are drawn in the HTML
  overlay, and empty gap samples are left out of the Auto Sync timeline.
- **Startup subtitle choice** — on webOS, image-based built-in tracks rank below text subtitles
  from addons in the same language.

**Navigation and resume**

- **Resume after switching input or app** — a resident app returns to the page you were on, or
  reopens the player at the saved position. If the link has died, the player fetches a fresh one,
  then falls back to the source list. A cold start (webOS closed the app) opens Home.
- **Back** from a movie's source list opened from Continue Watching goes to its Detail page.
- **Source list** highlights the last-used stream, or after Back from the player the stream that
  was actually playing.

**Look and feel**

- **Source list layout** — an info column (logo, episode, air date, runtime, ratings, summary)
  over the backdrop, and a compact source column on the right.
- **Detail page** content is drawn at 70%; the backdrop stays full-screen.
- **Smooth focus scrolling** on webOS instead of snapping.

**Other**

- The startup update prompt is disabled (Settings → About → Check for updates still works).

## Build and install

`npm run package:webos` (see the upstream README), then install the `.ipk` with the webOS CLI.
This fork does not ship `local.properties`; build with your own.

Licensed as upstream; see [LICENSE](LICENSE).
