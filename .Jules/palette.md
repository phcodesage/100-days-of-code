## 2025-05-14 - [Accessibility & Documentation Polish]
**Learning:** Accessibility anti-patterns like "click here" and generic image alt text often propagate across translations in documentation-heavy repositories. Additionally, UI artifacts from logging tools (e.g., "Cancel changes") can inadvertently persist in Markdown logs.
**Action:** Use global pattern searches (`grep`) across all translation directories (`intl/`) to identify and replace non-descriptive links and generic alt text. Periodically audit logs for UI interaction artifacts.
