# SKD Menu

Rebuild the Minecraft main menu. Change the background, move the buttons, add your own, overlay images, and restyle the loading screen — from a JSON file.

The main menu is the first thing anyone sees and, by default, the one thing you cannot change. SKD Menu makes it configurable: where each button sits, what it looks like, what it does, and what sits behind all of it.

Source: <https://github.com/codex-skd/skd-menu>
Issues: <https://github.com/codex-skd/skd-menu/issues>

## Versions

| Minecraft | Loader | Version |
| --- | --- | --- |
| 1.21.1 | NeoForge 21.1.259+ | 1.6.0 |
| 26.2 | NeoForge 26.2.0.57 | 1.8.0 |
| 26.1.2 | NeoForge 26.1.2.78+ | 1.1.0 |
| 1.19.2 | Forge 43.2.3+ | 0.0.0-beta.3 |

Java 25 for 26.x, Java 21 for 1.21.1, Java 17 for 1.19.2. **Client-side only — nothing goes on the server.**

## At a glance

| | |
| --- | --- |
| Dependencies | **none** |
| Server install | **not needed, and does nothing** |
| Vanilla buttons it recognises | 9 |
| Configuration | JSON, generated on first launch |

## What you can change

- **Background** — your own image with a slow breathing zoom, a panorama, a flat colour, or the legacy rotating background. Aspect-ratio preserving, so it never distorts.
- **Logos** — one top-left, one top-right, each independent.
- **Title image** — replace the wordmark.
- **Every vanilla button** — move it, resize it, restyle it, or remove it.
- **New buttons** — ones you write, which run a command, open a screen, open a URL, or quit.
- **Overlays** — free-floating images at any position.
- **Loading screen** *(26.2 and 26.1.2 only)* — themed background, logo, banner and progress bar, plus the NeoForge early window while mods load.
- **Sorted, collapsible key binds** *(26.1.2 only)* — on Controls > Key Binds, sections and their keys are sorted alphabetically; click a section header to fold it, or use "Collapse all / Expand all". Folded sections are remembered, and a folded section with a key conflict turns red.

## The thing that trips everyone

**Positions are percentages, not pixels.** `x` and `y` are `0`–`100` across the window, origin top-left, with `y` increasing **downwards**. Your layout therefore stays proportional at any window size instead of drifting apart.

Sizes are pixels, because an element does not need to scale with the window the way its position does. That split is deliberate and is the single most useful thing to know before editing the config.

See [Configuration](Configuration).

## Where to start

- [Getting Started](Getting-Started) — install it and make your first change.
- [Configuration](Configuration) — the two config files, when changes apply, coordinates, images.
- [Buttons](Buttons] — the 9 vanilla IDs and your own.
- [Images](Images) — backgrounds, logos, overlays.
- [Compatibility](Compatibility) — the loading screen (26.2 and 26.1.2 only), and one crash to avoid.
- [Credits and License](Credits-and-License).

---

SKD Menu is by Stalking Dragons, released under All Rights Reserved. Client-side only, with no dependency on any other mod.
