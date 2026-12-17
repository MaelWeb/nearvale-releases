# Nearvale

English · [简体中文](README.zh-CN.md)

**Walk away. Your Mac locks itself.**

Nearvale is a macOS menu-bar app that locks your Mac when your Apple Watch moves away, and wakes the display when you come back. Nothing to install on the watch, no account, no analytics.

![An illustration of Nearvale: the watch walks away, the Mac locks, the watch returns and the screen wakes](https://nearvale.app/assets/demo-en.gif)

*An illustration of the flow, not a screen recording.*

## Get it

- **[Download the latest version](https://github.com/MaelWeb/nearvale-releases/releases/latest/download/Nearvale.dmg)** — a signed and notarized universal DMG for Apple Silicon and Intel. Requires macOS 14 or later.
- 14-day free trial in the app, no card needed. Then a yearly subscription or a lifetime license — current prices at [nearvale.app](https://nearvale.app/#pricing).
- [All versions and SHA-256 checksums](https://github.com/MaelWeb/nearvale-releases/releases)

## What it does

- **Locks when you leave, wakes when you return.** Uses the Bluetooth signal your Apple Watch already sends.
- **Calibrates to your desk.** A ten-second wizard sets the thresholds for your room, your Mac and your watch.
- **Learns from false locks.** Mark a lock as a mistake and the thresholds relax.
- **Gets out of your way.** Trusted places (by network or by a spot on the map), a pause while a call or presentation keeps the display awake, a backup device such as an iPhone for when the watch briefly drops out.
- **Local detection.** Your Mac processes the Bluetooth signal. Nearvale doesn’t collect usage analytics or send crash reports.

## Passwords and network use

By default, macOS handles unlocking. You don’t need to give Nearvale your Mac login password. If you enable “Managed password entry (high risk)” and save your password, Nearvale stores it in this Mac’s Keychain to type it for you. Nearvale doesn’t sync or upload it.

The 14-day in-app trial works offline. Manual update checks contact GitHub, opening the map loads tiles from Apple Maps, and license activation, validation and deactivation contact Dodo Payments.

## Learn more

- [How to lock your Mac automatically when you walk away with your Apple Watch](https://nearvale.app/lock-mac-with-apple-watch.html)
- [Nearvale vs ProximityLock vs Unlock](https://nearvale.app/compare.html)
- [Help guide](https://nearvale.app/help.html) · [Privacy policy](https://nearvale.app/privacy.html) · [Refund policy](https://nearvale.app/refund.html)

## Feedback and support

- **Found a problem?** [Open an issue](https://github.com/MaelWeb/nearvale-releases/issues) and attach the log exported from Settings → Diagnostics (it is redacted).
- **License or refund questions:** email support@nearvale.app. Please never post your license key in a public issue.

This repository hosts releases, the website and the issue tracker; the source code is not public. Use of Nearvale is governed by the [License Agreement](https://nearvale.app/terms.html). Apple, Mac and Apple Watch are trademarks of Apple Inc.; Nearvale is not affiliated with Apple.
