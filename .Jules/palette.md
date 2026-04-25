## 2025-01-24 - Accessibility Anti-patterns in Multilingual Repositories
**Learning:** Accessibility issues like non-descriptive links ("click here") and generic image alt text ("image") tend to propagate across translations in multilingual repositories. Fixing them only in the root English files leaves international users with a degraded experience.
**Action:** Always use global pattern searches (e.g., `grep -r`) across all localization directories (like `intl/`) to identify and fix accessibility anti-patterns consistently across all supported languages.
