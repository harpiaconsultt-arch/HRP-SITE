## 2026-06-26 - Mobile Navigation Resilience
**Learning:** In hybrid static/React projects, mobile-only interactive states (like an active dropdown menu) can persist and break the layout when the viewport is resized to desktop if they aren't explicitly scoped or reset.
**Action:** Always scope `.mobile-nav-active` styles within a `@media (max-width: 767px)` block and implement a window `resize` listener in JavaScript to close the mobile menu and reset ARIA states when transitioning to desktop widths (>= 768px).
