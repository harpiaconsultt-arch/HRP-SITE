## 2026-06-26 - Keyboard Focus Visibility
**Learning:** Global focus indicators are essential for keyboard navigation, but standard browser outlines often lack sufficient contrast on dark-themed landing pages. Using a high-contrast (WCAG AA) color specifically with `:focus-visible` ensures accessibility for power users without introducing visual noise for mouse users.
**Action:** Always implement a high-contrast `:focus-visible` rule in the global style block, preferably using a brand-compliant color like emerald-600 (#059669).
