## 2025-05-14 - [Mobile Menu Implementation]
**Learning:** In static HTML projects using hybrid Tailwind/manual styles, media queries for desktop view (min-width: 768px) should use '!important' on display rules (e.g., 'display: flex !important') to override '.hidden' classes that may be persisted by JavaScript menu logic.
**Action:** Always include a global '.hidden { display: none !important; }' rule and ensure desktop media queries use '!important' to override mobile-first hidden states.
