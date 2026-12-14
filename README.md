<p align="center">
  <img src="assets/logo.png" alt="KOR+ logo" width="240" />
</p>

<h1 align="center">KOR+</h1>
<p align="center"><strong>A cleaner sports viewing experience for Android.</strong></p>
<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-0.3.1-242424?style=flat-square" />
  <img alt="Platform" src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Status" src="https://img.shields.io/badge/status-Early%20Demo-orange?style=flat-square" />
</p>
<p align="center"><a href="../../releases">Releases</a> · <a href="../../issues">Report a bug</a> · <a href="#roadmap">Roadmap</a></p>

> **Early development preview:** KOR+ is an experimental personal project, not a finished streaming service. Features and compatibility may change.

## About KOR+

KOR+ is an Android sports media player project focused on a minimal black-and-white interface, straightforward event browsing and a comfortable viewing experience. Football and basketball are the first two categories.

## My story

Hey, I'm Reey, a young developer from Morocco. I enjoy football, technology and designing things that feel good to use.

I started KOR+ to explore how I could turn my own idea for a sports viewing app into a real Android application. I'm learning through AI-assisted development, testing on my phone, fixing bugs and improving the design one version at a time.

This is still a demo, not a commercial product. I wanted to share the progress, get constructive feedback and keep learning along the way.

## Features

| Feature | Status |
| :--- | :--- |
| Football and basketball navigation | Implemented |
| Event cards, team logos and kickoff times | Implemented; depends on metadata availability |
| Automatic catalog refresh | Implemented |
| Automatic source selection and saved quality preference | Implemented; depends on available sources |
| Native and embedded playback interfaces | Experimental |
| Fullscreen and landscape viewing | Implemented; device testing ongoing |
| Picture-in-picture | Experimental; video-only PiP not yet verified |
| Organized playback settings | Implemented |
| Live scores and match clock | In development |

## Screenshots

Screenshots of the event list, settings, player, landscape mode and picture-in-picture will be added with the public demo. See the Releases page for available preview assets.

## Download

**Version 0.3.1 — Developer Preview**

When the public demo APK is available:

1. Open the [Releases page](../../releases).
2. Download `KOR-Plus-0.3.1-demo.apk` from the release assets.
3. Install the APK on a compatible Android device. Review the Android installation prompt and only install builds you trust.
4. Open KOR+ and explore the demo.

The demo is intended for authorized test media only. It is not an official broadcaster or a subscription replacement.

## Tech stack

- Kotlin and Android SDK
- Jetpack Compose and Material Design 3
- AndroidX Media3 / ExoPlayer
- Android WebView

## Roadmap

- [x] Initial Android interface
- [x] Football and basketball navigation
- [x] KOR+ branding and refined event cards
- [x] Playback preferences and bottom controls
- [ ] Reliable scoreboard integration
- [ ] Verify video-only picture-in-picture
- [ ] Improve rotation and playback reliability
- [ ] Complete supported player controls
- [ ] Expand device testing

## Known limitations

- Event metadata, logos, qualities and source availability can vary.
- Scores and live match clocks are not yet reliable and may be hidden.
- Some controls are limited by the active playback engine.
- End-to-end live video/audio and video-only picture-in-picture were not fully verified for v0.3.1.

The local development report for v0.3.1 records 23 passing unit tests, two passing emulator tests and zero lint errors. These results do not establish compatibility with every device or stream.

## Feedback

Found a bug? Have a design suggestion? Open an [issue](../../issues) with your Android version, app version and steps to reproduce. Please remove private information from screenshots or logs.

## Content and project rights

KOR+ is an independent development project and does not own or host sports broadcasts. External media, logos and data remain subject to their respective rights and terms. The public demo is intended to use authorized media only. No affiliation with sports leagues or broadcasters is implied.

---
<p align="center">Made in Morocco 🇲🇦 · Built with curiosity, one update at a time.</p>
