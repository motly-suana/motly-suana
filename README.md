<p align="center">
  <a href="https://motlysuana.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Motlysuana" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  Hi, I'm <b>Motlysuana</b> — 16, from Vietnam.<br />
  I build lightweight desktop apps, Go backends, and browser tools that I actually use every day.
</p>

<p align="center">
  <a href="https://motlysuana.org"><b>motlysuana.org</b></a> ·
  <a href="https://github.com/motly-suana/MotlySCL">MotlySCL</a> ·
  <a href="https://github.com/motly-suana/motly-auth-api">motly-auth-api</a> ·
  <a href="https://github.com/motly-suana/native-page-translator">native-page-translator</a>
</p>

---

## What I'm Building

### [MotlySCL](https://github.com/motly-suana/MotlySCL)
A desktop SoundCloud player for **Windows, Linux, and macOS** written in Rust (`egui` + `rodio`), without Electron or WebView.

- Uses roughly **~5 MB RAM** in the system tray and **under 90 MB** while playing.
- Supports SoundCloud login (or guest listening), Discover charts, importing playlists from YouTube/Spotify/etc., synced lyrics, 10-band EQ, Google Cast / DLNA speakers, and Discord Rich Presence.
- Current release: **[`v1.8.1`](https://github.com/motly-suana/MotlySCL/releases/latest)** (~10 MB binary).

### [motly-auth-api](https://github.com/motly-suana/motly-auth-api)
The small Go (`net/http`) server behind [`motlysuana.org`](https://motlysuana.org), written with only the Go standard library.

- Handles SoundCloud OAuth sign-in and session token refresh for MotlySCL so app secrets never live inside the desktop binary.
- Stores encrypted sessions on disk (or Redis) and serves the MotlySCL landing page and install scripts.

### [native-page-translator](https://github.com/motly-suana/native-page-translator)
A Chrome / Edge extension for translating web pages between English and Vietnamese.

- Translates pages in place without breaking layouts, supports image OCR, and lets you ask quick questions about selected text using your own API keys.

---

## MotlySCL Preview

<table>
  <tr>
    <td width="33.3%" valign="top">
      <a href="https://github.com/motly-suana/MotlySCL">
        <img width="100%" src="https://raw.githubusercontent.com/motly-suana/MotlySCL/main/docs/preview-library.png" alt="MotlySCL Library and Search" />
      </a>
    </td>
    <td width="33.3%" valign="top">
      <a href="https://github.com/motly-suana/MotlySCL">
        <img width="100%" src="https://raw.githubusercontent.com/motly-suana/MotlySCL/main/docs/preview-nowplaying.png" alt="MotlySCL Now Playing and Queue" />
      </a>
    </td>
    <td width="33.3%" valign="top">
      <a href="https://github.com/motly-suana/MotlySCL">
        <img width="100%" src="https://raw.githubusercontent.com/motly-suana/MotlySCL/main/docs/preview-equalizer.png" alt="MotlySCL 10-Band Equalizer" />
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Library &amp; Search</sub></td>
    <td align="center"><sub>Now Playing &amp; Queue</sub></td>
    <td align="center"><sub>10-Band Equalizer</sub></td>
  </tr>
</table>

---

## Tools I Use

| Area | Tools |
| :--- | :--- |
| **Desktop** | `Rust`, `egui`, `winit`, `rodio`, `symphonia` |
| **Backend** | `Go` (`net/http`), `Docker`, `Linux` |
| **Web & Extensions** | `JavaScript`, `TypeScript`, `HTML/CSS`, `Chrome MV3` |
