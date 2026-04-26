## 2025-05-15 - [Consistency in Multilingual Accessibility]
**Learning:** Accessibility anti-patterns like "click here" and generic alt text often propagate across translations in a documentation-heavy repo. Simple string replacement can lead to grammatical redundancy (e.g., "here is a [descriptive link](...) link").
**Action:** Use global pattern searches (grep) to identify these across all localization directories and verify the surrounding context to ensure grammatical correctness when applying descriptive link text.
