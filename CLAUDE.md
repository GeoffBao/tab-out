# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

**Tab Out** is a Chrome extension (Manifest V3) that replaces the new tab page with a dashboard of all open tabs grouped by domain. It is pure vanilla JavaScript — no build system, no npm, no dependencies, no server. Load the `extension/` folder directly into Chrome via Developer mode.

## Installation / Manual Testing

There is no build step. To test changes:

1. Go to `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked** and select the `extension/` folder
4. Open a new tab

To reload after changes: click the refresh icon on the extension card in `chrome://extensions`, then open a new tab.

## No Tooling

- No linter, no formatter, no test framework, no CI
- No `package.json`, no `node_modules`
- 2-space indentation, `'use strict'` at top of JS files, async/await throughout

## Architecture

The extension has three files of substance:

### `extension/app.js` — entire dashboard logic (~1,500 lines)

Structured as a single flat module with clearly commented sections:

1. **Chrome Tabs API** — `fetchOpenTabs()`, `closeTabsByUrls()`, `focusTab()`, `closeDuplicateTabs()`
2. **Storage ("Saved for Later")** — `saveTabForLater()`, `getSavedTabs()`, `checkOffSavedTab()`, `dismissSavedTab()`. Data lives in `chrome.storage.local['deferred']` as an array of `{ id, url, title, savedAt, completed, dismissed }` objects.
3. **UI helpers** — `playCloseSound()` (Web Audio API, synthesized swoosh — no audio files), `shootConfetti()` (17 physics particles, no library), `showToast()`, `animateCardOut()`
4. **Text processing** — `friendlyDomain()` (50+ hostname→display-name mappings), `smartTitle()` (context-aware titles for GitHub issues, Reddit posts, etc.), `stripTitleNoise()`, `timeAgo()`
5. **Rendering** — `renderDomainCard()`, `renderDeferredColumn()`. HTML is built as template literal strings and injected via `.innerHTML`.
6. **Event handling** — single `document.addEventListener('click')` delegator; actions are routed via `data-action` attributes by walking up the DOM with `.closest('[data-action]')`.
7. **Main render** — `renderStaticDashboard()` fetches tabs, groups by domain, extracts landing pages into a special group, sorts, and renders everything.

### `extension/background.js` — service worker (~94 lines)

Updates the toolbar badge color based on open tab count: green (1–10), amber (11–20), red (21+). Listens on `onInstalled`, `onStartup`, `onCreated`, `onRemoved`, `onUpdated`.

### `extension/style.css` — design system (~1,158 lines)

- CSS variables for the full color palette: `--ink` (#1a1613), `--paper` (#f8f5f0), accent colors (Amber, Sage, Slate, Rose)
- Fonts: Newsreader serif (headings) + DM Sans sans-serif (body), loaded from Google Fonts
- Layout: CSS `columns: 280px` for masonry-style domain card grid; max-width 960px (single column) or 1300px (with sidebar)
- Animation classes applied by JS: `.closing`, `.checked`, `.removing`, `.visible`

## Key Patterns

**Landing page grouping**: Gmail inbox, X home, YouTube, GitHub, LinkedIn homepages are extracted from their domain group and collected into a single `__landing-pages__` group rendered first. The detection logic lives in `renderStaticDashboard()` and can be extended via `config.local.js`.

**`config.local.js`** (gitignored): Users can define `LOCAL_LANDING_PAGE_PATTERNS` and `LOCAL_CUSTOM_GROUPS` here for personal customization. The main render function checks for these globals before falling back to defaults.

**No state management**: `openTabs` and `domainGroups` are plain globals, rebuilt on every render. There is no reactivity layer — every action re-calls `renderStaticDashboard()`.

**Browser URL filtering**: `chrome://`, `edge://`, `brave://`, and `about:` URLs are excluded from the dashboard and badge count.
