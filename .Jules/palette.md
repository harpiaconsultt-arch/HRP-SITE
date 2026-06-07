## 2026-06-07 - [Immediate Accessibility in Hybrid Architectures]
**Learning:** In hybrid projects where a large static 'index.html' serves as the primary landing page while a modern framework is being integrated, baseline accessibility (skip links, focus states) must be applied to the static entry point to provide immediate value. Global ':focus-visible' styles and 'Skip to Content' links are often missing in legacy-style landing pages.
**Action:** Always audit the 'index.html' entry point for keyboard accessibility first, as it typically remains the live production face during migrations.
