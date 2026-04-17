## 2025-04-17 - Global Accessibility and Link Normalization
**Learning:** In multilingual repositories, accessibility anti-patterns (like "click here") and relative path errors often propagate across all translations. Bulk fixes are effective but can inadvertently corrupt external URLs if the replacement patterns are too broad (e.g., replacing "intl/" with "../" affecting "http://website.com/intl/").
**Action:** When performing repository-wide cleanup, use precise patterns and verify localized content remains correctly translated and external links remain intact.
