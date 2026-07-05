## 2026-07-05 - Skip to Content link for accessibility
**Learning:** Skip links for pages with fixed headers should use fixed positioning and a high z-index (e.g., 10000) to ensure they are visible when focused; using emerald-600 ensures WCAG AA compliance.
**Action:** Implement skip links as the first focusable element in the DOM and style them to be visible only on focus using fixed positioning at the top of the viewport.
