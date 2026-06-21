## 2026-06-21 - [Accessibility] Grouping and ARIA State for Button Selections
**Learning:** For interactive button groups used as form selections, using `<fieldset>` and `<legend>` provides necessary semantic context for screen readers. Combining this with `aria-pressed` ensures the selection state is programmatically communicated, which is critical when buttons don't have traditional form input behavior.
**Action:** Always wrap custom button-based selection groups in a fieldset/legend and manage `aria-pressed` state via JavaScript.

## 2026-06-21 - [UX] High-Contrast Focus Indicators
**Learning:** Default browser focus rings often lack sufficient contrast against dark or complex backgrounds. Using `:focus-visible` with a brand-consistent but high-contrast color (like emerald-600) ensures accessibility for keyboard users without adding visual noise for mouse users.
**Action:** Implement global `:focus-visible` styles using high-contrast variables for all interactive elements.
