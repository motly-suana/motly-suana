<p align="center">
  <a href="https://motlysuana.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Motlysuana — Native Rust, Pure Go & Browser Systems" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <sub><em>
    16, building from Vietnam.<br />
    Most modern software trades responsiveness and memory for bloated runtime wrappers.<br />
    I prefer native binaries, high-concurrency backends, and interfaces that stay fast and out of your way.
  </em></sub>
</p>

<p align="center">
  <b><a href="https://motlysuana.org">motlysuana.org →</a></b>
  <br />
  <samp>
    <a href="https://github.com/motly-suana/MotlySCL">MotlySCL</a> ·
    <a href="https://github.com/motly-suana/motly-auth-api">motly-auth-api</a> ·
    <a href="https://github.com/motly-suana/native-page-translator">native-page-translator</a> ·
    <a href="https://github.com/motly-suana/MotlySCL/releases/latest">releases</a>
  </samp>
</p>

---

## Now

desktop systems & audio<br>
﹂**Building [MotlySCL](https://github.com/motly-suana/MotlySCL)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂pure Native Rust SoundCloud client for Windows &amp; Linux (`winit`, `glutin`, `egui` OpenGL `glow`, `rodio`, `symphonia`)<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂measured on Windows 11 Pro: **2.0–8 MB** idle tray RAM · **< 90 MB** open window (`35–85 MB` playback · on-demand CJK font loading)<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂portable Windows MSVC `.exe` &amp; Linux `x86_64` AppImage (`v1.7.9`) with Wi-Fi Speakers (Google Cast &amp; DLNA/UPnP), 13 modular Ultra-Lite toggles, Discover charts, 6 themes (OLED Pitch Black), 10-band RBJ EQ + WSOLA Speed/Pitch DSP, Synced Lyrics, Miniplayer, Playlist Importer, DPAPI / Secret Service &amp; AES-128 HLS

high-concurrency infrastructure<br>
﹂**Running [motly-auth-api](https://github.com/motly-suana/motly-auth-api) · [`motlysuana.org`](https://motlysuana.org)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂zero-framework pure Go (`net/http`) SoundCloud OAuth 2.1 (PKCE) gateway & embedded showcase portal<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂AES-GCM encrypted session store, Upstash Redis sync, rate limiting & strict SSRF/CORS hardening

browser performance & ai pipelines<br>
﹂**Maintaining [native-page-translator](https://github.com/motly-suana/native-page-translator)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂Chrome / Edge MV3 bilingual EN/VI page translator, OCR Vision & AI Quick Solver (`v5.0`)<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂Streaming Wave Batching, two-phase Read/Write DOM & multi-key smart striping across 16+ AI providers

---

## Showcase

<table>
  <tr>
    <td width="33.3%" valign="top">
      <a href="https://github.com/motly-suana/MotlySCL">
        <img width="100%" src="https://raw.githubusercontent.com/motly-suana/MotlySCL/main/docs/preview-library.png" alt="MotlySCL Liquid Glass Library and Search" />
      </a>
    </td>
    <td width="33.3%" valign="top">
      <a href="https://github.com/motly-suana/MotlySCL#screenshots">
        <img width="100%" src="https://raw.githubusercontent.com/motly-suana/MotlySCL/main/docs/preview-nowplaying.png" alt="MotlySCL Immersive Now Playing and Queue" />
      </a>
    </td>
    <td width="33.3%" valign="top">
      <a href="https://github.com/motly-suana/MotlySCL#benchmarks--footprint">
        <img width="100%" src="https://raw.githubusercontent.com/motly-suana/MotlySCL/main/docs/preview-equalizer.png" alt="MotlySCL 10-Band RBJ Graphic Equalizer" />
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><b>Liquid Glass Library</b><br /><sub>Pure Rust OpenGL · Zero WebView2</sub></td>
    <td align="center"><b>Immersive Now Playing</b><br /><sub>Live backdrop · Up Next queue</sub></td>
    <td align="center"><b>10-Band RBJ Equalizer</b><br /><sub>Real-time DSP · Auto-Headroom</sub></td>
  </tr>
</table>

---

## Open Source

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/motly-suana/MotlySCL"><b>MotlySCL</b></a><br />
      <sub>Pure Native Rust SoundCloud client for Windows &amp; Linux · <a href="https://motlysuana.org">motlysuana.org</a></sub><br /><br />
      <img src="https://img.shields.io/static/v1?style=for-the-badge&label=focus&message=rust%20%7C%20egui%20%7C%20audio&labelColor=FF5C1A&color=111827" alt="focus rust egui audio" /><br />
      <img src="https://img.shields.io/github/stars/motly-suana/MotlySCL?style=flat-square&label=stars&color=f59e0b" alt="MotlySCL stars" />
      <img src="https://img.shields.io/github/v/release/motly-suana/MotlySCL?style=flat-square&label=release&color=FF5C1A" alt="MotlySCL release" />
      <img src="https://img.shields.io/github/license/motly-suana/MotlySCL?style=flat-square&color=5B62E8" alt="MotlySCL license" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/motly-suana/motly-auth-api"><b>motly-auth-api</b></a><br />
      <sub>Pure Go OAuth 2.1 (PKCE) & API gateway · <a href="https://motlysuana.org">motlysuana.org</a></sub><br /><br />
      <img src="https://img.shields.io/static/v1?style=for-the-badge&label=focus&message=go%20%7C%20oauth2%20%7C%20redis&labelColor=0ea5e9&color=111827" alt="focus go oauth2 redis" /><br />
      <img src="https://img.shields.io/github/stars/motly-suana/motly-auth-api?style=flat-square&label=stars&color=f59e0b" alt="motly-auth-api stars" />
      <img src="https://img.shields.io/static/v1?style=flat-square&label=runtime&message=Go%201.22%2B&color=0284c7" alt="Go 1.22+" />
      <img src="https://img.shields.io/github/license/motly-suana/motly-auth-api?style=flat-square&color=5B62E8" alt="motly-auth-api license" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/motly-suana/native-page-translator"><b>native-page-translator</b></a><br />
      <sub>Chrome MV3 streaming EN/VI translator, OCR & AI solver (v5.0)</sub><br /><br />
      <img src="https://img.shields.io/static/v1?style=for-the-badge&label=focus&message=mv3%20%7C%20streaming%20%7C%20multi-llm&labelColor=6366f1&color=111827" alt="focus mv3 streaming multi-llm" /><br />
      <img src="https://img.shields.io/github/stars/motly-suana/native-page-translator?style=flat-square&label=stars&color=f59e0b" alt="native-page-translator stars" />
      <img src="https://img.shields.io/static/v1?style=flat-square&label=platform&message=Chrome%20%7C%20Edge%20MV3&color=4f46e5" alt="Chrome Edge MV3" />
    </td>
    <td width="50%" valign="top">
      <a href="https://motlysuana.org"><b>motlysuana.org</b></a><br />
      <sub>Live OAuth gateway & showcase portal embedded in Go</sub><br /><br />
      <img src="https://img.shields.io/static/v1?style=for-the-badge&label=focus&message=live%20portal%20%7C%20pkce%20%7C%20edge&labelColor=10b981&color=111827" alt="focus live portal pkce edge" /><br />
      <img src="https://img.shields.io/static/v1?style=flat-square&label=web&message=Zero-Framework%20HTML&color=10b981" alt="Zero-Framework HTML" />
      <a href="https://www.opensourcealternatives.to"><img src="https://www.opensourcealternatives.to/badge-osa.svg" alt="As seen on Open Source Alternatives" height="20" /></a>
    </td>
  </tr>
</table>

---

## Stack & Craft

| Area | Architecture & Tooling |
|---|---|
| **Systems & Native UI** | `Rust` · `winit` · `glutin` · `egui` (`glow`) · `rodio` · `symphonia` · Win32 / SMTC |
| **Backend & Security** | `Go` (`net/http`) · OAuth 2.1 PKCE · AES-GCM · Upstash Redis · Docker / Fly.io |
| **Browser & AI Pipelines** | `JavaScript` / `TypeScript` · Chrome MV3 · Shadow DOM · Two-phase DOM · 16+ AI APIs |
| **Measured Footprint** | **2.0–8 MB** idle tray / **< 90 MB** open window (`35–85 MB` playback, `MotlySCL` vs ~300–500 MB Chromium wrappers) |
| **Engineering Gates** | `cargo clippy -- -D warnings` · `go test -race` · `GPL-3.0` + `MIT` attribution |

<br />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust,go,js,ts,html,css,docker,redis,linux,git&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=rust,go,js,ts,html,css,docker,redis,linux,git&theme=light" />
    <img src="https://skillicons.dev/icons?i=rust,go,js,ts,html,css,docker,redis,linux,git&theme=dark" alt="Tech stack: Rust, Go, JavaScript, TypeScript, HTML, CSS, Docker, Redis, Linux, Git" />
  </picture>
</p>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=motly-suana&theme=transparent&hide_border=true&ring=FF5C1A&fire=FF5C1A&currStreakLabel=FF5C1A&sideLabels=adbac7&dates=adbac7&currStreakNum=e6edf3&sideNums=e6edf3" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=motly-suana&theme=transparent&hide_border=true&ring=EA580C&fire=EA580C&currStreakLabel=EA580C&sideLabels=475569&dates=64748B&currStreakNum=0F172A&sideNums=0F172A" />
    <img src="https://streak-stats.demolab.com?user=motly-suana&theme=transparent&hide_border=true&ring=FF5C1A&fire=FF5C1A&currStreakLabel=FF5C1A&sideLabels=adbac7&dates=adbac7&currStreakNum=e6edf3&sideNums=e6edf3" alt="GitHub streak stats for motly-suana" height="165" />
  </picture>
</p>

---

<p align="center">
  <samp>
    <a href="https://motlysuana.org">Website</a> ·
    <a href="https://github.com/motly-suana/MotlySCL">MotlySCL</a> ·
    <a href="https://github.com/motly-suana/motly-auth-api">motly-auth-api</a> ·
    <a href="https://github.com/motly-suana/native-page-translator">native-page-translator</a>
  </samp>
  <br /><br />
  <img src="https://komarev.com/ghpvc/?username=motly-suana&style=flat-square&color=FF5C1A&label=profile+views" alt="Profile views" />
</p>
