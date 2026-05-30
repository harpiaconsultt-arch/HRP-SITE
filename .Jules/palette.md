## 2025-05-15 - [Skip to Content Link Implementation]
**Learning:** In hybrid applications where static HTML serves as the entry point but React handles complex routing, the static entry point often lacks basic accessibility features like skip links. Adding a skip link directly to the static HTML ensures that keyboard and screen reader users can bypass redundant navigation even before the React bundle is fully hydrated.

**Action:** Always check the main entry point (index.html) for a skip-to-content link, especially in SEO-heavy or landing page environments. Ensure the target element has `tabindex="-1"` to be programmatically focusable across all browsers.
