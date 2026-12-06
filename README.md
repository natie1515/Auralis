<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/Auralis-github-banner-light.webp?v=galaxy-s25-ultra-20261102">
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/Auralis-github-banner.webp?v=galaxy-s25-ultra-20261102">
  <img src="docs/assets/Auralis-github-banner.webp?v=galaxy-s25-ultra-20261102" alt="Auralis" width="100%">
</picture>

# Auralis

**A music player for Android, Windows and Linux that plays what you stream and what you already own.**

Play streamed tracks and local files from one library, with offline downloads and synced lyrics. You don't need a Auralis account, and there are no ads or telemetry.

<a href="LICENSE"><picture><source media="(prefers-color-scheme: light) and (max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: light)" srcset="docs/assets/Auralis-license-mobile-light.svg?v=m3-mobile-compact-2"><source media="(max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse)" srcset="docs/assets/Auralis-license-mobile.svg?v=m3-mobile-compact-2"><source media="(prefers-color-scheme: light)" srcset="docs/assets/Auralis-license-light.svg?v=m3-expressive-4"><img src="docs/assets/Auralis-license.svg?v=m3-expressive-4" alt="GPL-3.0 License"></picture></a>&nbsp;
  <a href="https://Auralis.dpdns.org/docs/"><picture><source media="(prefers-color-scheme: light) and (max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: light)" srcset="docs/assets/Auralis-wiki-mobile-light.svg?v=m3-mobile-compact-2"><source media="(max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse)" srcset="docs/assets/Auralis-wiki-mobile.svg?v=m3-mobile-compact-2"><source media="(prefers-color-scheme: light)" srcset="docs/assets/Auralis-wiki-light.svg?v=m3-expressive-4"><img src="docs/assets/Auralis-wiki.svg?v=m3-expressive-4" alt="Auralis Documentation"></picture></a>
</p>

<p align="center">
  <a href="https://trendshift.io/repositories/204798?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-204798"><img src="https://trendshift.io/api/badge/trendshift/repositories/204798/daily?language=Kotlin" alt="Auralis daily Kotlin trending ranking on Trendshift" width="225" height="50"/></a>
  <a href="https://trendshift.io/repositories/204798?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-204798"><img src="https://trendshift.io/api/badge/repositories/204798" alt="Auralis repository on Trendshift" width="225" height="50"/></a>
</p>

</div>

---


## Why Auralis?

I started Auralis because I wanted a music player I enjoy opening every day on my phone and my PC. It needed fast playback and layouts I could customize to my taste, without lock-in around my files or my listening data.

Sound quality has been a priority since the start. Auralis can match tracks to **320 kbps** audio on JioSaavn and play optional **lossless FLAC** on Android and Desktop after checking the track details and audio quality. If no match passes the check, playback falls back to the standard source while your queue, synced lyrics and history stay tied to the original track.

Offline downloads save to your storage as **standard audio files** with embedded metadata, cover art and lyrics, so any other player can read them too. Your playlists, favorites, Queue Spaces and listening statistics stay in a local database on your device instead of a Auralis server, and **Auralis Vault** backs everything up into one local file you can restore on Android or Desktop.

YouTube Music sign-in is optional. Connecting your account gives you personal mixes and **bidirectional playlist synchronization**, and if you sign out later, your imported music stays on your device. On Android, you can also import playlists from Spotify, Apple Music, Deezer or local files.

I built Auralis natively in **Kotlin** and **Compose Multiplatform** for Android, Windows and Linux. You can customize almost every part of the player, with ten extra Android skins, nine Player Deck styles, a 10-band or parametric EQ with AutoEQ headphone profiles and Studios for the theme, mini player, navigation bar and widgets.

I develop Auralis independently alongside contributors who translate the app into **47 languages**, report bugs, test builds and suggest ideas. There's always something left to refine or build next, and that's what keeps me working on it every day.

---

## Auralis

<div align="center">
  <img src="docs/assets/auralis-icon.webp" alt="Auralis music player icon" width="220" />
  <p><strong>Auralis — música do seu jeito.</strong></p>
</div>


## Features

### Playback & audio

- Optional 320 kbps track matching and **lossless FLAC** streaming
- Native playback with Media3 and ExoPlayer on Android and libVLC on Windows and Linux
- Gapless playback, crossfade, **AutoMix** transitions, pitch and speed control and A-B section loop
- 10-band graphic and parametric EQ with **AutoEQ** headphone profiles and curve import or export
- ReplayGain, per-output audio latency offset and beat-synced FFT visualizer
- Google Cast, Xiaomi Mi Play output switching, sleep timer and Gentle Wake alarms

