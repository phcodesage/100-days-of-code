## 2025-05-14 - [Link Accessibility in Multilingual Repositories]
**Learning:** In multilingual repositories, accessibility anti-patterns (e.g., 'click here') often propagate across translations. They may remain in the original language even within localized files if the template was partially translated or cloned.
**Action:** Use global pattern searches (grep) across all localization directories (e.g., `intl/`) to identify and fix these anti-patterns consistently. Ensure the replacements are appropriately localized to maintain the value for non-English speakers.
