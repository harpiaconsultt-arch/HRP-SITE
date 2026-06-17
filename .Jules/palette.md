## 2026-06-17 - Semantic Service Selection
**Learning:** Using `<fieldset>` and `<legend>` for groups of interactive selection buttons (chips) provides critical semantic context for screen readers that a generic `div` lacks. Combining this with the `aria-pressed` attribute allows assistive technologies to programmatically communicate the "selected" state, which CSS classes alone cannot do.
**Action:** Always group related interactive selection elements using `<fieldset>` and use `aria-*` attributes to reflect visual state changes.
