# Palette's Journal - Critical UX/Accessibility Learnings

## 2023-07-28 - Link Accessibility & Syntactical Consistency in Multi-language Portals
**Learning:** In repositories serving as multi-language reference portals, non-descriptive links (such as "click here" or "here") severely impair screen reader navigation by stripping the destination of context. Additionally, recurring syntactical errors in Markdown (like reversed `(Text)[url]` links or unclosed brackets) break the rendering across multiple user agents, degrading the overall visual and functional experience.
**Action:** Replace uninformative phrases and reversed bracket links with fully-integrated descriptive anchor text. Ensure both the English root files and localized translations are thoroughly audited and corrected to maintain semantic excellence.
