# Palette's Journal - UX & Accessibility Learnings

## 2025-05-10 - Markdown Link Syntax & Accessibility in Core Rules
**Learning:** Reversed link syntax like `(Log)[log.md]` renders as plain unclickable text, breaking navigation in Markdown files. Non-descriptive anchor text like "click here" hurts screen reader accessibility.
**Action:** Replace reversed Markdown link syntax with `[log](log.md)` or `[Log](log.md)` and rewrite links to be descriptive (e.g. `[View my progress in the log](log.md)`).
