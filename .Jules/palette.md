
## 2024-06-26 - PatternFly Tooltip Icon Buttons Accessibility
**Learning:** When using PatternFly, wrapping an icon-only `<Button>` component in a `<Tooltip>` does not automatically pass the tooltip's descriptive text down to the button as an accessible label for screen readers. This leaves the button with no accessible name.
**Action:** Always provide an explicit `aria-label` attribute directly on icon-only `<Button>` components, even when they are wrapped in a `<Tooltip>`. Additionally, apply `role="button"` and an `aria-label` to clickable icons (like close icons) if they are acting as a button but aren't actual `<button>` elements.
