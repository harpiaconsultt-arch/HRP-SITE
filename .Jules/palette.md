## 2025-05-22 - Accessibility and Semantic Audit
**Learning:** The landing page lacks several key accessibility features required for a "delightful" and inclusive experience:
- A "Skip to Content" link is essential for keyboard and screen reader users to bypass the fixed header.
- The contact form uses a `div` for service selection instead of a semantic `fieldset` and `legend`, making it harder for assistive technologies to understand the grouping.
- Interactive elements lack clear, high-contrast `:focus-visible` styles, which are critical for keyboard navigation.

**Action:**
- Implement a "Skip to Content" link targeting the `<main>` element.
- Refactor the service selection into a `<fieldset>` with a `<legend>` and use `aria-pressed` for selection states.
- Add global `:focus-visible` styles to `index.css` using the project's secondary color (`--color-cta-green`) for consistent feedback.
