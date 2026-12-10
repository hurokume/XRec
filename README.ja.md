<div align="center">

<img src="app/src/main/ic_launcher-playstore.png" alt="XRec" width="128" />

# XRec

**日々の時間を記録し、使い方を見える化する Android タイムトラッカー**

[English](README.md) | **日本語**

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
  <img alt="Google Play で手に入れよう" src="https://play.google.com/intl/en_us/badges/static/images/badges/ja_badge_web_generic.png" height="80" />
</a>

</div>

---

## スクリーンショット

<p align="center">
  <img src="docs/screenshots/home.png" alt="ホーム" width="200" />
  <img src="docs/screenshots/timeline.png" alt="タイムライン" width="200" />
  <img src="docs/screenshots/analysis.png" alt="解析" width="200" />
  <img src="docs/screenshots/stats.png" alt="集計" width="200" />
</p>

## 特徴

- **ワンタップで計測** — タスクの再生ボタンで開始、停止ボタンで終了。タスクを切り替えると前の記録は自動で区切られます。
- **Project とタスクで整理** — 「学業 › 予習・復習」のように 2 階層で活動を管理。色や並び順は自由に変更できます。
- **テンプレート** — 中高生・大学生・法科大学院生・社会人・専業主婦向けのテンプレートから、すぐに使い始められます。
- **臨時タスク** — ホーム画面ウィジェットや通知のボタンから、アプリを開かずに「臨時」記録を開始。後から正しいタスクに振り分けられます。
- **履歴と記録編集** — タイムラインで記録を確認し、開始・終了時刻やタスクをまとめて修正できます。
- **解析** — 日・週・月・年・任意期間での集計、累積積み上げグラフ、24 時間ヒートマップ、移動平均を表示します。
- **週間レポート (PDF)** — 7 日間のタイムライン、Daily plan の達成度、解析結果を 1 つの PDF にまとめて共有できます。
- **データ管理** — 記録を TSV、タスク定義を JSON でエクスポート／インポート。
- **日本語・英語に対応**

## インストール

| 入手先 | 説明 |
| --- | --- |
| [Google Play](https://play.google.com/store/apps/details?id=io.github.hurokume.xrec) | 推奨。自動アップデートに対応 |
| [GitHub Releases](https://github.com/hurokume/XRec/releases/latest) | 署名済み APK (`XRec.apk`) を直接ダウンロード |

動作環境: Android 7.0 (API 24) 以上

## ビルド

```bash
git clone https://github.com/hurokume/XRec.git
cd XRec
./gradlew :app:assembleDebug
```

- JDK 21 / Android SDK (compileSdk 37) が必要です。
- Android Studio で開いてそのまま実行することもできます。

### 技術スタック

Kotlin · Jetpack Compose (Material 3) · Room · KSP · AppWidget · Foreground Service

## リリース (GitHub Actions)

`main` ブランチへの push で [`release.yml`](.github/workflows/release.yml) が実行され、署名済み APK を GitHub Release として公開します。
リポジトリの **Settings › Secrets and variables › Actions** に以下を登録してください。

| Secret | 内容 |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | キーストアファイルを Base64 エンコードした文字列 |
| `ANDROID_KEYSTORE_PASSWORD` | キーストアのパスワード |
| `ANDROID_KEY_ALIAS` | 署名鍵のエイリアス |
| `ANDROID_KEY_PASSWORD` | 署名鍵のパスワード |

キーストアの Base64 化 (PowerShell):

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("xrec-release.keystore")) | Set-Clipboard
```

`site/` 以下の変更は [`pages.yml`](.github/workflows/pages.yml) により GitHub Pages へデプロイされます。

## プライバシーポリシー

<https://hurokume.github.io/XRec/>

## ライセンス

[MIT License](LICENSE) © 2026 hurokume

<sub>Google Play および Google Play ロゴは Google LLC の商標です。</sub>
