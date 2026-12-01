# StationStrap

A TRX strength planner for amateur **Hyrox athletes, triathletes and surfers**. You pick your sport, and it builds TRX sessions around your race or surf-trip date, level and focus areas, runs each session with a timer, and links a YouTube tutorial plus form cues for every exercise.

**Status:** learning and portfolio project. Plans are rule-based and are not medical advice.

## Try it

Open `index.html` in a browser, or visit the GitHub Pages site once it is enabled.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript, no build step.
- Your profile and session log are saved only in your own browser (localStorage).
- Workout rules (exercise library, per-sport sessions, season phases, beginner gate, safety screen) were designed by the S&C Coach Twin. See `EX`, `triWeek()`, `surfWeek()` and `hyWeek()` in `index.html`.
- Exercise videos are independent YouTube tutorials found by web search; they are not affiliated with TRX or Hyrox.
- Not yet reviewed by a credentialed coach (CREF/CSCS). Do that before sharing beyond testing.

## Working on it with Claude Code

Open this repo in Claude Code (claude.ai/code, the desktop app or the terminal) and ask for changes in plain words. Each change comes back as a pull request to review before it goes live.
