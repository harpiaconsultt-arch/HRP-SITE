## 2025-05-15 - Improving Accessibility and Contrast in Forms
**Learning:** The brand's primary color Emerald 500 (#10b981) has insufficient contrast (2.5:1) against white text, failing WCAG AA. Additionally, grouped choice buttons lack semantic context for screen readers when implemented as simple lists.
**Action:** Use Emerald 600 (#059669) for interactive elements to ensure 4.5:1 contrast ratio. Wrap related choice buttons in a `<fieldset>` with a `<legend>` and use `aria-pressed` to programmatically communicate selection state.
