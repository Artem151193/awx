## 2024-06-24 - Missing ARIA Labels on Icon-only Buttons
**Learning:** Found multiple instances where PatternFly `<Button>` components used solely with icons (like `<DesktopIcon />` or `<QuestionCircleIcon />`) lacked accessible names.
**Action:** Always ensure `aria-label` is applied to `<Button>` components containing only icons, and use Lingui `i18n._(t\`...\`)` for proper localization.
