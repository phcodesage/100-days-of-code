# Palette's Journal - Critical UX/Accessibility Learnings

## 2026-03-06 - Accessible Link Descriptiveness in Root Files
**Learning:** Screen reader users and general users benefit immensely from descriptive link text. Using non-descriptive text like "click here" or raw Markdown syntax errors like `(Log)[log.md]` hampers accessibility and disrupts reading flow.
**Action:** Audit and update root files to use `[View my progress in the log](log.md)` and correct the reversed Markdown link syntax to `[log](log.md)`.
