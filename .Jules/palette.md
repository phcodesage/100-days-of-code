# Palette's Journal

## 2025-05-14 - Multi-language Accessibility Audit
**Learning:** Accessibility anti-patterns like "click here" and generic image alt text tend to propagate across all translations in a localized repository. Additionally, absolute-style paths (e.g., starting with /intl/) in localized subdirectories are fragile and often lead to broken navigation when the project is hosted in different environments.
**Action:** Use global regex searches (grep) across all translation directories to identify and fix accessibility issues and normalize all cross-file links to use relative paths for better portability.
