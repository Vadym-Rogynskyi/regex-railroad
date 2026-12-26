# Regex Railroad

Paste a regular expression and see it as a railway map. Then run a train of text through it and watch where it stops.

**Live site:** https://vadym-rogynskyi.github.io/regex-railroad/

![Screenshot of Regex Railroad](cover.jpg)

## What it does

- Railroad diagram drawn live from a real parser
- Match tester with highlighted groups
- Plain-English explanation of every part
- Library of twelve everyday patterns
- Shareable link that keeps your pattern

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
