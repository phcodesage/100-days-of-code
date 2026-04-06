## 2025-05-14 - Improve link accessibility in documentation
**Learning:** In multilingual repositories, accessibility anti-patterns (e.g., 'click here') and non-descriptive links often propagate across translations and root documentation, creating a poor experience for screen reader users.
**Action:** Use global pattern searches (grep) in both root and localization directories (like 'intl/') to identify and fix these consistently. Ensure that when moving link text, the surrounding prose remains grammatically correct in the target language.