### Library & offline

- Local files and streamed tracks in the same playlists, favorites, history and **Queue Spaces**
- Optional YouTube Music sign-in with personal mixes and two-way playlist sync
- Playlist import from Spotify, Apple Music, Deezer and local files, plus file export
- Offline downloads saved as audio files with embedded cover art, tags and lyrics
- **Auralis Vault** local backups and restores for playlists, favorites, history and settings

### Lyrics & discovery

- Word-by-word BetterLyrics TTML and LRCLIB synced lyrics with tap-to-seek, romanization, custom LRC and Story cards
- Audio and video switching with subtitles, SponsorBlock, DeArrow, motion artwork and Ambient mode
- Personalized Home, Mix Lab mixes, Swipe Samples, genres, Top 100 and city charts
- Live radio, podcasts and in-app music news
- Track credits, artist bios and song recognition from the microphone or device audio

### Design & customization

- Ten extra skins, wallpaper Dynamic color and glass blur back to Android 8
- Nine **Player Deck** styles including the interactive Turntable platter, with cover art framed around faces
- **Studios** to customize themes, mini player, navigation bar and widgets

### System & integrations

- **Unison** shared listening over local Wi-Fi
- On-device listening stats and **Rewind** recaps, with optional Last.fm and ListenBrainz scrobbling
- Android Auto, home screen widgets, Quick Settings tile, HyperOS 3 Super Island lyrics and OriginOS Atomic Island
- Desktop always-on-top mini player, `Auralis://` deep links, global media keys and MPRIS
- In-app updates on Android GitHub builds and SHA-256 verified updates on Windows

## Translations

Contributors have translated Auralis into **47 languages** across Android, Windows and Linux. If you spot a mistranslation or want to help with your language, you can edit translations in your browser without any Git setup.

<div align="center">
  <a href="https://hosted.weblate.org/projects/Auralis/android/"><picture>
    <source media="(max-width: 640px) and (prefers-color-scheme: light), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: light)" srcset="docs/assets/Auralis-translations-chart-mobile-light.svg?v=1">
    <source media="(max-width: 640px) and (prefers-color-scheme: dark), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: dark)" srcset="docs/assets/Auralis-translations-chart-mobile.svg?v=1">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/Auralis-translations-chart-light.svg?v=1">
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/Auralis-translations-chart.svg?v=1">
    <img src="docs/assets/Auralis-translations-chart.svg?v=1" alt="Auralis localized strings by feature across 47 languages" width="900">
  </picture></a>
</div>

<p align="center">
  <a href="https://hosted.weblate.org/projects/Auralis/android/"><picture><source media="(prefers-color-scheme: light) and (max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: light)" srcset="docs/assets/Auralis-weblate-mobile-light.svg?v=m3-sky-1"><source media="(max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse)" srcset="docs/assets/Auralis-weblate-mobile.svg?v=m3-sky-1"><source media="(prefers-color-scheme: light)" srcset="docs/assets/Auralis-weblate-light.svg?v=m3-sky-1"><img src="docs/assets/Auralis-weblate.svg?v=m3-sky-1" alt="Help translate Auralis on Weblate"></picture></a>
</p>

## Contributing

Contributions are always welcome, whether you want to report a bug, translate the app, fix something small or work on a feature. Check the [contributing guide](.github/CONTRIBUTING.md) before sending a pull request, and if you're planning a larger or architectural change, open an [issue](https://github.com/natie1515/Auralis-deepsound/issues) first so we can talk it through together. For ideas and questions, use [GitHub Discussions](https://github.com/natie1515/Auralis-deepsound/discussions), and report security vulnerabilities privately through the [security policy](.github/SECURITY.md).

The Android app in `app/` requires JDK 17, and the Desktop app in `desktop/` requires JDK 21. See [desktop/README.md](desktop/README.md) for desktop setup and packaging, [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for codebase structure and the [project documentation](https://Auralis.dpdns.org/docs/) for developer guides.

```bash
./gradlew :app:assembleDebug
```

## Author & credits

<div align="center">

<p>
  <a href="https://luc4n3x.pages.dev/"><picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: light), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: light)" srcset="docs/assets/Auralis-studio-author-mobile-light.webp?v=1">
    <source media="(max-width: 600px) and (prefers-color-scheme: dark), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: dark)" srcset="docs/assets/Auralis-studio-author-mobile.webp?v=1">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/Auralis-studio-author-light.webp?v=1">
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/Auralis-studio-author.webp?v=1">
    <img src="docs/assets/Auralis-studio-author.webp?v=1" width="660" alt="Miwa, creator and maintainer of Auralis">
  </picture></a>
