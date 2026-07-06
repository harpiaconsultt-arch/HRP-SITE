## 2026-06-26 - [Skip to Content Link]
**Learning:** In hybrid projects with large static 'index.html' landing pages, baseline accessibility (skip links, focus states) must be applied directly to the static entry point as it remains the primary user interface during modern framework migrations. Using emerald-600 (#059669) ensures WCAG AA compliance against dark backgrounds where emerald-500 fails.
**Action:** Always include a skip-to-content link in the primary static entry point and use high-contrast emerald-600 for focus rings and accessibility-specific interactive elements.
