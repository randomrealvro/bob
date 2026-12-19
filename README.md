# BOB — Bot Operations Buddy 🦾

A Tony Stark-style holographic assistant for macOS. Blue JARVIS dashboard, a notch at the top of your screen that expands when you hover it, voice and text ask, screen view, and a task queue your AI can actually run for you.

> "BOB at your service."

![BOB installer](dmg-installer-preview.png)

## Download

Grab the latest release for your Mac:

| Your Mac | File |
| --- | --- |
| Apple Silicon (M1 / M2 / M3 / M4) | `BOB-arm64.dmg` |
| Intel | `BOB-x64.dmg` |

Not sure which? Apple menu → **About This Mac** — "Chip: Apple M…" means arm64, "Processor: Intel…" means x64.

## Install (2 minutes)

1. Open the `.dmg` and drag **BOB.app** onto the **Applications** shortcut.
2. First launch only: **right-click BOB → Open → Open**. BOB is home-built, not from the App Store, so macOS double-checks once. If it still refuses: System Settings → Privacy & Security → **Open Anyway**.
3. BOB greets you out loud. The 🔊 button mutes him.

## What BOB does

- **Holographic dashboard** — deep-navy Stark HUD with a spinning arc-reactor core, live clock, and Queued / Doing / Done / Urgent readouts.
- **The notch** — a black cut at the top centre of your screen. Hover it and it expands into a mini panel with queue counts, your next urgent task, and quick actions. Move away and it tucks back in.
- **Ask BOB** — type or talk. "What's queued?", "add task: renew Bot-Hosting urgent", "screenshot" — he answers on screen and speaks back.
- **Global keybinds** — **⌥T** jumps into the Ask BOB box from any app, **⌥V** starts voice ask. Both are settable in BOB's Keybinds panel (tap Set, press your combo; clashes swap automatically).
- **Show my screen** — captures your screen into BOB so your AI can see what you're looking at.
- **Task queue** — queue jobs by category (Bot / Video / Mac / School / Other), flag the urgent ones 🔥, and run them with your AI.

Everything BOB keeps lives in `~/Documents/BOB/` — `bob-queue.json`, `bob-settings.json`, screenshots, and voice notes.

## Permissions

BOB only asks when you use the feature:

- **Screen Recording** — for "Show my screen" (System Settings → Privacy & Security → Screen Recording → BOB on, then relaunch).
- **Microphone** — for voice ask.

## Notes

- BOB is ad-hoc signed (no paid Apple Developer certificate), which is why the first launch needs the right-click → Open step.
- Voice recognition uses a voice-note fallback if live speech isn't available in the app shell.

---

Made by **random** · Built with Muse
