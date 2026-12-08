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
  Hi, I'm <b>Motlysuana</b> — a 16-year-old developer from Vietnam.<br />
  I build small, fast desktop apps, Go backends, and browser tools I use every day.
</p>

<p align="center">
  <a href="https://motlysuana.org"><b>motlysuana.org</b></a> ·
  <a href="https://github.com/motly-suana/MotlySCL">MotlySCL</a> ·
  <a href="https://github.com/motly-suana/motly-auth-api">motly-auth-api</a> ·
  <a href="https://github.com/motly-suana/native-page-translator">native-page-translator</a>
</p>

---

### Projects

- **[MotlySCL](https://github.com/motly-suana/MotlySCL)** — A desktop SoundCloud player for Windows, Linux, and macOS written in Rust (`egui` + `rodio`), without Electron or WebView. Uses ~5 MB RAM in the system tray and under 90 MB while playing. Supports SoundCloud login or guest listening, Discover charts, playlist import (YouTube/Spotify/etc.), synced lyrics, 10-band EQ, Google Cast / DLNA, and Discord Rich Presence. ([`v1.8.1`](https://github.com/motly-suana/MotlySCL/releases/latest))
- **[motly-auth-api](https://github.com/motly-suana/motly-auth-api)** — The Go (`net/http`) server behind [`motlysuana.org`](https://motlysuana.org), written using only the Go standard library. Handles SoundCloud OAuth sign-in, encrypted session storage, and token refresh so app secrets stay off the client.
- **[native-page-translator](https://github.com/motly-suana/native-page-translator)** — A Chrome / Edge extension that translates web pages between English and Vietnamese in place, with image OCR and quick AI explanations using your own API keys.

---

### Preview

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

### Tools

- **Desktop:** `Rust`, `egui`, `winit`, `rodio`, `symphonia`
- **Backend:** `Go` (`net/http`), `Docker`, `Linux`
- **Web & Extensions:** `JavaScript`, `TypeScript`, `HTML/CSS`, `Chrome MV3`
