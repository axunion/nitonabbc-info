# CLAUDE.md

## Project Overview

Astro-based static website providing event information, schedules, photo albums, and venue details. Hosted on Cloudflare Pages with automatic deployment on push to main.

## Architecture

- **Events are independent**: everything an event needs lives under `src/pages/{year}/{month}/`, in `_assets/`, `_components/`, `_config/`, `_layouts/`, `_scripts/`, `_styles/`, and `_types/` as needed. Duplicated code across events is intentional; don't extract it into shared code.
- **Past events are frozen archives**: no change may alter how they render, including edits to the shared `src/layouts/`, `src/styles/`, and `src/components/`. Many predate the current conventions; don't retrofit them.
- **`src/components/` holds only `MapFrame`**: it is a thin wrapper that events have no reason to diverge on. Don't add more.
- **Scripts don't hardcode event values**: endpoint URLs and the like live in the event's `_config/` and are passed as arguments.

CSS and accessibility conventions are in `.claude/rules/`.

## Testing

There is no automated test framework. Verify with `pnpm run check` (Biome + astro check), `pnpm run build`, and a look at the page in a browser.
