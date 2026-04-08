## 2025-05-14 - Consistency in Accessibility across Localizations
**Learning:** In multilingual repositories, accessibility anti-patterns like "click here" often propagate across all translations. Even when some files are localized, they may still contain English anti-patterns or their direct translations, both of which degrade the experience for screen reader users.
**Action:** When fixing accessibility issues, use global pattern searches (e.g., `grep -r`) across all translation directories (`intl/`) to ensure the fix is applied consistently in every supported language.
