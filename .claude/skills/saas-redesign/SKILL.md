---
name: saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with a vertical left sidebar instead of a top nav bar, a shared design-token system, consistent spacing and a polished professional look. Use when asked to modernize, restyle or "SaaS-ify" a Vue 3 app, move navigation to a sidebar, or fix inconsistent spacing and styling across views.
---

# SaaS redesign (Vue 3)

Turns a Vue 3 + vue-router app with a top navigation bar into a SaaS-style layout: left sidebar,
sticky top bar for page-level controls, design tokens, consistent spacing. The workflow is
**audit, propose, confirm, apply, verify**. Never edit application code before the user confirms the proposal.

Bundled resources (in this skill's folder):
- `assets/tokens.css`: design tokens (colours, spacing scale, radius, shadows, layout sizes).
- `assets/AppSidebar.vue`: data-driven, collapsible, responsive sidebar.
- `assets/AppShell.example.vue`: shell layout (sidebar, sticky top bar, content area).
- `references/audit-checklist.md`: audit checks, colour/spacing mapping tables, done criteria.

These are templates: adapt names, routes, icons and labels to the target app, do not copy blindly.

## 1. Discover
Read, do not change:
- Router file (routes) and the root layout (`App.vue` or a layout component) with the current nav.
- Where the nav, language switcher, profile menu and filter/toolbars live.
- Global vs scoped styles; any existing CSS variables.
- i18n usage (how nav labels are translated).
- Project rules: `CLAUDE.md`, README, design-system docs. Rules found there (palette, "no emojis", chart style, who may edit `.vue` files) take priority over this skill's defaults.

## 2. Audit
Work through `references/audit-checklist.md`. Collect real numbers (hard-coded colours per file, duplicated shared classes, spacing drift, sticky offsets tied to the old header, hard-coded nav labels).

## 3. Propose (stop here for confirmation)
Present a short plan, not a diff:
- Sidebar items (from the router), grouping, and where profile / language / filters go.
- Token plan: reuse the project's palette if it has one; otherwise `assets/tokens.css` defaults.
- Shared classes to unify (page header, card, stat card, table, badge) and which per-view copies get removed.
- Files to touch, and anything intentionally left alone (chart colours, one-off values).
- Risks: sticky offsets, modals, i18n gaps.

Ask the user to confirm or adjust. Do not continue without an explicit yes.

## 4. Apply
In this order, keeping each step buildable:
1. **Tokens**: add `tokens.css` (or extend the existing variables) and import it once, first, in the entry file.
2. **Shell**: replace the top-nav layout with the sidebar shell from `assets/AppShell.example.vue`. Filters and page-level controls move to the sticky top bar; remove every `top:` offset that assumed the old header.
3. **Sidebar**: adapt `assets/AppSidebar.vue` with the app's real routes, icons (the app's own style, inline SVG unless the project has an icon set), and `translate` function. Use `router-link` active classes instead of manual path checks.
4. **Shared styles**: define page header, card, stat grid, table and badge once, on tokens; delete per-view duplicates.
5. **Per-view cleanup**: replace hard-coded colours and spacing with tokens using the mapping tables. Do not restyle chart series colours unless asked.

Rules while applying:
- Keep routes, props, emits, API calls and i18n keys unchanged. If a nav label was hard-coded while others use i18n, route it through i18n and add the key to every locale file.
- If the project mandates a specific agent for `.vue` edits (for example a `vue-expert` agent), delegate the `.vue` work to it.
- Follow the project's rules: for example no emojis in the UI, Composition API, scoped styles.
- Add a short comment for any non-obvious layout logic (sticky anchoring, z-index choices, drawer behaviour).
- Do not commit unless asked. Prefer working on a branch.

## 5. Verify
- Build passes (`npm run build`) and the dev server starts (check the project's required Node version).
- Visit every route: correct active item, no overlap between sticky regions, no content hidden.
- Narrow width (about 375px): drawer opens and closes (backdrop, Escape), no horizontal scroll.
- Keyboard: Tab reaches every nav item with a visible focus ring.
- Browser console is clean. If a browser tool is unavailable, say so and give the user a manual checklist instead of claiming it was checked.
- Grep touched files for leftover hex colours and report what remains and why.
- Finish with the audit's "Done criteria" and a short summary: what changed, what was intentionally left, anything needing a decision.
