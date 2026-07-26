## 2024-07-26 - Add ARIA labels to icon-only buttons
**Learning:** Found several icon-only buttons across components (History, Chat, SearchForm) that relied purely on visual icons or title tooltips, which are insufficient for screen readers.
**Action:** Always add descriptive `aria-label` attributes to icon-only buttons for better accessibility.
