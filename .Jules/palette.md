## 2024-05-15 - [Markdown Link Syntax Confusion]
**Learning:** In documentation-heavy repositories, common syntax errors like reversing Markdown link elements `(Text)[link.md]` can break navigation across multiple languages. This significantly degrades UX as users are unable to traverse the documentation as intended.
**Action:** Always audit documentation for standard syntax patterns, especially in internationalized content where errors might be copied across translations. Use automated search tools like `grep` to identify and `sed` to bulk-correct these patterns.
