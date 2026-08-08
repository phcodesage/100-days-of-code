# Palette UX & Accessibility Journal

## 2026-08-02 - Descriptive integrated link flow
**Learning:** Simply replacing anchor text of inline links (like "here") can sometimes lead to grammatical redundancy or awkward phrasing. Rewriting the surrounding sentence structure to seamlessly integrate the descriptive link maintains a natural grammatical flow.
**Action:** When improving link descriptiveness, audit and update the surrounding sentence to ensure proper flow and avoid awkward combinations like "Also, an [invite link to the Slack channel](url) is here".

## 2026-08-02 - Correcting reversed Markdown link syntax
**Learning:** Reversed Markdown link syntax, such as using `(Text)[url]` instead of `[Text](url)`, is a common issue in documentation repository files and localized documents, completely breaking the rendering of hyperlinks.
**Action:** Ensure Rule 4 in rules files is formatted with `[log](log.md)` rather than `(Log)[log.md]`.
