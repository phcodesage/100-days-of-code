# Palette's Journal - Critical UX/Accessibility Learnings

## 2024-07-22 - [Fixing link formatting and non-descriptive link text]
**Learning:** Link texts like "click here" are not descriptive and violate WCAG accessibility guidelines because screen reader users navigating by links alone won't understand their context. Furthermore, reversed Markdown link syntax like `(Log)[log.md]` breaks rendering entirely.
**Action:** Replace all occurrences of "click here" and reversed link syntax in rule files and README files with properly formatted descriptive links (e.g. `[View my progress in the log](log.md)` or `[log](log.md)`).
