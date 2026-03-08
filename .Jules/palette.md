# Palette's Journal

Critical UX and accessibility learnings.

## 2025-05-14 - Consistency in Translation Accessibility
**Learning:** When a repository provides multiple localized versions of documentation, accessibility anti-patterns like "click here" and syntax errors often propagate across all languages. Fixing them requires a global search for patterns beyond just the primary language.
**Action:** When identifying a UX/a11y issue in a multilingual repo, always use grep to check for the same pattern in the `intl/` directory or equivalent localization folders.
