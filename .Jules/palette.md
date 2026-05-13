## 2024-05-24 - Global Link Descriptiveness and Path Normalization
**Learning:** Accessibility improvements like replacing "click here" must be localized to be effective for non-English speakers. Additionally, localized READMEs in subdirectories (like `intl/`) are highly sensitive to broken links if they use absolute-style paths; relative paths (`../[lang]/...`) are more robust for cross-language navigation.
**Action:** Always verify that link text is localized in translation directories and normalize paths to be relative to the specific language subfolder.
