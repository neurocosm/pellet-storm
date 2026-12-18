# Pellet Storm

A neon arcade shooter from a dream: a mashup of 1980s-style fixed shooters, with
merging spirits, a mushroom field and bonus fruit that bounces down from the sky.
Everything is one HTML file — canvas graphics, a Web Audio synth for the sounds,
and no libraries.

## How to play

- **Keyboard:** ← → move, **Space** fires, **↑** or **Z** fires a super pellet,
  **P** pauses, **M** turns sound on or off.
- **Phone:** drag on the screen to move (you fire while your finger is down),
  or use the ◀ ▶ SUPER FIRE buttons.
- **Game controller:** stick or d-pad to move, A fires, B or X fires a super pellet,
  Start pauses.

### The rules

- You are **Chomp Ball**, a set of wind-up chattering teeth with a spinning bowtie.
  The lid pops open on every shot and opens extra wide for a super pellet. The bowtie spins faster while you move.
- The spirits march side to side and step down. If they reach the dotted line, they land and the game is over.
- Rows and columns of spirits slide around. When four spirits of the same color
  form a 2×2 square, they shake and fuse into a **super spirit**. Shoot one of the
  four while they shake to stop the merge.
- Super spirits take many hits and fire spread shots. Sometimes one comes down and shines a
  **tractor beam**. Stay in the beam too long and you get pulled up into the sky.
  Destroying a super spirit while it's beaming is worth 2000.
- Mushrooms shield you and wear down when hit. Fruit bounces off them on its way down:
  catch it for points, super pellets (glowing orb) or an extra life (heart).
- You get an extra life every 10,000 points.
- Break up a merge while the four spirits shake and you get **500 points** for it when the wave ends.
- The thin bar down the left edge is the **invasion meter**: it fills as the spirits get close to
  landing, and flashes red when they are nearly there.

### The spirits

| Kind | Starts in | Points | Habit |
|---|---|---|---|
| Crowned (spiky star with a crown) | top row | 80 | Shoots the most |
| Flame (teardrop) | rows 2–3 | 50 | All-rounder |
| Jelly (bell with tentacles) | rows 4–5 | 30 | Dives the most |

Points double when a spirit is diving or swooping in, and triple if you hit
one while it is merging. Spirits keep their kind as rows and columns slide,
so the kinds mix as the wave goes on. Merging only cares about **color**;
the super spirit takes the shape of whichever kind made up most of its four.
A crowned super spirit is 50% tougher, and boss waves start with crowned ones.

### The waves

The game runs in a 5-wave cycle that repeats, harder each time:

| Wave | Name | What's different |
|---|---|---|
| 1 | Warm-up | The full formation, four colors |
| 2 | Diamond | Spirits arrive in a diamond shape |
| 3 | Merge rush | Only two colors, so merges come constantly |
| 4 | Swoop-in | Spirits fly into place on curving paths; shoot them on the way in for 150 |
| 5 | Boss | Two super spirits are already formed (three from the second cycle) |

From the second cycle on, spirits come in three colors instead of four.
Mushrooms fully grow back between waves the first time through, only half
of the missing ones grow back the second time, and none after that.
There are never more than three super spirits at once, and only one tractor
beam at a time.

## Tuning the difficulty

Every difficulty number is in the `TUNE` table near the top of `index.html`,
with a comment on each line. A pair like `diveEvery:[2.8,1.2]` means the value
starts at 2.8 on wave 1 and moves to 1.2 by wave 9 (`rampWaves` sets how many
waves that takes). A list like `mushroomRefill:[1,.5,0]` gives one value per
time through the 5-wave cycle. The waves themselves are in the `WAVES` list
just below it, where each formation is drawn with `X` for a spirit.

## Install it as an app

The game is a Progressive Web App. Once it is served from GitHub Pages, open it
on your phone and choose **Add to Home Screen** (Safari: Share menu; Chrome: ⋮ menu).
It then opens full screen and works offline.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: graphics, sound, controls |
| `manifest.webmanifest` | App name, colors and icons for installing |
| `sw.js` | Service worker that caches the game for offline play |
| `icon-*.png` | App icons |
| `.github/workflows/pages.yml` | Publishes the game to GitHub Pages on every push to `main` |

## Versions

Each deploy stamps a version shown at the bottom of the start screen, in the
form `v1.mmddyyyy.hhmm`: the date and 24-hour time of the latest commit in US
Eastern time (for example `v1.12172026.2155`). The same stamp names the offline
cache in `sw.js`, so installed copies pick up each new release by themselves.
Opened straight from the files, without a deploy, the game shows `v1.dev`.
