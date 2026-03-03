## 2024-05-24 - Accessibility and Consistency in Translations

**Learning:** Translations often lag behind in accessibility and path consistency. Non-descriptive link text (e.g., "click here") and broken relative paths are common patterns when new files are added to a translation subdirectory. Screen readers rely on descriptive link text, and link rot significantly degrades the user experience for non-English users.

**Action:** When working with multilingual documentation, perform a cross-language search for accessibility anti-patterns (like "click here") and verify that all relative paths in translation headers correctly account for the subdirectory nesting level (e.g., using `../` instead of `intl/`).
