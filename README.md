[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) [![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/y1923583740-gif/spot-difference-20261216/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) [![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/y1923583740-gif/spot-difference-20261216/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

# 🏮 Mirror Market

**Every stall has a twin. Six things changed — can you spot them all?**

A complete spot-the-difference game in a single HTML file: 12 hand-drawn
canvas scenes, each shown side by side with its "twin" in which exactly
**6 true differences** are hiding (things vanish, change colour, move,
grow, flip, or sneak in). No images, no libraries, no network — every
pixel is drawn in code and every sound is synthesized with WebAudio.

## The 12 scenes

1. **Desert Market** — spice stalls, a camel, a missing lantern
2. **Greenhouse** — monstera leaves, butterflies, a wandering plant
3. **The Bakery** — layer cake, croissants, a cat that won't sit still
4. **Observatory** — ringed planet, comet, a telescope in disguise
5. **Autumn Park** — kite, scarf, ducks and a flipping signpost
6. **Lakeside Cabin** — dusk water, chimney smoke, a fishing rod
7. **Rooftop Garden** — string lights, tomatoes, beehive, city cat
8. **Circus Tent** — balloons, cannonballs, ticket booth
9. **The Library** — reshelved books, globe, ladder, sleeping cat
10. **Farm Sunrise** — windmill, rooster, hay bales, a blue egg
11. **Candy Workshop** — giant lollipop, gumdrops, flipped candy cane
12. **Volcano Island** — lava branches, palm coconuts, a roaming turtle

## How to play

- **Click either picture** to mark a difference — a green ring + ✓ appears
  on both twins, and the big counter shows how many are left.
- **Combo scoring:** chain finds without a mistake to raise your multiplier
  (×1.0 → ×2.25). Wrong clicks cost points *and* time, and break the combo.
- **💡 Hint (`H`)** — a pulsing ring points at a remaining difference
  (named in the toast), for a points/time fee.
- **🔍 Magnifier (`Z`)** — a 1.8× lens that follows your mouse.
- **Three difficulties:** 🍵 Cozy (4:00, gentle), 🏮 Classic (3:00),
  🔥 Expert (2:00, tighter aim, double points).
- **Scene map (`Esc`)** — clear a scene to unlock the next, earn up to
  ★★★, and chase your best score (saved in `localStorage`).
- **Share card** — finishing a scene produces a result card with a
  one-click **Copy Result** button.
- Keys: `H` hint · `Z` lens · `R` restart · `M` mute · `Esc` map ·
  `1`–`9` jump to an unlocked scene. Sound effects are synthesized live;
  `M` mutes.

## Run it

Open `game/index.html` in any desktop browser — it plays fully offline.
Or serve the folder with any static server:

```sh
npx serve game        # or: python3 -m http.server -d game
```

## Handing in (make.fun)

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
`dossier.json` using `buildDossier` from the vendored
`vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game in headless
Chromium (1280×720). Handy URL hooks for testing: `?scene=3&found=3`,
`?screen=menu&unlock=all`, `?screen=end`, `?lens=1`, `?hint=1`,
`?difficulty=expert`, `?freeze=1`.

## License

MIT — see [LICENSE](LICENSE).
