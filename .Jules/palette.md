## 2025-01-24 - Accessibility Anti-patterns in Multilingual Repositories
**Learning:** Accessibility anti-patterns like "click here" and generic "image" alt text often propagate across translations when a repository is localized by different contributors who might follow the original English template literally.
**Action:** When fixing accessibility issues in the root documentation, always use global searches (like `grep`) in localization directories (e.g., `intl/`) to identify and fix the same patterns consistently across all languages.
