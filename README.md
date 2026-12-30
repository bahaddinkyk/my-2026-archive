# My 2026 Archive: the December build sprint

A single-page personal archive of what I shipped in December 2026: three contest entries,
a 76-video spreadsheet course scheduled into 2027, and four rebuilt history videos.

Built for the [DEV New Year Challenge: Build Your 2026 Archive](https://dev.to/challenges/new-year-2026-12-30).

## What is in it

- A filterable timeline (software, video courses, contests) built from commit dates, file timestamps and project notes.
- Four headline numbers and three lessons I want to carry into 2027.

## Run it

It is one static file. Open `index.html` in a browser, or serve the folder with any static host.
There is no build step, no dependency and no tracker.

## Editing the data

All entries live in the `EVENTS` array near the bottom of `index.html`. Each has a date (`d`), a kind
(`build`, `video` or `contest`), a title (`t`), a description (`p`), and optionally a link (`l`, `lt`)
and a display label (`label`).

## Honesty note

Drafted with help from Claude (Anthropic). The facts were checked against my project folders, git logs
and public pages. Nothing is estimated.

## License

MIT
