## 2026-04-20 - Accessibility: Descriptive Link Text
**Learning:** Using non-descriptive link text like 'click here' is a common accessibility anti-pattern that hinders screen reader users and reduces the clarity of the interface. This issue often propagates across translations in multilingual repositories.
**Action:** Always replace 'click here' with descriptive phrases that clearly indicate the link's destination (e.g., 'View my progress in the log'). Use global pattern searches (grep) across all translation directories to ensure consistency.

## 2026-04-20 - UX: Consistent Navigation Links
**Learning:** Broken or inconsistent navigation links (e.g., linking to an FAQ instead of a README, or using absolute instead of relative paths) disrupt the user flow and make the documentation harder to navigate, especially in localized versions.
**Action:** Verify all cross-language navigation links point to the correct files and use relative paths to ensure portability and correct resolution in different environments.
