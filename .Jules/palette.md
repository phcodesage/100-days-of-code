## 2025-04-13 - Accessibility Anti-pattern Propagation in Multilingual Repos
**Learning:** In documentation-heavy repositories with many translations, accessibility anti-patterns like non-descriptive "click here" links and generic image alt text ("![image]") tend to propagate across all localized files. These patterns are often copied from the original source and never updated.
**Action:** When fixing accessibility issues in root documentation, always perform a global grep search across all translation directories (e.g., `intl/`) to identify and fix the same patterns consistently.
