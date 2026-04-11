## 2025-05-14 - Accessibility Anti-patterns in Translations
**Learning:** In multilingual repositories, accessibility anti-patterns like non-descriptive link text ("click here") often propagate across all translated versions, sometimes even retaining the original language's text within a localized file.
**Action:** Always perform global pattern searches (grep) across all localization directories (like 'intl/') to identify and fix these accessibility issues consistently across the entire codebase.
