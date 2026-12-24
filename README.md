# How's My Water?

A calm, uncluttered web app that makes complicated EPA water data easy to follow for residents of East Palestine, Ohio, including older people and anyone who isn't comfortable with technology.

**[Try the live app](https://subedinia29.github.io/hows-my-water/)**

![Two phone screens. The first lists the main chemicals to tap. The second is a graph of vinyl chloride over time, with 66 tests and 6 where it was found.](docs/images/hows-my-water.webp)

## Why I built it

After the 2023 train derailment, the EPA published thousands of water tests in a file that is hard to read. This app turns 3,943 of those results into simple graphs and short tables. The hard part was balancing strict project requirements with something people would actually want to open, so I cut the science jargon and kept every screen to a few clear choices.

I designed and directed it with Claude Code for the IEEE Tech4Good project (26-T4G-227) with the East Palestine Memorial Public Library.

**Built with:** JavaScript, HTML, CSS, Python and Node.js. No framework and nothing to install.

*This is a working prototype. The contact numbers and some help text are placeholders.*

## What it does
- Shows real U.S. EPA water test results from East Palestine (Feb 2023 to Aug 2025). Only what is in the EPA file is shown.
- Made for phones. On a laptop it opens inside a phone frame, with a code to scan.
- Tap-only: tap one of the 4 main chemicals, "More chemicals" for all 183, or a sampling spot. No typing.
- Each chemical has a graph of amounts over time and a short table of when it was found.
- People can save a creek or well. Saved spots show first on the home screen, with a "New tests" tag when new data arrives. Saved only on that device.
- Health, safety and legal questions go to a "who can help" card. Every answer shows its source and date.

## How to open it
1. Download this repo, open Terminal in the folder that holds it, and run:
   ```bash
   cd hows-my-water
   python3 -m http.server 8765
   ```
2. In a browser, go to `http://localhost:8765`. The staff page is `http://localhost:8765/#/staff`.

## Checks
Automated tests cover the data, the screens and the safety filter, including 40 questions written to try to get past it.
```bash
node tests/test.js
node tests/test-features.js
```
Both must say everything passed.

## Updating the live demo
GitHub Pages serves the demo straight from this repo's `main` branch, so it updates by itself a minute or two after a change is merged. The `index.html` in the main folder sends phones to `app/` and shows the phone frame on bigger screens. The AI helper stays off online; it only turns on when the app runs on your own computer.

## Where things are
- `app/`: the app itself. Start with `app/README.md`.
- `docs/spec.md`: what the app does today.
- `docs/ARCHITECTURE.md`: diagrams of how the app fits together and how a question is answered.
- `docs/Doxyfile`: run `doxygen docs/Doxyfile` here to build a code reference in `docs/api/html/index.html`.
- `docs/DECISIONS.md`: every decision and why, with dates.
- `docs/SAFETY-RULES.md`: the safety and privacy rules the app must follow.
- `tests/`: the automatic checks, and made-up sample data used only by them.
