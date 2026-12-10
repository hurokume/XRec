<div align="center">

<img src="app/src/main/ic_launcher-playstore.png" alt="XRec" width="128" />

# XRec

**An Android time tracker that records your day and shows where your time goes**

**English** | [日本語](README.ja.md)

[![Google Play](https://img.shields.io/badge/Google_Play-XRec-414141?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=io.github.hurokume.xrec)
[![Play Store Downloads](https://playbadges.pavi2410.com/badge/downloads?id=io.github.hurokume.xrec)](https://play.google.com/store/apps/details?id=io.github.hurokume.xrec)
[![Play Store Rating](https://playbadges.pavi2410.com/badge/ratings?id=io.github.hurokume.xrec)](https://play.google.com/store/apps/details?id=io.github.hurokume.xrec)
<br />
[![GitHub Release](https://img.shields.io/github/v/release/hurokume/XRec?logo=github)](https://github.com/hurokume/XRec/releases/latest)
[![GitHub Downloads](https://img.shields.io/github/downloads/hurokume/XRec/total?logo=github&label=APK%20downloads)](https://github.com/hurokume/XRec/releases)
[![Publish APK release](https://github.com/hurokume/XRec/actions/workflows/release.yml/badge.svg)](https://github.com/hurokume/XRec/actions/workflows/release.yml)
<br />
![Min SDK](https://img.shields.io/badge/minSdk-24-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack_Compose-7F52FF?logo=kotlin&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<a href="https://play.google.com/store/apps/details?id=io.github.hurokume.xrec">
  <img alt="Get it on Google Play" src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" height="80" />
</a>

</div>

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/home.png" alt="Home" width="200" />
  <img src="docs/screenshots/timeline.png" alt="Timeline" width="200" />
  <img src="docs/screenshots/analysis.png" alt="Analysis" width="200" />
  <img src="docs/screenshots/stats.png" alt="Totals" width="200" />
</p>

## Features

- **One-tap tracking**: Tap a task's play button to start and the stop button to finish. When you switch tasks, XRec ends the previous record for you.
- **Projects and tasks**: Group your activities in two levels, such as "Study › Review". You choose the colors and order.
- **Templates**: Start right away with ready-made setups for secondary school students, undergraduates, law school students, working adults and homemakers.
- **Temporary task**: Start a "Temporary" record from a home-screen widget or the notification without opening the app, then assign it to the right task later.
- **History and record editing**: Review records on a timeline and change start/end times or tasks, one record or many at once.
- **Analysis**: View totals by day, week, month, year or a custom period, with cumulative stacked charts, a 24-hour heatmap and moving averages.
- **Weekly report (PDF)**: Combine a 7-day timeline, your Daily plan progress and analysis into one PDF you can share.
- **Data management**: Export and import records as TSV and task definitions as JSON.
- **English and Japanese**

## Installation

| Source | Notes |
| --- | --- |
| [Google Play](https://play.google.com/store/apps/details?id=io.github.hurokume.xrec) | Recommended; updates automatically |
| [GitHub Releases](https://github.com/hurokume/XRec/releases/latest) | Download the signed APK (`XRec.apk`) directly |

Requires Android 7.0 (API 24) or later.

## Building

```bash
git clone https://github.com/hurokume/XRec.git
cd XRec
./gradlew :app:assembleDebug
```

- You need JDK 21 and the Android SDK (compileSdk 37).
- You can also open the project in Android Studio and run it there.

### Tech stack

Kotlin · Jetpack Compose (Material 3) · Room · KSP · AppWidget · Foreground Service

## Releases (GitHub Actions)

Each push to `main` runs [`release.yml`](.github/workflows/release.yml), which publishes a signed APK as a GitHub Release.
Add these secrets under **Settings › Secrets and variables › Actions**:

| Secret | Value |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | The keystore file, Base64-encoded |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password |
| `ANDROID_KEY_ALIAS` | Signing key alias |
| `ANDROID_KEY_PASSWORD` | Signing key password |

To Base64-encode the keystore in PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("xrec-release.keystore")) | Set-Clipboard
```

When files under `site/` change, [`pages.yml`](.github/workflows/pages.yml) deploys them to GitHub Pages.

## Privacy policy

<https://hurokume.github.io/XRec/>

## License

[MIT License](LICENSE) © 2026 hurokume

<sub>Google Play and the Google Play logo are trademarks of Google LLC.</sub>
