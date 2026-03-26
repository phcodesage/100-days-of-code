## 2025-01-24 - Multilingual Accessibility Audit
**Learning:** Accessibility anti-patterns like "click here" and generic "![image]" alt text frequently propagate across localized files in multilingual repositories. Relying on simple file-by-file edits is insufficient; a global pattern search using `grep` is necessary to ensure consistent UX improvements across all translations.
**Action:** Use recursive `grep` to identify common non-descriptive phrases and generic image tags in all documentation and localization directories (`intl/`) before implementing fixes.
