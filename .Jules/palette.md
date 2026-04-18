## 2025-05-14 - Consistency in Multilingual Accessibility
**Learning:** Accessibility anti-patterns like "click here" and link structure errors often propagate across localized files in multilingual repositories. Fixing them only in the root files leaves non-English users with a suboptimal or broken experience.
**Action:** Always perform global pattern searches across all localization directories (e.g., `intl/`) to ensure accessibility and link integrity improvements are applied consistently.

## 2025-05-14 - Relative Paths in Localized Documentation
**Learning:** Localized files in subdirectories are highly susceptible to broken navigation if they use absolute-style paths (e.g., starting with `/`) or inconsistent relative paths.
**Action:** Prioritize and verify relative paths (e.g., `../[lang]/...`) in localized documentation to ensure portability and reliable navigation between translations.
