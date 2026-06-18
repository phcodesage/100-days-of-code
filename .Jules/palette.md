## 2025-05-14 - Markdown Syntax Audit & Log Polish
**Learning:** Documentation-heavy repositories often contain recurring Markdown syntax errors such as reversed link syntax `(Text)[link.md]` and missing brackets, especially in translations. Additionally, user-submitted logs can contain UI artifacts like "Cancel changes" after image links, likely from copy-pasting the GitHub web editor's output.
**Action:** Audit documentation for reversed link syntax and missing brackets using regex. Specifically check log files for "Cancel changes" artifacts near image tags to improve visual polish.
