## 2025-05-14 - Fixing non-descriptive links and cross-language navigation
**Learning:** In multilingual Markdown repositories, accessibility anti-patterns like "click here" often propagate through translations. Bulk replacements must be carefully scoped and verified to avoid breaking language-specific filenames (e.g., `README-ru.md` vs `README.md`) and ensuring relative path consistency.
**Action:** Use targeted grep searches for localized anti-patterns and always verify navigation links after normalizing paths from absolute to relative.
