# Lucid

Lucid is a script runner for Roblox with a workspace editor, a moderated script library and native builds
for Windows, macOS, Android and iOS. It keeps its footprint small, starts warm and updates in the
background so the attach keeps working after a client refresh.

**Website:** [lucidexecutor.app](https://lucidexecutor.app/)

## Contents

- **Four native builds** - signed desktop apps for Windows and macOS, an APK for Android, a signed IPA for
  iOS. Each build is written for its platform rather than wrapped around a webview.
- **Side-channel runtime** - the runtime runs alongside the game rather than inside it, which keeps crashes
  contained.
- **Curated library** - a moderated catalogue of community scripts with author tags, version history and a
  last-tested date on every entry.
- **Workspace editor** - tabs, find and replace, bracket matching and a project-wide search.
- **Silent patching** - patches download during idle time and apply on the next launch.

## Platforms

| Platform | Build | Install |
| --- | --- | --- |
| Windows | Signed installer | Run the installer, open a game, press Link |
| macOS | Signed installer | Open the app, open a game, press Link |
| Android | APK | Sideload, open a game, press Link |
| iOS | Signed IPA | Re-sign with AltStore or SideStore, install, press Link |

## Requirements

| Component | Requirement |
| --- | --- |
| Operating system | Windows 10/11 (64-bit), macOS, Android 9.0+, iOS 15+ |
| Roblox app | Latest version |

## FAQ

### Which platforms does Lucid run on?

Windows, macOS, Android and iOS, each with a native build.

### How often is Lucid updated?

Hotfixes usually land within hours of a Roblox client change, and feature releases every three to four
weeks. Everything flows through the silent updater.

### Can I load my own scripts?

Yes - paste code into the editor, drag `.lua` files in, or point Lucid at a local folder. Tabs persist
between sessions.

### Where can I find Lucid?

The official site is [lucidexecutor.app](https://lucidexecutor.app/).

## Links

- **Website:** [lucidexecutor.app](https://lucidexecutor.app/)
