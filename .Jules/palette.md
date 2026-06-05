## 2025-05-14 - [Link Descriptiveness and Syntax Polish]
**Learning:** Non-descriptive link text like "click here" is a common accessibility anti-pattern. Additionally, copy-paste artifacts from the GitHub UI (like "Cancel changes") can clutter logs, and reversed Markdown link syntax `(Text)[url]` is a recurring bug in documentation.
**Action:** Always audit for "click here" patterns and stray UI text when reviewing Markdown files. Ensure link syntax follows `[Text](url)` and provide descriptive anchor text.
