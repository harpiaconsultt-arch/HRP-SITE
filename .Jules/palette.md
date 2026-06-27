## 2026-06-27 - Improving Semantics for Custom Button Selection

**Learning:** When using custom buttons to behave like radio buttons (e.g., service selection in a contact form), it's crucial to provide semantic context using `<fieldset>` and `<legend>`. Additionally, `aria-pressed` should be used on the buttons to programmatically communicate their selection state to screen readers.

**Action:** Wrap custom button groups in a `<fieldset>` with a descriptive `<legend>`. Use JavaScript to manage the `aria-pressed` attribute, ensuring only one button (in a single-select context) has `aria-pressed="true"` at any time.

## 2026-06-27 - Enhancing Keyboard Navigation with Skip Links

**Learning:** For long landing pages with fixed headers and extensive navigation, keyboard users benefit significantly from a "Skip to Content" link. This link must be the first focusable element in the DOM and should be visible only when focused.

**Action:** Add a skip link as the first child of the `<body>` tag. Style it to be off-screen by default and move it into view on `:focus`. Ensure it targets a unique ID (e.g., `#main-content`) on the primary content container.
