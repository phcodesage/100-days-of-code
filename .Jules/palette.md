# Palette's UX Journal

## 2025-05-14 - [Link Accessibility and Descriptive Anchors]
**Learning:** Using "click here" or "here" as link text is poor for accessibility and UX. It provides no context for screen reader users and is less scannable for all users. When fixing these, it's often better to rewrite the surrounding sentence to integrate the link naturally (e.g., "Also, here is an [invite link to the Slack channel](...)") rather than just replacing the anchor text.
**Action:** Always audit for non-descriptive link text and prioritize descriptive, integrated anchors.

## 2025-05-14 - [Markdown Syntax Errors in Translations]
**Learning:** This repository frequently contains reversed Markdown link syntax (e.g., `(Log)[log.md]`) in localized files, likely due to translation errors or unfamiliarity with Markdown. These broken links significantly degrade the user experience.
**Action:** When auditing localized documentation, specifically look for `(Text)[link.md]` patterns and correct them to `[Text](link.md)`.
