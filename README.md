# Nuvio TV — LG C1 fork

An unofficial fork of [NuvioMedia/NuvioTVSmart](https://github.com/NuvioMedia/NuvioTVSmart), tuned
for the **LG OLED C1** (webOS 6, Chromium 79). It's based on the Nuvio **1.4.9** release, and all
changes are on the `lg-c1-tweaks` branch. Other LG webOS 6 TVs will probably benefit too, but only
the C1 has been tested. Samsung/Tizen is not a target of this fork.

This fork is not affiliated with or supported by Nuvio. Report problems with these changes here,
not upstream.

## What this fork changes

### Playback and subtitles

- **Image-based subtitles (PGS / VobSub) work on webOS 6.** The bundled `libbitsub` decoder used
  WebAssembly features that Chromium 79 lacks (reference types, multi-value returns, SIMD), and it
  was loaded with `fetch()` from `file://`, which webOS blocks. The decoder is rebuilt from
  libbitsub 1.12.1 without those features and embedded in the app bundle
  (`vendor/libbitsub-compat/`).
- **Built-in MP4 subtitles (tx3g / mov_text) work on webOS.** The webOS service only read subtitles
  from MKV files. It now falls back to an MP4 timed-text reader, and those subtitles are drawn by
  the app because the TV's own renderer doesn't draw them. The file index and subtitle lines are
  cached, requests back off when a proxy returns HTTP 429, and a temporary network error no longer
  marks the track as "not fully supported".
- **Auto Sync works with MP4 subtitles.** Auto Sync can use an MP4's built-in subtitles as its
  reference, and the empty gap entries between lines are left out so they no longer skew the match.
- **Better startup subtitle choice.** Image-based built-in tracks rank below English (or your
  preferred language) text subtitles from addons, so a track the TV can't draw isn't picked
  automatically. You can still select it by hand.

### Navigation and resume

- **Resume after switching inputs or apps.** If you come back while Nuvio is still running, you
  return to the page you were on, or to the video at your position. If the stream link has expired,
  Nuvio fetches a fresh one from your addons. If that fails, it opens the source list with your
  last stream highlighted. If webOS closed Nuvio in the background, it opens on Home as normal.
- **Back from a movie's source list goes to its details page,** including movies opened from
  Continue Watching. Upstream went straight Home, so the details page was unreachable that way.
- **The source list highlights your last-used stream.** Pressing Back from the player highlights
  the stream that was actually playing.

### Look and feel

- **Redesigned source list.** The episode or movie info (logo, episode code and title, air date,
  runtime, ratings and summary) sits on the left over the backdrop. A compact column of sources is
  on the right, each row showing the stream name next to its description.
- **Smaller details page.** Content is drawn at 70%, so more fits on a 1080p UI canvas. The
  backdrop stays full-screen.
- **Smooth scrolling.** Moving between posters and episodes glides instead of snapping. On this TV,
  Nuvio's low-performance mode had turned scrolling animation off.

### Other

- **No startup update prompt.** Updating through the official installer would replace this build.
  Settings → About → Check for updates still works.

## Things that are LG C1 limitations, not bugs

- **Dolby Vision needs an MP4 file.** The C1's web player shows Dolby Vision (profile 5/8) for MP4
  files only. MKV files play the HDR10 layer.
- **TrueHD and DTS audio aren't supported by the TV's web player.** A file whose only audio is
  TrueHD or DTS won't start. Files that also include DD/DD+ play fine. Prefer sources with DD+
  audio.

## Install

See the [Releases](../../releases) page for the webOS `.ipk`. Install it in Developer Mode with the
webOS CLI (`ares-install`) or a homebrew installer. Read the release notes first: they explain
which service keys the build includes.

To build it yourself:

```bash
git clone -b lg-c1-tweaks https://github.com/adigamov/NuvioTVSmart-LG-C1.git
cd NuvioTVSmart-LG-C1
npm install
npm run package:webos   # uses local.properties if present, else local.example.properties
```

`scripts/gen-libbitsub-compat-wasm.mjs` regenerates the embedded decoder from
`vendor/libbitsub-compat/libbitsub_bg.wasm`. More detail is in [FORK.md](FORK.md).

---

_The original Nuvio README follows._

<div align="center">

  <img src="assets/brand/app_logo_wordmark.png" alt="Nuvio" width="300" />

  <p>
    A free, open-source media app for your phone, your desktop, and the TV you already own.
    <br />
    Bring your own sources. Nuvio turns them into a library with artwork, ratings, subtitles, and your place saved on every screen.
  </p>

[Website](https://nuvio.tv) · [GitHub releases](https://github.com/NuvioMedia/NuvioTVSmart/releases/latest) · [Support Nuvio](https://nuvio.tv/support)

</div>

## Get Nuvio TV

Nuvio TV supports **Samsung Tizen TVs from 2018 onward (Tizen 4+)** and **LG webOS TVs from 2020 onward (webOS 5+)**.
The startup compatibility baseline is Samsung Tizen 4.0 / Chromium 56 and LG webOS 5.0 / Chromium 68 when the platform reports those versions.

Platform capabilities are intentionally version-dependent:

- **Samsung Tizen 4.x** — the app and direct playback are supported, but torrent/P2P playback is unavailable by design. Some advanced audio and subtitle features may also be limited.
- **Samsung Tizen 5.x** — torrent/P2P playback is supported through the bundled local EngineFS service. The packaged PluginService, plugin execution and remote plugin synchronization also run on Tizen 5.x, including the Node 4.4.3 service runtime of Tizen 5.5.
- **Samsung Tizen 6+** — torrent/P2P and the packaged PluginService are supported. Plugin execution requires the packaged service plus the TV runtime's Worker and WebAssembly support. Tizen 6 and later use the same current Tizen service pipeline.
- **LG webOS 5.x** — torrent/P2P and the packaged plugin service are supported, with the limited plugin resource quotas used by the older webOS runtime.
- **LG webOS 6+** — torrent/P2P and the packaged plugin service are supported with the modern plugin resource quotas.

On Tizen 5+ and LG webOS, torrent/P2P uses only the bundled local companion service; no external torrent streaming server is configured or required.

- [Nuvio TV Installer](https://github.com/NuvioMedia/NuvioTVSmart/releases/latest) for Windows, macOS, and Linux
- [Nuvio TV Installer for iPhone and iPad](https://github.com/NuvioMedia/NuvioTVSmart/releases/latest) as an unsigned IPA, also available as an [AltStore/SideStore source](https://github.com/NuvioMedia/NuvioTVSmart/releases/latest/download/NuvioTVSmart-Installer-AltStore.json)
- [Nuvio TV Installer for Android](https://github.com/NuvioMedia/NuvioTVSmart/releases/latest) as an APK for phones and tablets
- [Samsung Tizen WGT](https://github.com/NuvioMedia/NuvioTVSmart/releases/latest) for manual installation
- [LG webOS Homebrew repository](https://raw.githubusercontent.com/NuvioMedia/NuvioTVWebOS/main/webosbrew/apps.json)
- [LG webOS IPK](https://github.com/NuvioMedia/NuvioTVSmart/releases/latest) for manual installation

## Build from source

```bash
git clone https://github.com/NuvioMedia/NuvioTVSmart.git NuvioTVSmart
cd NuvioTVSmart
npm install
npm run build
```

Build TV packages with:

```bash
npm run package:tizen
npm run package:tizen:store
npm run package:webos
```

`package:tizen` creates the unsigned WGT used by development and the Nuvio TV Installer. The installer signs it locally for the target TV before installation. `package:tizen:store` is a separate Seller Office build: it requires Tizen Studio/Web CLI and a configured security profile, and creates the signed Store package with the local EngineFS service included so Tizen 5+ retains torrent/P2P playback. Tizen 4 still reports P2P as unsupported at runtime. Nuvio TV is built with JavaScript, HTML, CSS, and platform TV APIs. Building requires Node.js and npm; package installation additionally requires the relevant Tizen or webOS tools.

## License

[GNU General Public License v3.0](./LICENSE)
