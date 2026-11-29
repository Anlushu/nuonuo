# Nuonuo 🐾

**A cat that watches your AI agent work.**

A desktop pet for macOS and Windows that reacts to your AI coding agent — it thinks while the agent works, celebrates when a task lands, and sweats when something breaks. You can glance at the corner of the screen instead of staring at the terminal.

**Website: https://nuonuo.anlushu.asia** · [Download](https://nuonuo.anlushu.asia/download.html) · $3.90 one-time, 3-day free trial

![Nuonuo](docs/hero.png)

## What it does

| | |
|---|---|
| **9 expressions** | idle breathing, blink, happy wave, thinking, typing, celebrate, error, sleep, stretch |
| **16-direction gaze** | pupils follow your cursor across the screen |
| **3 idle animations** | walk around, roll over, shy away |
| **Agent aware** | reacts to Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Devin, Aider, Copilot |
| **Plugins** | 8 built in — pomodoro, reminders, sticky note, system stats, fortune cookie… |
| **6 coats** | Cream, Marmalade, Ink, Ash, Peach, Mist — or author your own atlas |

![Pets](docs/pets.png)

## Install

| Platform | Download |
|---|---|
| macOS (Apple Silicon) | [Nuonuo-1.0.0-mac-arm64.dmg](https://github.com/Anlushu/nuonuo/releases/latest) |
| macOS (Intel) | [Nuonuo-1.0.0-mac-x64.dmg](https://github.com/Anlushu/nuonuo/releases/latest) |
| Windows (x64) | [Nuonuo-1.0.0-win-x64-Setup.exe](https://github.com/Anlushu/nuonuo/releases/latest) |

The installer is free. Open it and either paste a license key or start a 3-day free trial.

> macOS may report the app as "damaged" on first launch because it is not notarized yet:
> `xattr -dr com.apple.quarantine /Applications/Nuonuo.app`
> Windows may show SmartScreen — click "More info → Run anyway".

![Download](docs/download.png)

## How the pet is drawn

Every animation is a sprite sheet stepped frame by frame in CSS — no video files:

- Atlas: `1536×2288`, 8 columns × 11 rows, 192×208 cells
- Rows 0–8 = the nine reaction states, rows 9–10 = 16 gaze directions
- Idle activities (`walk`, `roll`, `shy`) ship as separate 8-frame WebP strips
- Plugins are sandboxed JavaScript with a small SDK

## Pricing

$3.90 one-time, perpetual license, up to 3 devices. No subscription. 14-day refund policy.

- [Terms](https://nuonuo.anlushu.asia/terms.html) · [Privacy](https://nuonuo.anlushu.asia/privacy.html) · [Refund](https://nuonuo.anlushu.asia/refund.html)
- Support: support@anlushu.asia

## License

The application binaries in Releases are proprietary software sold under the terms above.
This repository hosts releases and documentation only.
