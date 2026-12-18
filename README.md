# Usage Meter

A free Mac app that shows how much of your AI plan limits you've used: Claude, Codex (ChatGPT), Gemini and Grok, live, in a floating bar, the menu bar and a desktop widget.

![Usage Meter](docs-floating-bar.png)

This page hosts the installer and updates only.

## Install

1. Download the latest `UsageMeter-<version>.dmg` from [Releases](../../releases/latest).
2. Open it and drag **Usage Meter** into Applications.
3. Open Usage Meter. A short setup shows which of your AI tools it found.

It updates itself. Needs macOS 14 or newer, on Apple silicon or Intel.

## What it tracks

| Tool | What you need on your Mac |
|---|---|
| Claude | Claude Code, signed in once (run `claude` in Terminal) |
| Codex / ChatGPT | The Codex app or CLI, signed in |
| Gemini | `agy` 1.1.11 or newer |
| Grok | The `grok` CLI, signed in |

The first time it reads Claude, macOS asks to let Usage Meter use the "Claude Code-credentials" Keychain item. Click **Always Allow**.

## Using it

- Drag the bar to move it. Drag the bottom-right corner to expand it into full details and a history chart.
- Right-click for style (Bars, Rings, Dials, Pills), theme, Always on top and settings.
- Control-Option-U shows or hides the bar.
- Click a tool's name to open its usage page.
- Add the desktop widget from the widget gallery (right-click the desktop › Edit Widgets).

## Privacy

Usage Meter runs only on your Mac. It never stores passwords or browser cookies, never sends prompts to any AI, and sends nothing anywhere except each tool's own usage check.
