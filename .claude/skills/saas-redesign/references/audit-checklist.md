# Audit checklist

Run during the Audit step, before proposing anything. Record counts and file names; the proposal
should quote them.

## 1. Layout and navigation
- [ ] Where is the nav rendered (root `App.vue` or a layout component)? List its items and their source (hard-coded, router `routes`, i18n).
- [ ] Which routes exist but are not in the nav, and vice versa?
- [ ] Any nav label hard-coded while the others use i18n? (fix during the move, do not add new hard-coded strings)
- [ ] Active-state logic: `active-class` / `$route.path ===` checks to replace with `router-link` classes.
- [ ] Sticky or fixed elements whose `top` offset assumes the old header height (filter bars, toolbars, modals). Each must be re-anchored.
- [ ] Components embedded in the header (profile menu, language switcher, notifications): where do they go (sidebar footer or top bar)?

## 2. Styling system
- [ ] Is there already a CSS variable or token file? If yes, extend it instead of adding `tokens.css`.
- [ ] Global (non-scoped) styles vs scoped styles: which classes are global?
- [ ] Count hard-coded colours per file: `grep -c -E '#[0-9a-fA-F]{3,8}\b' <file>`.
- [ ] Count distinct spacing values (rem/px) used for padding, margin and gap.
- [ ] Classes re-declared in several files (typical: `.page-header`, `.card`, `.card-header`, `.stat-card`, `.badge`, table styles). Keep one global definition built on tokens and delete the copies.
- [ ] Files with no scoped block, or one-off layouts that fight the shared classes.
- [ ] Project design rules (CLAUDE.md, README, design system): palette, "no emojis", chart style. These override this skill's defaults.

## 3. Constraints to preserve
- [ ] Routes, props, emits, API calls, i18n keys: unchanged.
- [ ] Accessibility already present (labels, roles, focus handling): not regressed.
- [ ] Dark mode or theming already supported? If so, tokens need dark values too.
- [ ] Project rules about who edits `.vue` files (a dedicated agent, mandatory review).

## Mapping tables (fill in during the audit)

### Colours
| Found in code | Token |
|---|---|
| page background (#f8fafc or similar) | `--color-bg` |
| card / panel white | `--color-surface` |
| hairline borders (#e2e8f0) | `--color-border` |
| body text (#0f172a) | `--color-text` |
| secondary text (#64748b) | `--color-text-muted` |
| primary blue (#2563eb or similar) | `--color-accent` |
| light blue fills (#eff6ff, #dbeafe) | `--color-accent-soft` / `--color-info-soft` |
| green, yellow, red status colours | `--color-success`, `--color-warning`, `--color-danger` (+ `-soft`) |

Colours with no clear match (chart series, one-off decorative values): leave them, and list them in the proposal.

### Spacing
Round to the nearest step: 0.25 = `--space-1`, 0.5 = `--space-2`, 0.75 = `--space-3`, 1 = `--space-4`, 1.25 = `--space-5`, 1.5 = `--space-6`, 2 = `--space-8`. Values like 0.625, 0.875 or 1.75 are drift: round them and mention it.

## Done criteria
- [ ] Every route renders inside the new shell with the correct active item.
- [ ] No sticky element overlaps another; no content hidden under the top bar.
- [ ] Shared classes defined once; no per-view copies of `.page-header` / `.card`.
- [ ] No hex colours left in touched files except the items listed as intentionally kept.
- [ ] Narrow width (about 375px): drawer opens, closes with backdrop and Escape, content does not scroll horizontally.
- [ ] Keyboard: Tab reaches every nav item with a visible focus ring.
- [ ] Build passes and the browser console is clean.
