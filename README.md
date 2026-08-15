# Flip 7 Hub

An unofficial companion for **Flip 7**, the press-your-luck card game by Eric Olsen, published by The Op (USAopoly).

Three things in one static page:

- **Play** — a complete digital game against bots or friends on one screen
- **Score sheet** — a live scorer for when you're playing with the real cards
- **Rules & FAQ** — a plain-language rewrite plus 29 rulings, tagged by source

No build step, no dependencies, no backend. One HTML file, a service worker, and a manifest.

---

**Running it locally** — open `index.html` directly and the app works, but the service worker won't register from `file://`. For the full offline behaviour, serve it:

```bash
npx serve .          # then visit the printed localhost URL
# or: python3 -m http.server 8000
```

---

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire app — markup, styles, game engine, UI |
| `sw.js` | Service worker. Caches the shell for offline use |
| `manifest.webmanifest` | PWA metadata so it installs to a home screen |
| `icon.svg` | App icon |
| `vercel.json` | Static config: clean URLs, cache headers, security headers |

---

## How the game engine works

The rules follow The Op's printed ruleset (edition 3.1) and their published rulings.

**Deck — 94 cards.** Each number rank holds as many copies as its face value (twelve 12s down to a single 1), plus one 0 — 79 number cards. Then 3 Freeze, 3 Flip Three, 3 Second Chance, and six modifiers (+2, +4, +6, +8, +10, ×2).

**Scoring order.** Numbers → double if you hold ×2 → add plus modifiers → add 15 for seven numbers. The ×2 multiplies **only** the number-card sum.

> Worth knowing: several online versions apply ×2 to the bonus cards as well. That is not the official rule, and this build does not do it.

**Edge cases implemented:**

- Action cards interrupt the deal and resolve before it continues, so players can finish the deal holding three cards or none
- Whoever is dealt an action card chooses the target; the last active player must target themselves
- Flip Three counts every card type toward the three, and stops early on a bust or a seventh number
- A Freeze or Flip Three revealed during a Flip Three is held until all three cards land, then resolves only if the player is still in
- A Second Chance revealed during a Flip Three is usable immediately, including on the next card of the same Flip Three
- One Second Chance per player; spares pass to an active player without one, or are discarded
- Seven unique numbers ends the round instantly for everyone
- Finished rounds go to a discard pile and are only reshuffled when the deck runs dry; a mid-round reshuffle leaves the table untouched
- A tie at the top above the target score plays on until someone is clear

**Bots** decide by expected value. They compute bust probability from the true composition of the remaining deck — legitimate, since every card in Flip 7 is public — and compare the expected gain from hitting against what a bust would cost. Personality is one number, `push`, that shifts how far into negative EV a bot will keep flipping.

Measured over 500 four-bot games:

| Style | Bust rate | Avg round | Flip 7 rate | Win rate |
| --- | --- | --- | --- | --- |
| Reckless | 50% | 18.7 | 5.1% | 27% |
| Bold | 41% | 19.8 | 3.2% | 26% |
| Balanced | 37% | 20.1 | 2.6% | 26% |
| Cautious | 28% | 20.3 | 1.9% | 23% |

Games run about 8 rounds. No style dominates, which is the correct outcome for a game this luck-driven.

---

## Accessibility

- Every control reachable by keyboard, with a visible focus ring
- Live region announces each deal, bust and score
- Cards carry text labels, and the `×N in deck` count doubles as a non-colour cue
- Text size (3 steps), higher contrast, motion off, and sound off — all persisted
- Motion defaults to off when the OS asks for reduced motion
- Rules set at a comfortable reading width with a section index
- Keyboard: `H` hit, `S` stay, `Enter` next round, `1`–`9` pick an action-card target

---

## Customising

**Scoring, deck, bots** live at the top of the `<script>` block in `index.html`: `COPIES`, `MODS`, `FLIP7_BONUS`, `BOT_STYLES`, `BOT_POOL`.

**Colours and type** are CSS custom properties in `:root` — `--ink`, `--flare`, `--jade`, `--gold`, plus the per-rank `.card.nN` classes and `RANK_COLOR()` in JS. Change both to keep the cards and the census in step.

**FAQ entries** are the `FAQ` array: `[category, tag, question, answerHTML]`. Add to it and the search and filters pick it up.

**After editing, bump the cache version in `sw.js`** (`flip7-hub-v1` → `v2`) or returning visitors will keep the old copy.

---

## Legal

Flip 7 is designed by Eric Olsen and published by The Op (USAopoly, Inc.). **This project is not affiliated with, endorsed by, or sponsored by The Op.**

Game rules and mechanics aren't protected by copyright, but the published rulebook text, artwork and the Flip 7 name are. So: every word of the rules here is an original rewrite, all artwork is original, and there is no official branding anywhere in the build. If you deploy this publicly, keep the disclaimer in the footer and don't add the official logo or card art.

The official rulebook, score sheets and rulings are on [The Op's Flip 7 page](https://theop.games/pages/flip-7). If you enjoy the game, buy the deck.

Code is MIT licensed — see `LICENSE`.
