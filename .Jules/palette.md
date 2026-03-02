## 2025-05-14 - Descriptive Link Text for Accessibility
**Learning:** Non-descriptive phrases like "click here" or "here" fail to provide context for screen reader users and hinder navigation. Descriptive link text improves both accessibility and SEO.
**Action:** Always use descriptive text that explains the destination or purpose of the link.

## 2025-05-14 - Relative Link Patterns in Translations
**Learning:** In repositories with a nested `intl/` structure, localized documentation often contains broken relative links because they incorrectly retain the `intl/` prefix or use absolute-style paths (e.g., `/intl/...`).
**Action:** When working in translation subdirectories, verify that all internal links use correct relative paths (e.g., `../[lang]/...`) and do not point to their own parent directory incorrectly.
