## 2025-06-26 - [Accessibility & Form Semantics]
**Learning:** Using `<fieldset>` and `<legend>` for custom selection button groups provides essential semantic context for screen reader users, making independent interactive elements understandable as a single choice set. Combining this with `aria-pressed` ensures that the selection state is programmatically communicated, not just visually.
**Action:** Always wrap groups of interactive selection buttons in a `<fieldset>` with a descriptive `<legend>` and use ARIA attributes like `aria-pressed` or `aria-checked` to reflect the UI state.
