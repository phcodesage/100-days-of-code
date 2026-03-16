## 2024-05-23 - Accessibility Anti-patterns in Multilingual Documentation
**Learning:** Accessibility anti-patterns like non-descriptive link text ("click here") and missing image alt text ("![image]") often propagate across translations when a repository grows through localization.
**Action:** Always perform a global search for these patterns (e.g., `grep -r "click here"`) when working on documentation-heavy repositories, and ensure fixes are applied consistently across all language folders.
