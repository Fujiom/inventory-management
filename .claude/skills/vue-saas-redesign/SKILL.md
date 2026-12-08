---
name: vue-saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with a vertical left sidebar instead of a top nav bar, consistent spacing, and a polished professional look. Use this skill when asked to modernize, restyle, or redesign a Vue 3 app, move navigation to a sidebar, or give a dashboard a SaaS look.
---

# Vue 3 SaaS Redesign

Turns a Vue 3 app with a horizontal top nav into a SaaS-style shell: fixed left sidebar, slim page header, and a token-based design system for spacing, color, radius and shadow. It changes presentation only. Routes, data, API calls, i18n keys, and component logic stay exactly as they are.

Bundled files (relative to this skill folder):
- `assets/tokens.css`: design tokens (CSS variables)
- `assets/AppSidebar.vue`: reference sidebar component to adapt
- `references/checklist.md`: review and verification checklist

## Step 1: Discover (read-only, no edits yet)

Find out how the app is built before designing anything.

1. Read the project's `CLAUDE.md` files. Note any design system (palette, fonts, "no emojis"), and any rules about who edits `.vue` files (for example, a mandatory delegation to a `vue-expert` subagent).
2. Find the router: search for `createRouter`. List every route path and the label the current nav uses for it.
3. Read the root layout (`App.vue`): the current nav markup, what else lives in the header (language switcher, profile menu, filters), and its global `<style>` block.
4. Identify the styling approach: plain CSS or scoped styles, Tailwind, or a component library. Follow it. Do not introduce a second one.
5. Check for i18n (`t('...')` calls). Nav labels must keep using it.
6. Skim shared components (cards, modals, tables, buttons) to see how hard-coded their colors and spacing are.

## Step 2: Tell the user the plan

Before editing, list which files will change and what the new layout will be. Keep it short. If CLAUDE.md requires delegating `.vue` work to a subagent, do that for every `.vue` file you create or significantly modify.

## Step 3: Install the tokens

Copy `assets/tokens.css` into the app's global styles, or merge its variables into the existing global `<style>` or stylesheet.

- If the project already defines a palette, override the token values with the project's colors rather than using the defaults. The defaults are slate neutrals with a blue accent.
- Do not leave two competing palettes. Every new rule uses `var(--...)`.
- Spacing uses the 4px scale only: `--space-1` (4px) through `--space-12` (48px). No arbitrary values such as 13px or 0.7rem.

## Step 4: Build the shell

Replace the top nav with a two-column layout: `sidebar | content`.

**Sidebar** (fixed, `--sidebar-width`, full height):
- Top: brand (logo or company name, optional subtitle).
- Middle: one link per existing route, taken from the router routes found in Step 1. Use `router-link` so the active state comes from the router. Keep the existing i18n keys for labels. If a label is hard-coded, add an i18n key for it.
- Bottom: utilities that used to sit in the top bar (language switcher, profile menu).
- Adapt `assets/AppSidebar.vue`. Its props are `items` (`{ to, label }`) and its slots are `brand` and `footer`.

**Content area:**
- Slim sticky header with the page title or global controls (for example a filter bar). Remove the old top bar entirely.
- `<router-view>` inside a container with a max width and `--space-6` to `--space-8` padding.
- Keep modals, event handlers and refs in `App.vue` unchanged. Only restructure markup and styles.

**Responsive:** below 768px the sidebar becomes an off-canvas drawer opened by a hamburger button in the header, with an overlay that closes it. Content takes the full width.

**Accessibility:**
- `<nav aria-label="Main">`, `aria-current="page"` on the active link (`router-link` does this).
- A visible `:focus-visible` ring on every interactive element.
- Text contrast of at least 4.5:1, including the active and hover states.
- The drawer closes on Escape and after a navigation.

## Step 5: Apply consistency to shared surfaces

Replace hard-coded values with tokens for: page container, cards/panels, tables, buttons, inputs and selects, badges, and modals.

- Cards: `--color-surface`, 1px `--color-border`, `--radius-lg`, `--shadow-sm`, `--space-6` padding.
- Headings: one type scale from the tokens, with consistent weight.
- Spacing between sections: `--space-6` or `--space-8`, the same on every page.
- Do **not** rewrite large views wholesale. Change shared surfaces and obvious outliers only. Leave chart code, computed properties, API calls and data handling alone.

## Step 6: Verify

Follow `references/checklist.md`. At minimum:
- Run the app, open every route at desktop (about 1440px) and mobile (about 390px) widths.
- Confirm nav links, active state, filters and any language or profile controls still work.
- Check the browser console for new errors.
- Use the project's required browser-testing tool if CLAUDE.md names one. Otherwise take before and after screenshots.

## Rules

- No emojis in the UI. Use inline SVG icons or plain text.
- Add no new dependencies unless the project already uses them.
- Never touch data files, backend code, API clients or business logic.
- Do not commit credentials, internal hostnames, or private registry URLs. The repo may be public.
- If something in the app does not fit the sidebar pattern (nested routes, route guards, a layout that differs per page), stop and ask the user rather than guessing.
