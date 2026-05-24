## 2025-05-14 - Accessible Skip Links and Semantic Form Groups
**Learning:** Skip links on pages with fixed headers require `fixed` positioning and a high `z-index` to remain visible when focused. Additionally, interactive button groups for selection should be wrapped in `<fieldset>` with a `<legend>` and use `aria-pressed` to communicate state to screen readers.
**Action:** Always implement skip links with explicit positioning if a fixed header exists, and prefer semantic fieldsets over generic divs for categorized selection controls.
