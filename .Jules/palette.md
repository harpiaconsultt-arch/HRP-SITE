## 2025-05-14 - Accessible Service Selection in Contact Form
**Learning:** Groups of interactive buttons representing a choice should be semantically grouped with `<fieldset>` and `<legend>` to provide context for screen reader users. Additionally, using `aria-pressed` to indicate the active state of these buttons ensures that the selection is programmatically communicable, going beyond just visual styling.
**Action:** Always wrap selection button groups in a `<fieldset>` with a descriptive `<legend>`, and manage their `aria-pressed` state in JavaScript when toggling selections.
