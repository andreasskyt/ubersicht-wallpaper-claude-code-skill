# Übersicht Wallpaper — Claude Code Skill

A [Claude Code](https://claude.com/claude-code) skill that turns your Mac desktop
background into a **live, code-driven wallpaper** powered by
[Übersicht](https://tracesof.net/uebersicht/) — and lets you change it just by
**describing what you want** in plain English.

> "make my background a slow dark-green gradient"
> "put my Q3 goals on my desktop"
> "rotating Alex Hormozi quotes, white text on black"
> "show the time big in the corner"

Claude reads your current wallpaper widget, translates your description into the
widget code, and saves it — Übersicht live-reloads, so the desktop updates in a
second or two. No design tools, no fiddling with CSS yourself.

## Why a widget instead of a normal wallpaper?

Übersicht renders widgets on the **desktop layer** — above the macOS wallpaper but
behind every app window. That has two nice properties:

- It's **live**: HTML/CSS/JS, so it can animate, rotate quotes, show a clock, pull
  from a file, etc.
- It **survives tiling window managers** like [AeroSpace](https://github.com/nikitabobko/AeroSpace)
  and yabai — they only move windows they *manage*, and they don't manage
  desktop-layer widgets. So your wallpaper shows on **every Space/workspace**,
  through the gaps around tiled windows and behind them, untouched.

## What's in the skill

```
ubersicht-wallpaper/
├── SKILL.md                      # how Übersicht works + the workflow + fresh-install flow
├── references/recipes.md         # copy-adaptable widget snippets (gradient, quotes,
│                                 #   image, starfield, clock, multi-element layouts)
└── assets/wallpaper-template.jsx # a blank full-screen widget skeleton
```

It also handles **first-time setup**: if you don't have Übersicht installed yet,
activating the skill and describing a background will install Übersicht (via
Homebrew), create the widgets folder, launch it, and apply your wallpaper — all in
one go.

## Install

Clone, then drop the skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/andreasskyt/ubersicht-wallpaper-claude-code-skill.git
cp -R ubersicht-wallpaper-claude-code-skill/ubersicht-wallpaper ~/.claude/skills/
```

That's it — Claude Code picks up skills in `~/.claude/skills/` automatically. Start
a session and say something like *"change my desktop wallpaper to a dark gradient"*
and the skill triggers.

> Don't have Übersicht yet? You don't need to install it first — the skill will do
> it for you on the first run.

## Requirements

- macOS
- [Claude Code](https://claude.com/claude-code)
- [Übersicht](https://tracesof.net/uebersicht/) (auto-installed on first use, or
  `brew install --cask ubersicht`)

## How it works under the hood

An Übersicht wallpaper is just a `.jsx` file in
`~/Library/Application Support/Übersicht/widgets/` that exports four things:

- `refreshFrequency` — how often to re-render (use `false` for static art)
- `command` — optional shell command whose stdout is passed to `render` (e.g. read
  a quotes file)
- `className` — CSS for the container; making it `100vw × 100vh` is what turns a
  widget into a wallpaper
- `render({ output })` — the JSX to draw

The skill knows these patterns and the design constraints specific to a wallpaper
(it's glanced at, runs 24/7, and the center gets covered by windows) so the results
actually work as a background, not just as a web page.

## License

MIT — see [LICENSE](LICENSE). Do whatever you like with it.

---

Built with [Claude Code](https://claude.com/claude-code).
