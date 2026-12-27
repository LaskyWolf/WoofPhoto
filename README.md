<div align="center">

<img src=".github/assets/banner.svg" width="100%" alt="WoofPhoto: your Immich library, native on iPhone" />

[![iOS 26+](https://img.shields.io/badge/iOS-26%2B-black?logo=apple)](#install)
[![SwiftUI](https://img.shields.io/badge/Swift-SwiftUI-F05138?logo=swift&logoColor=white)](WoofPhoto)
[![Server: Immich](https://img.shields.io/badge/server-Immich-4250af)](https://immich.app)

**A native iPhone client for your Immich server.**
Browse, edit and back up your photos in an app that mixes Photos and WoofMusic.

</div>

> [!WARNING]
> **Early stage.** WoofPhoto is a personal project, provided as is, without any warranty. Expect bugs and missing features.

## Highlights

| | |
| --- | --- |
| 🖼️ **One library** | Photos on the server and on the iPhone share one grid, with a badge on items not backed up yet. |
| ✏️ **Full editor** | Sliders, filters, crop, markup, Clean Up and video trim. Edits save to the server and can be reverted. |
| 🔎 **Smart search** | Results appear as you type, with filters and text found by OCR. |
| ☁️ **Background backup** | Pick device albums, upload over Wi-Fi or cellular, then free up space. |
| 🧊 **Native iOS 26** | Zoom transitions, system menus and sheets. Hidden items stay behind Face ID. |

## Features

- **Library.** One grid for photos on the server and on the iPhone. Pinch for density, Years / Months / All, a scrubber by month, a badge on items not backed up yet.
- **Viewer.** Zoom transition from the grid, paging, pinch and double-tap zoom, video, Live Photos (touch and hold), Live Text, info panel with map and caption.
- **Editor.** Adjust sliders, Auto, filters, crop and straighten, markup, Clean Up, video trim, Live Photo key frame. Edits save to the server and can be reverted.
- **Collections.** Albums, shared albums, People, Pets, Places, Memories and memory movies, Trips, media types, Utilities (receipts, QR codes), Duplicates, Archive, Recently Deleted, Hidden behind Face ID.
- **Search.** Smart search as you type, suggestions, filters, text found by OCR.
- **Backup.** Choose device albums, upload in the background, Wi-Fi or cellular, free up space after upload.
- **Also.** Featured Photos widget, "Upload to Immich" share extension, offline viewing, OAuth sign-in.

## Install

You need iOS 26 or later.

**From the Flarestore source (easiest):** open https://woof-cloud.wolflasky.workers.dev/woofphoto on your iPhone and tap **Add to SideStore** or **Add to AltStore**, or add `https://woof-cloud.wolflasky.workers.dev/flarestore/source.json` as a source by hand. Install the app from there; updates arrive the same way.

**Or build your own:**

1. Open the **Actions** tab of this repository and run the **Native app** workflow.
2. Download the `WoofPhoto-native` artifact from the finished run. It holds `WoofPhoto.ipa` and expires after one day.
3. Sideload it with a tool that re-signs apps with your Apple ID, such as SideStore or AltStore. Keep the bundle ID `com.laskywolf.woofphoto`.

### Build on a Mac

You need Xcode 26 and [XcodeGen](https://github.com/yonaskolb/XcodeGen).

```bash
brew install xcodegen
xcodegen generate && open WoofPhoto.xcodeproj
```

`WoofPhoto.xcodeproj`, the Info.plist files and the entitlements files are generated from `project.yml`. Do not commit them.

## Tech stack

- Swift 5 mode, SwiftUI, Liquid Glass, iOS 26 deployment target.
- WidgetKit and a Share extension, linked to the app by an App Group.
- Vision, VisionKit, Core ML and PencilKit.
- XcodeGen for the project, GitHub Actions on `macos-26` for the build.
- A small hand-written client for the Immich API (`ImmichClient.swift`).

## Project structure

```
WoofPhoto/          the app: views, editor, backup, offline store
Shared/             code shared by the app and both extensions
WoofPhotoWidget/    Featured Photos widget
ShareExtension/     "Upload to Immich" share extension
project.yml         XcodeGen project definition
```

## My projects

| Project | What it is |
| --- | --- |
| [WoofMusic](https://github.com/LaskyWolf/WoofMusic) | YouTube Music client for iPhone |
| [WoofMusic Desktop](https://github.com/LaskyWolf/WoofMusicDesktop) | YouTube Music client for Linux and Windows, the companion of WoofMusic |
| [WoofPlay](https://github.com/LaskyWolf/WoofPlay) | Video player for iPhone: YouTube, Twitch, your own files and torrents |
| **WoofPhoto** (this one) | iPhone client for your Immich photo server |
| [Flarestore](https://github.com/LaskyWolf/flarestore) | SideStore and AltStore source that installs and updates the Woof apps |
| [HowlStore](https://github.com/LaskyWolf/howlstore) | Software store and system updater for Arch Linux, CachyOS, Fedora and Debian |
| [HowlPeek](https://github.com/LaskyWolf/howlpeek) | Quick file previews for KDE Plasma: select a file in Dolphin and press Space |
| [Yiff 'Em All](https://github.com/LaskyWolf/yiff-em-all) | Finds the pictures you saved on Telegram, Twitter and Bluesky on e621 and favorites them |
| [KDE Connect fork](https://github.com/LaskyWolf/kdeconnect-ios) | KDE Connect for iPhone, with media control, PC volume and screen lock |
| [Swiftgram fork](https://github.com/LaskyWolf/Telegram-iOS) | Unofficial Telegram client for iPhone, without ads and without Swiftgram's own server |
