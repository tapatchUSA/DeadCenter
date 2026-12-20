<p align="center"><img src="deadcenter-icon.png" width="112" alt="DeadCenter icon"></p>
<h1 align="center">DeadCenter</h1>
<p align="center"><b>A custom crosshair over any game.</b></p>
<p align="center">Crosshair Overlay · Windows 10/11 · x64 · ~4 MB · Free for personal use</p>
<p align="center"><a href="https://github.com/tapatchUSA/DeadCenter/releases/latest"><b>⬇ Download DeadCenter 1.0.1</b></a> &nbsp;·&nbsp; <a href="https://tapatch.com/tools/deadcenter/">tapatch.com/tools/deadcenter</a></p>

<p align="center">
<img src="screenshots/deadcenter-v1.0.0-shapes.png" alt="DeadCenter — Pick a shape, color and size"><br>
<img src="screenshots/deadcenter-v1.0.0-draw.png" alt="DeadCenter — Draw your own crosshair pixel by pixel" width="49%"> <img src="screenshots/deadcenter-v1.0.0-emoji.png" alt="DeadCenter — An emoji in the middle" width="49%"><br>
<img src="screenshots/deadcenter-v1.0.0-settings.png" alt="DeadCenter — Settings: themes, hotkey, hidden from streams" width="49%"> <img src="screenshots/deadcenter-v1.0.0-background.png" alt="DeadCenter — A background picture behind the window" width="49%">
</p>

> Some games hide the crosshair, some make it hard to see, and some never had one. DeadCenter gives you your own, the same in every game.

## What it does

DeadCenter draws a crosshair in the exact middle of your screen, on top of any game. Pick one of 14 shapes and set its size, gap, thickness, color, opacity and outline, or draw your own pixel by pixel with mirror, fill and undo. Put a dot, any emoji or your own picture in the middle. Save the looks you like and switch between them with one click. Ctrl+Shift+X shows or hides it in game, and it can stay out of OBS, Discord, screenshots and clips while you still see it. It's a see-through window on top of the screen: it never touches the game (no injection, no hooks, no memory reads), and it never goes online.

[![Watch on YouTube](https://img.youtube.com/vi/QKZxtvV3X6U/hqdefault.jpg)](https://www.youtube.com/watch?v=QKZxtvV3X6U)

## Features

Pick a shape or draw your own, put an emoji or picture in the middle, and switch looks with one click.

**🎯 Exactly in the middle**  
The crosshair lands on the true center pixel of your screen at any resolution and display scaling. Pick the monitor, and nudge it a pixel at a time if a game's own center is off.

**✏️ Draw your own**  
Draw a crosshair pixel by pixel on a grid, with mirroring (left-right, up-down or all 4 sides), fill, an eyedropper and undo. Or start from any of the 14 shapes and change it.

**💀 Emoji or a picture in the middle**  
Put a dot, any emoji or letter, or your own picture (PNG, JPG, GIF, BMP, WebP or ICO) in the middle, and cut it into a circle if you like.

**⭐ Your crosshairs, one click away**  
Save up to 40 looks and switch between them with one click. Ctrl+Shift+X shows or hides the crosshair in game, or pick any hotkey you like.

**🎥 Hidden from streams**  
One switch keeps the crosshair out of OBS, Discord, screenshots and clips, while you still see it on your screen.

**🛡️ Never touches the game**  
DeadCenter is a see-through window that clicks pass through. It never injects into a game, hooks it or reads its memory, and nothing goes online.

**🎨 Themes and backgrounds**  
5 themes or your own colors, any picture or GIF as the window's background, and 10 languages.

## Limitations

- Windows 10/11 only. The crosshair shows over games in windowed or borderless mode and over most fullscreen games; if a fullscreen game hides it, set the game to borderless or windowed fullscreen. Some tournaments and leagues don't allow crosshair overlays, so check their rules.

## What's new in 1.0.1

- Same font and text sizes as the other TAPATCH apps
- New UI size in Settings → Size and window: text, buttons and panels get bigger or smaller together (60–200%). Ctrl + and Ctrl − work too, Ctrl 0 goes back to 100%
- The window opens where you left it, on the same screen and at the same size. Or pick Full screen under When the window opens

Release notes for every version are on the [Releases](https://github.com/tapatchUSA/DeadCenter/releases) page and in [release-notes/](release-notes/).

## Install

1. Download **DeadCenter-Setup-1.0.1.exe** from the [latest release](https://github.com/tapatchUSA/DeadCenter/releases/latest) or from [tapatch.com](https://tapatch.com/tools/deadcenter/).
2. Run it. The installer and the app come in 10 languages.
3. Accept the Terms of Service on first launch.

Windows may show a SmartScreen warning for new downloads. Click **More info → Run anyway**.

Or with [Scoop](https://scoop.sh):

```powershell
scoop bucket add tapatch https://github.com/tapatchUSA/packages
scoop install tapatch/deadcenter
```

## All versions

| Version | Released | Installer | VirusTotal | SHA-256 |
|---|---|---|---|---|
| [1.0.1](https://github.com/tapatchUSA/DeadCenter/releases/tag/v1.0.1) | 2026-11-27 | [DeadCenter-Setup-1.0.1.exe](https://github.com/tapatchUSA/DeadCenter/releases/download/v1.0.1/DeadCenter-Setup-1.0.1.exe) | [1 / 68](https://www.virustotal.com/gui/file/58a911ba139b624ca9e9a921d17f0976174da094306430dea033cded4c7703ca/detection) | `58a911ba139b624c…` |
| [1.0.0](https://github.com/tapatchUSA/DeadCenter/releases/tag/v1.0.0) | 2026-11-17 | [DeadCenter-Setup-1.0.0.exe](https://github.com/tapatchUSA/DeadCenter/releases/download/v1.0.0/DeadCenter-Setup-1.0.0.exe) | [2 / 71](https://www.virustotal.com/gui/file/4dbfbcaf296d95af5d3e7e3d847bfd64d66ba7f28d73d7243e76e6ea8c8ebade/detection) | `4dbfbcaf296d95af…` |

## Security

Every installer is scanned on VirusTotal before release. DeadCenter 1.0.1: **1 / 68** engines flag it · [view report](https://www.virustotal.com/gui/file/58a911ba139b624ca9e9a921d17f0976174da094306430dea033cded4c7703ca/detection)

**SHA-256**
```
58a911ba139b624ca9e9a921d17f0976174da094306430dea033cded4c7703ca
```

## Built with

Rust · egui · Win32 layered windows · Direct2D

## License

Free for personal use. Business or commercial use needs a separate commercial license, which can't be bought online yet: email support@tapatch.com. Full terms: [tapatch.com/terms/software](https://tapatch.com/terms/software/). Summary: [LICENSE](LICENSE).

This repository holds the official installers and release notes.

---

**[tapatch.com](https://tapatch.com)**: small tools, serious quality. Built solo, shipped with care.
