---
paths:
  - "**/*.css"
  - "**/*.astro"
---

# CSS Conventions

- **Colors come from palette tokens** (`src/styles/palette.css`), never literal hex/rgb/hsl. Sole exception: decorative gradients needing alpha or hues the palette lacks. Derive them with `color-mix()` from tokens where possible; otherwise comment why the literal is needed.
- **The theme variables in `src/styles/global.css` are a fixed set.** An event overrides them only in its `_styles/variables.css`, listing only values that differ from the defaults. Don't add new ones; use palette tokens directly in components.
- **An unimported `variables.css` fails silently**: the page just renders in the default colors. Single-page events import it in `index.astro`; multi-page events import it once in a `_layouts/Layout.astro` wrapper that every page uses.
- **Keep styles in scoped `<style>` blocks.** Use `<style is:global>` only for deliberate page-level overrides such as the `.viewport` background. No `!important`.
