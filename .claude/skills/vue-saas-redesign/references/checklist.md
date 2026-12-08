# Redesign checklist

Run through this after the redesign. Fix anything that fails before reporting done.

## Layout
- [ ] Sidebar is on the left, full height, and stays in place while the page scrolls.
- [ ] The old top nav bar is gone. No leftover `.top-nav` or `.nav-tabs` markup or CSS.
- [ ] Every route that was in the old nav has a sidebar link, in the same order, with the same label (or i18n key).
- [ ] The active route is highlighted, including after a page reload on a non-home route.
- [ ] Controls that lived in the old top bar (language switcher, profile menu, filters) still exist and work.
- [ ] Content has a consistent max width and padding on every page.

## Consistency
- [ ] Shared surfaces (cards, tables, buttons, inputs, badges, modals) use tokens, not hard-coded hex values or random pixel spacing.
- [ ] Spacing values come from the 4px scale only.
- [ ] One card style, one heading scale, one button style across all pages.
- [ ] No second palette: existing project colors were mapped into the tokens.

## Behavior (nothing should have changed)
- [ ] Data loads on every page, and filters still change the data.
- [ ] Modals open and close. Forms and buttons fire the same actions as before.
- [ ] Language switching still updates all text, including the sidebar labels.
- [ ] No data, API client, or backend files were modified (check the changed-file list).

## Responsive and accessibility
- [ ] At about 390px wide: the sidebar is hidden, a menu button opens it, the overlay and Escape close it, and choosing a link closes it.
- [ ] No horizontal scrolling at 390px, 768px, or 1440px.
- [ ] Tab key reaches every nav link, and a visible focus ring shows.
- [ ] Text contrast is at least 4.5:1, including muted text, hover and active states.
- [ ] The sidebar `<nav>` has an `aria-label`.

## Project rules
- [ ] CLAUDE.md design rules were followed (palette, fonts, "no emojis").
- [ ] `.vue` files were edited through the subagent the project requires, if any.
- [ ] No new dependencies, no credentials, no internal hostnames committed.

## Verification run
1. Start the app's dev servers (see the project's README or CLAUDE.md).
2. For each route, load it at 1440px and 390px wide and take a screenshot. Use the browser tool the project requires if it names one.
3. Open the browser console on each route and confirm there are no new errors or warnings.
4. Click through every sidebar link, change a filter, switch language, and open one modal.
5. Run the project's existing tests, if any, to confirm nothing else broke.
