<p align="center">
  <img src="assets/logo-wordmark.svg" alt="Regenwormen Solver" width="480">
</p>

<p align="center">
  An exact expected-value solver and practice trainer for <b>Regenwormen</b> — also sold as
  <b>Pickomino</b> / <b>Heckmeck am Bratwurmeck</b> / <b>Worms</b> — the push-your-luck dice game.
</p>

---

## What it does

A single static page with two modes:

- **Turn Assistant** — enter your live game state (dice remaining, values already
  banked, current score) and it tells you whether to bank your tile or keep rolling,
  with the exact continuation expected value and bust probability. Feed it a real roll
  and it ranks every legal face you could bank by resulting EV.

- **Practice Hands** — generates random mid-turn situations and quizzes you: which face
  would you bank, do you push your luck or stop, is a roll even legal? Every answer is
  graded against the solver and explained with the actual numbers, with a running score.

## How it works

Busting in Regenwormen forfeits the *entire* turn, not just the current roll, so the
right decision at any point depends on what optimal play does from here to the end of
the turn — not just the odds of the next roll. The solver handles this by treating the
game as a small finite Markov decision process:

- State = `(dice remaining, which of the 6 faces are already banked, current score)`
- For each state, every possible dice outcome is enumerated exactly (multinomial
  distribution over the 6 faces), and the value of each state is computed by working
  backwards from 0 dice remaining
- At each state, `V(state) = max(stop now, expected value of continuing optimally)`

The whole state space is small (≤ 8 dice × 64 used-face subsets × 41 score values), so
it's solved exactly with memoized recursion in plain JavaScript — no simulation, no
approximation.

## Running it

It's a single HTML file with no build step or dependencies.

**Locally:** open `index.html` in a browser.

**GitHub Pages:**
1. Push this repo to GitHub
2. Go to *Settings → Pages*
3. Under *Build and deployment*, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`
4. Your app will be live at `https://<your-username>.github.io/<repo-name>/`

## Assets

The `assets/` folder has the logo in a few formats:

| File | Use |
|---|---|
| `logo-wordmark.svg` | Full lockup (mark + name) — READMEs, banners |
| `logo-mark.svg` / `logo-mark.png` | Icon only, larger sizes |
| `favicon.svg` / `favicon.ico` / `favicon-16.png` / `favicon-32.png` | Browser tab icon |
| `apple-touch-icon.png` | iOS home screen icon |
| `icon-192.png` / `icon-512.png` | Android / PWA home screen icon (referenced by `manifest.json`) |
| `social-preview.png` | 1200×630 — upload under *Settings → General → Social preview* for link unfurls |

## Installing on your phone

The site includes a web app manifest and a service worker, so Chrome can offer a real
**Install** prompt — not just a home-screen shortcut of a screenshot. There's an
**📲 Install app** button in the top-right of the page that appears once Chrome
decides the site is installable (this can take a moment on first visit).

**Android (Chrome):** tap the **Install app** button, or use the menu (⋮) → **Add to
Home screen** / **Install app**.

**iPhone (Safari):** Safari doesn't support the install prompt — use Share icon →
**Add to Home Screen** instead; it'll still use the app icon and open without the
browser bar.

Installed this way, it opens full-screen with no address bar, like a native app.

If you'd already added it before the manifest/service worker existed, remove that old
shortcut first and reinstall — Android caches the icon from the first time you added it.

### Updating the site later

The service worker caches the app for offline use, so returning visitors may keep
seeing an old cached version for a bit after you push changes. If you make an update
and want it to show up immediately, bump the cache name in `sw.js`
(`regenwormen-v1` → `regenwormen-v2`, etc.) — that forces the service worker to drop
the old cache and fetch fresh files.

## Disclaimer

This is an unofficial, fan-made calculator built for personal use. Regenwormen,
Pickomino, and Heckmeck am Bratwurmeck are trademarks of their respective publishers
(Zoch Verlag / Selecta / Rio Grande Games). This project isn't affiliated with or
endorsed by them — no game assets, artwork, or text are reproduced, just the public
rules of play.

## License

MIT — see [LICENSE](LICENSE).
