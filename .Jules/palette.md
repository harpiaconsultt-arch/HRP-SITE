## 2024-05-24 - Hybrid Landing Page Accessibility
**Learning:** In projects where a large static `index.html` serves as the primary landing page alongside a modern React app, baseline accessibility features (skip links, global focus states) must be implemented directly in the static entry point to ensure they are available immediately upon load, even before the framework hydrates.
**Action:** Always audit the static entry point (`index.html`) for 'Skip to Content' and focus visibility, regardless of the complexity of the React/Vue components used elsewhere.

## 2024-05-24 - Non-intrusive Focus States
**Learning:** Using `:focus-visible` instead of `:focus` allows for high-contrast accessibility indicators (like a 2px emerald-600 ring) that only appear for keyboard users, avoiding visual clutter for mouse users while maintaining WCAG AA compliance.
**Action:** Prefer `:focus-visible` for global focus ring overrides to respect different user interaction modes.