</p>

<p align="center">
  <a href="https://github.com/Miwa"><picture><source media="(prefers-color-scheme: light) and (max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: light)" srcset="docs/assets/Auralis-author-github-mobile-light.svg?v=m3-sky-1"><source media="(max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse)" srcset="docs/assets/Auralis-author-github-mobile.svg?v=m3-sky-1"><source media="(prefers-color-scheme: light)" srcset="docs/assets/Auralis-author-github-light.svg?v=m3-sky-1"><img src="docs/assets/Auralis-author-github.svg?v=m3-sky-1" alt="Miwa on GitHub"></picture></a><a href="https://luc4n3x.pages.dev/"><picture><source media="(prefers-color-scheme: light) and (max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse) and (prefers-color-scheme: light)" srcset="docs/assets/Auralis-author-website-mobile-light.svg?v=m3-sky-1"><source media="(max-width: 600px), (max-width: 1100px) and (hover: none) and (pointer: coarse)" srcset="docs/assets/Auralis-author-website-mobile.svg?v=m3-sky-1"><source media="(prefers-color-scheme: light)" srcset="docs/assets/Auralis-author-website-light.svg?v=m3-sky-1"><img src="docs/assets/Auralis-author-website.svg?v=m3-sky-1" alt="Miwa Website"></picture></a>
</p>

</div>

### Open-source projects

