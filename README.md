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

When you change the game, bump `V` in `sw.js` (for example `pellet-storm-v2`) so
installed copies pick up the new version.
