## 2025-05-14 - Global Accessibility Audit for Multilingual Repositories
**Learning:** Accessibility anti-patterns like "click here" and generic alt text often propagate across all localized versions of documentation. Relying on localized filenames alone is insufficient as some translations may use English filenames or different suffixes.
**Action:** Use global regex searches (grep) for common non-descriptive phrases across all directories (e.g., `intl/`) to ensure accessibility is maintained consistently across all supported languages.