- [PipePipeExtractor](https://github.com/InfinityLoop1308/PipePipeExtractor) and [NewPipeExtractor](https://github.com/TeamNewPipe/NewPipeExtractor) form the base of AuralisExtractor.
- [zemer-cipher](https://github.com/ZemerTeam/zemer-cipher) handles YouTube cipher deobfuscation and PoToken generation, with [faraday](https://github.com/MetrolistGroup/faraday) as a fallback config source.
- [Metrolist](https://github.com/MetrolistGroup/Metrolist) was a reference for renderer recovery and TTML lyrics parsing.
- [BitChord](https://github.com/kushagrasinghx/BitChord) inspired AutoMix. I wrote Auralis's mix engine myself, using [Beat This!](https://github.com/CPJKU/beat_this) to find beats and downbeats and [ONNX Runtime](https://github.com/microsoft/onnxruntime) to run that model on the device.
- [LRCLIB](https://lrclib.net/) provides line-synced lyrics, and [BetterLyrics](https://github.com/boidushya/better-lyrics) provides word-by-word TTML lyrics.
- [SponsorBlock](https://github.com/ajayyy/SponsorBlock) and [DeArrow](https://dearrow.ajay.app/) power segment skipping and community video titles.
- [AutoEq](https://github.com/jaakkopasanen/AutoEq) publishes the headphone measurements behind the AutoEQ preset catalog.
- [ByeDPI](https://github.com/hufrea/byedpi) and its Android wrapper [ByeDPIAndroid](https://github.com/dovecoteescapee/ByeDPIAndroid) run the optional local YouTube compatibility mode.

<details>
<summary>Press & project badges</summary>

<p align="center">
  <a href="https://www.codefactor.io/repository/github/luc4n3x/Auralis-deepsound"><img src="https://www.codefactor.io/repository/github/luc4n3x/Auralis-deepsound/badge" alt="CodeFactor"></a>
  &nbsp;
  <a href="https://www.bestpractices.dev/projects/14606"><img src="https://www.bestpractices.dev/projects/14606/badge" alt="OpenSSF Best Practices"></a>
  &nbsp;
  <a href="https://api.reuse.software/info/github.com/Miwa/Auralis-deepsound"><img src="https://api.reuse.software/badge/github.com/Miwa/Auralis-deepsound" alt="REUSE compliant"></a>
  &nbsp;
  <a href="https://www.saashub.com/Auralis-deepsound?utm_source=badge&utm_campaign=badge&utm_content=Auralis-deepsound&badge_variant=color&badge_kind=approved"><img src="https://cdn-b.saashub.com/img/badges/approved-color.png?v=1" alt="Auralis Deepsound approved on SaaSHub" height="20"></a>
</p>

<p align="center">
  <a href="https://mailchi.mp/kotlinweekly/kotlin-weekly-530">Kotlin Weekly</a> &nbsp;•&nbsp;
  <a href="https://techno360.in/Auralis-review/">Techno360</a> &nbsp;•&nbsp;
  <a href="https://australiabyaussie.com/Auralis-open-source-music-player-gains-kotlin-spotlight/">Australia By Aussie</a> &nbsp;•&nbsp;
  <a href="https://www.oschina.net/news/502584">OSCHINA 开源中国</a> &nbsp;•&nbsp;
  <a href="https://blog.csdn.net/techforward/article/details/165886477">CSDN</a> &nbsp;•&nbsp;
  <a href="https://www.securitylab.ru/blog/personal/SimlpeHacker/362601.php">SecurityLab.ru</a>
  <br>
  <a href="https://www.geekparadize.fr/articles/Auralis-lecteur-musical-open-source-android-windows">GeekParadize</a> &nbsp;•&nbsp;
  <a href="https://www.opensalerno.it/Auralis-musica-libera-da-account-pubblicita-e-tracciamento-un-nuovo-player-open-source-android-e">OpenSalerno</a> &nbsp;•&nbsp;
  <a href="https://techolay.net/Auralis-android-ve-windows-icin-acik-kaynak-muzik-oynaticisi/">Techolay</a> &nbsp;•&nbsp;
  <a href="https://hysenlabs.com/en/projects/luc4n3x-Auralis-deepsound">Hysen Labs</a> &nbsp;•&nbsp;
  <a href="https://www.pitchhut.com/project/Auralis-music-player">PitchHut</a> &nbsp;•&nbsp;
  <a href="https://techie.lk/Auralis-youtube-music-minus-the-price-tag/">Techie.lk</a>
</p>

</details>

---

## Legal

I built Auralis as independent software that runs on your device. I don't operate a music-hosting service, and Auralis isn't affiliated with or endorsed by third-party providers, which can change, limit or block access at any time. Third-party artwork, visuals and editorial content come from external sources, not from a catalog hosted by me, and all rights remain with the respective rights holders. Something being publicly accessible doesn't give you permission to copy, reuse or redistribute it.

Streaming, downloading, conversion, export and caching don't give you rights to someone else's content. You need permission or another lawful basis, such as an applicable copyright exception, and personal or non-commercial use alone doesn't make a stream or download lawful. Follow the law and each service's terms, and support artists through licensed services, purchases or other official channels.

I don't host FLAC files or run the independent third-party websites that supply them, and I don't control their availability or access rules. Finding a stream or account credentials online doesn't establish permission to use them. FLAC integrations and experimental network tools don't authorize access to someone else's account, paid features or restricted content, or unlawful circumvention of technological protection measures, and the network tools may not restore access. Service terms, account restrictions and network rules still apply. See [Third-party services and rights](docs/legal/LEGAL.md#3-third-party-services-and-rights) and [Technical compatibility](docs/legal/LEGAL.md#6-technical-compatibility-routing-and-regional-restrictions).

Auralis requires no account and has no ads or telemetry, though online features contact third-party services under their own privacy policies and optional Last.fm or ListenBrainz scrobbling sends listening activity to those services. I release Auralis under the [GNU GPL v3.0](LICENSE), "as is" and without warranty, to the extent permitted by law. The GPL covers the licensed code, not third-party content, trademarks or services, and these notices don't restrict your GPL rights. The full [Legal Notice](docs/legal/LEGAL.md), including [Warranty and liability](docs/legal/LEGAL.md#9-warranty-and-liability), applies alongside this README and doesn't remove legal obligations or liability for maintainers, distributors or users. Open-source status or research purposes alone don't make an integration or its use lawful.

If you hold rights to material distributed in Auralis or this repository and have a concern, contact me through the [repository's official GitHub channels](docs/legal/LEGAL.md#11-rights-holder-concerns). For media hosted by another service, contact that provider or the relevant rights holder. Don't post credentials or other secrets publicly, and report vulnerabilities through the [private security reporting process](.github/SECURITY.md).

---

<p align="center">
  <sub>© 2026 <a href="https://luc4n3x.pages.dev/">Miwa</a> &nbsp;·&nbsp; <a href="LICENSE">GNU GPL v3.0</a> &nbsp;·&nbsp; <a href="https://Auralis.dpdns.org/docs/">Documentation</a> &nbsp;·&nbsp; <a href="">Releases</a></sub>
</p>
