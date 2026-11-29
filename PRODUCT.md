# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

(Electron desktop app for Windows: an always-on-top transparent overlay window plus a settings window, both rendered from `index.html` + `style.css` + `src/renderer.ts`.)

## Users

Fortnite players hunting chests during the treasure hunt event. They play in Windowed Fullscreen with the counter bar sitting over the game (by default under the compass, top centre), glance at it mid-fight, and open the settings window between matches or after a session to check stats, odds and their prize collection. Distributed publicly as a portable `ChestCounter.exe` from GitHub releases.

## Product Purpose

Counts the chests a player opens: this match, this session, and in total. Live during the match (reading the "+XP CHEST" text on screen and listening to Fortnite's own audio), exact after the match (from the replay file). Adds treasure hunt context: the current week and its prizes, Treasure Hours with boosted odds, the chance each prize has dropped for the player, and a collection of prizes found.

## Positioning

The only counter that combines a live on-screen/audio count with the exact replay count, and turns the treasure hunt's weekly prizes and odds into a personal collection and probability view.

## Operating Context

- The bar is drawn over a moving, colourful game at any brightness; it must stay readable with or without its background (opacity is user-set from 0 to 100%). The mouse passes through it except over the settings button and while unlocked.
- The settings window has four tabs: Counting, Controls, Display, Stats.
- Key bindings and controller bindings; OBS browser-source page with the same numbers.
- Treasure hunt content (weeks, prizes with CDN images, odds, Treasure Hours) comes from `content/content.json`, refreshed at start.

## Capabilities and Constraints

- Themes stay: the user picks among several colour themes (currently Dark, Midnight, Storm) in Display; the bar and window follow the theme. Confirmed by the user.
- Cat mode (a cat with earphones on the bar) is an existing feature.
- Copy is English. Fortnite is in English for screen reading.
- CSP: `img-src 'self' https://cdn.fortnite.bot https://raw.githubusercontent.com`; no remote fonts or scripts.
- Element ids and `data-*` hooks in `index.html` are read by `src/renderer.ts`.

## Brand Commitments

- Name: Chest Counter. Icon: `build/icon.png`. Unofficial fan project, not affiliated with Epic Games (this notice must stay in public material).
- The author's informal voice in places ("I use View as Add chest LOL") is theirs.

## Evidence on Hand

- Real prize art from `cdn.fortnite.bot`, the cat image `assets/ear-cat.png`, README screenshots in `docs/images/`.
- No testimonials, user counts or download numbers exist; none may be invented.

## Product Principles

1. The bar is read in a glance mid-fight: numbers first, everything else secondary.
2. The settings window is visited between matches: it should feel like part of the treasure hunt, not a generic utility.
3. Say less: one clear line beats a paragraph; detail on demand.
4. Never claim accuracy the counter does not have.
