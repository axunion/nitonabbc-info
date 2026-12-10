---
name: create-event
description: Create a new event page under src/pages/{year}/{month}/. Use when asked to add or create an event page, e.g. "イベントページを作って" or "新しいイベントを追加".
---

# Event Page Creation

Each event gets its own look. The recurring failure is a page that reads as a clone of the previous event, so settle the design direction with the user before writing any code.

## 1. Gather information

Skip whatever the user has already provided.

- **Facts**: year/month, event name, dates and times, venue, overnight or day-only, and, where applicable, speaker, fee, registration link and deadline. Never invent facts: if the user wants to start without them, use obvious placeholders and list them in the final report.
- **Design direction**: always ask, even when the request seems clear. With AskUserQuestion, offer a few concrete directions in Japanese drawn from this event's theme and audience. Each one should describe shape language, typography, decoration, and color together, not color alone.

## 2. Build

Work on a branch named `event/{year}-{month}`.

- **Past events are for information structure only**: which sections exist, their order, and what each one holds. Write the copy, layout, components, and styles fresh, without copying text, `<style>` blocks, or component files.
- **Mobile-first**: most visitors open the page on a phone from a shared link. Build the phone layout first and add `min-width` queries for wider screens.
- **Color**: keep to one deliberate accent alongside the brand color; extra accents have read as clutter rather than special. For dark themes, also set `color-scheme: dark`.
- Follow `.claude/rules/css.md` and `.claude/rules/a11y.md`; read both before starting.

Typical sections:

- **Overnight**: hero with theme verse, overview (dates, venue, speaker, fee), speaker introduction, timetable per day, recreation, registration with deadline, other (partial attendance, packing list, access, contact)
- **Day-only**: hero, overview, registration, access and contact; no timetable

## 3. Verify

- Compare the result with the most recent past event. If it differs mainly in color, rework it.
- Run `pnpm run check` and `pnpm run build`, and look at the rendered page at phone and desktop widths.

Report the page URL under `pnpm run dev`, the remaining placeholders, and the assets the user still needs to supply.
