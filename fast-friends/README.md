# Same Brain

A web version of the speed-jinx party game (in the spirit of Exploding Kittens'
*Fast Friends*). Two people look at a fill-in-the-blank prompt, count "3 · 2 · 1"
out loud, and shout the full phrase. Same words = match. A hidden timer buzzes at
a random moment and whoever is up pays for it.

**One shared phone, face-up on the table. 2–8 players. ~10 minutes.**

No backend, no build step, no dependencies. `index.html` is the whole game.

## Running it

Any static host. Locally:

```
npx http-server . -p 8099    # then open http://127.0.0.1:8099/
```

It registers a service worker scoped to this folder, so after one load it works
offline and installs to a home screen.

## What is original here

The mechanic is the published game's. Everything shipped in this repo is not:
all ~215 prompts are written from scratch, and none of Exploding Kittens'
card text, art, or branding is reproduced. "Same Brain" is a working title.

## Rules we reconstructed, and where we deviated

The official rulebook was not reachable, so the turn structure is reconstructed
from product copy and reviews. Two places where a faithful reading produced a
game that does not work, and what we did instead:

| Situation | Faithful reading | What this build does | Why |
|---|---|---|---|
| **2 players** | Both players in the pair lose a life on every buzz | Co-op: shared lives, count matches, chase a high score | With two players every buzz hits both, so an elimination game can *only* end in a mutual wipeout — it is unwinnable. The physical game's fixed-75s two-player timer switch hints at the same split. |
| **Last two standing** | Both lose a life | Sudden death: only the carry-over player (left of the pair) pays | Same parity problem one step later. Play-testing every player count showed even-numbered games ending in a tie 100% of the time. This guarantees a winner and is signposted on screen. |

Other calls worth knowing about:

- **A miss costs nothing.** You keep shouting at the same card while the clock
  burns; the life loss comes from the buzzer, not from failing to match. Product
  copy conflates the two — this reading is what makes it a hot-potato game.
- **Matching is on the honor system.** The app cannot hear the answers, so
  `MATCH!` is a tap. Two people shouting into one microphone is not a solvable
  input problem, so speech recognition is deliberately out of scope.
- **After a buzz, play passes *past* both burned players** (3+ players), so
  nobody is put straight back in the hot seat having just lost a life.
- **The timer is never shown.** Not knowing is the whole tension.

## Implementation notes

- **The timer is wall-clock, not tick-counted.** A backgrounded tab throttles
  `setInterval`, but `Date.now()` does not lie. Three independent triggers race
  (`setTimeout`, a rAF wall-clock watch, and a `visibilitychange` re-check) and
  the first one wins.
- **The buzz is scheduled on the audio clock ahead of time**, so it still fires
  if JS timers get throttled.
- **Audio needs a gesture to unlock on iOS** — that happens on START, and
  "test the buzzer" on the setup screen exists so a table finds out about a
  muted phone *before* the game rather than during it.
- **Screen Wake Lock** keeps the phone awake while it sits on the table.
- **Flash rate is capped at 2/sec** and disabled entirely under
  `prefers-reduced-motion` — a full-screen high-contrast strobe above 3/sec is a
  photosensitivity risk (WCAG 2.3.1).
- Spacebar is bound to `MATCH!` for laptop play.

## Files

```
index.html            game, deck, styles — everything
sw.js                 offline cache, scoped to this folder only
manifest.webmanifest  installable PWA metadata
icon.svg              app icon
```
