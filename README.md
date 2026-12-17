# Name picker

A random name picker for classroom critiques. It works like drawing names from a hat: each name that is drawn leaves the pool until you return it or reset the round.

**Use it:** https://hal54.github.io/name-picker/

## Features

- A short how-to overlay on first visit, reopened anytime from How to use
- Fair random draw with no repeats until the round is reset
- Large, auto-fitting name display for projecting in class
- History of the draw order, with undo and per-name return
- Reset round, with confirmation
- Saved class rosters and numbered slips for fully anonymous rounds
- Light and dark modes, full screen, and keyboard shortcuts (Space draws, Z undoes)

## Privacy

Everything runs in the browser. Rosters, saved classes and round progress are stored only in the visitor's own browser (localStorage) and are never sent anywhere.

## Development

The whole tool is a single `index.html` file with no build step. Open it in a browser to run it locally.
