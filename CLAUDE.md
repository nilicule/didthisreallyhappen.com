# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-page satirical website ("Did this really happen?") that displays a pie chart where all answers are "No". Designed for sharing as a humorous response to dubious claims. Hosted at `didthisreallyhappen.com`.

## Development

No build tools, dependencies, or test suite. The entire app is a single `index.html` with embedded CSS. To serve locally:

```
python -m http.server
```

## Architecture

- **index.html** — Self-contained page with all markup and styles inline. The pie chart is rendered purely with CSS `conic-gradient`, not canvas/SVG/JS. Open Graph tags reference `preview.png` for social sharing.
- **preview.png** — Social media preview image.
- **pyproject.toml** — Minimal Python project config (used only for local dev server tooling, no Python code exists).
