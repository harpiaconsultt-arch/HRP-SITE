## 2025-05-14 - Semantic Button Groups
**Learning:** Generic button groups used for selection (like service types) lack semantic context and state for screen readers. Using `<fieldset>` and `<legend>` provides the necessary grouping label, while `aria-pressed` ensures the selection state is programmatically detectable.
**Action:** Always wrap selection-based button groups in semantic `<fieldset>`/`<legend>` elements and synchronize visual 'selected' states with `aria-pressed` attributes.
