## 2025-05-14 - Globalizing Accessibility Fixes in Multilingual Repositories
**Learning:** Accessibility anti-patterns like "click here" and "here" links often propagate across translations when a repository is localized. Fixing these in the source language alone leaves non-descriptive links for international users.
**Action:** Use global pattern searches (`grep -r`) in localization directories (like `intl/`) to identify and fix these consistently across all supported languages using established descriptive patterns.
