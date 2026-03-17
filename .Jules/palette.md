## 2025-05-14 - Consistency in Multilingual Accessibility
**Learning:** Accessibility anti-patterns, such as non-descriptive 'click here' links and generic image alt text, frequently propagate across translations in multilingual repositories. Fixing them in one language without checking others leads to an inconsistent and exclusionary user experience.
**Action:** When identifying a documentation-based accessibility issue, use global search (grep) across all localization directories (e.g., `intl/`) to ensure the fix is applied consistently in all supported languages.
