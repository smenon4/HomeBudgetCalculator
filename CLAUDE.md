# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project - Created as a Test

`Documents/house-budget-tracker.html` — a self-contained single-file web app for tracking house project expenses. No build step, no dependencies, no server required. Open directly in any browser.

## Architecture

Everything lives in one HTML file with three embedded sections:

- **CSS** (`<style>`) — layout and theming via CSS custom properties (`--accent`, `--accent-bg`, `--accent-fg`) for per-category colouring
- **HTML** — static shell; all dynamic content is written by `render()`
- **JS** (`<script>`) — vanilla JS, no frameworks

### State

A single `state` object holds all app data:

```js
{
  budget: Number,
  expenses: [{ id, desc, amount, cat, date, note }],
  customCategories: [],
  editId: null,        // non-null while editing an existing expense
  filter: 'All',
}
```

`localStorage` (`house-budget-tracker` key) is the only persistence layer. `save()` serialises state; `load()` deserialises it on startup.

### Key functions

| Function | Role |
|---|---|
| `render()` | Full re-render of summary cards, progress bar, category grid, filter buttons, and expense table |
| `submitExpense()` | Handles both add and edit (checked via `state.editId`) |
| `populateCategorySelect(value?)` | Rebuilds the category `<select>` from `DEFAULT_CATEGORIES + state.customCategories`; appends a sentinel `__custom__` option |
| `handleCategoryChange()` | Shows/hides the inline custom-category input when `__custom__` is selected |
| `fmt(n)` | GBP currency formatter (`£`, `en-GB` locale) |

### Category colours

`CATEGORY_COLORS` maps built-in category names to `{ accent, bg, fg }`. Custom categories fall back to the `Other` entry. Category cards use CSS `--accent` variable; expense table tags use `--accent-bg` / `--accent-fg`.

## GitHub

Repo: `smenon4/HomeBudgetCalculator`  
Active branch: `feature/house-budget-tracker`  
Git tooling (`git`, `gh`) is not available in this environment — use the GitHub REST API via `/usr/bin/curl` for any repo operations.
