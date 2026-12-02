# AppVol

[![Support my work on Ko-fi](https://img.shields.io/badge/%E2%99%A5_Support_my_work-Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/adelvo)

**Every macOS app its own volume, right in your menu bar. Free, no audio driver.**

<img src="assets/appvol.png" width="340" alt="AppVol panel with per-app sliders and level meters">

## Download

**[⬇ Latest release](../../releases/latest)** · [adelvo.io/appvol](https://adelvo.io/appvol/)

Signed & notarized. Requires macOS 14.2 or later, Apple Silicon or Intel. New versions install in-app.

## What it does

- **Per-app volume & mute:** a slider and mute for every app that's playing.
- **Real VU meters:** actual level metering per app and master.
- **No audio driver:** uses Apple's Core Audio process taps. Nothing to install into your system.
- **Output device switch:** pick speakers, AirPods or an interface right from the panel. AppVol follows when macOS switches by itself.
- **Hide what you don't need:** right-click to hide an app, a toggle brings it back.
- **Drag to reorder:** arrange apps in the order you like.
- **Remembers your settings:** a level reapplies automatically the next time the app plays.

## FAQ

**An app doesn't show up in AppVol?**

AppVol lists apps that are playing sound and are installed in the Applications folder (or ~/Applications). Apps started from Downloads or straight from an installer disk image are left out. Move the app into Applications and start it from there. iPhone and iPad apps from the App Store are recognized too (since 1.3.2). Web apps show up under their browser (Safari, Chrome …). Hidden an app by accident? The eye icon at the top shows hidden apps again.

**How do I quit or uninstall AppVol?**

Click the AppVol icon in the menu bar, then the power icon at the top right of the panel. To uninstall, quit AppVol and drag it from Applications to the Trash. AppVol installs no driver and no background service, so nothing else is left behind.

## Part of the free Adelvo audio toolkit

- [MixDesk X](https://github.com/adelvo-software/MixDeskX): software mixing desk and audio router
- [Volume Balance](https://adelvo.io/volume-balance/): browser extension that evens out loudness

Found a bug? Please open an [issue](../../issues).
