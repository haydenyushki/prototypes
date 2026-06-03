# Vice Station - game prototypes

Playable browser prototypes of gambling-machine concepts for **Vice Station** (a 2D co-op casino game). No build step - just open the files in a browser.

## What's here
- **`index.html`** - the **dashboard**: all ~86 concept prototypes in one page (searchable, grouped by mechanic family, an info button on each, prev/next to hop, and a "Test Feature" button inside each game). Self-contained - every game is embedded, so this one file is the whole suite.
- **`warpath.html`** - the **flagship**, developed further: WARPATH (Ironguard vs the Swarm), a hex-conquest casino game, balanced via simulation (~95% RTP) with a full Orders / feature / jackpot loop.
- **`games/`** - the 86 individual game files (`game_NN.html`), each a standalone playable prototype.

## Notes
- These are **prototypes for feel**, not balanced casino math (except Warpath, which is simulation-tuned). RTP/odds in the others are placeholders.
- Each game starts with 1000 credits and has a Reset; use the in-game **Test Feature** button to trigger bonuses instantly.

*Generated from the Vice Station mechanics library.*
