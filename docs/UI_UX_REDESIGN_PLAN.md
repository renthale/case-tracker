# Case Tracker UI/UX Redesign Plan

Status: planning baseline only. No application runtime files changed.
Branch: `feat/ui-ux-rtl-responsive-redesign`; production remains on `main`.

## Baseline reviewed (2026-12-29)

- `frontend/src/App.js`: React Router hash routes; protected admin screens and independent client portal.
- `frontend/src/components/Layout/Layout.js`: 260px fixed sidebar, top bar, role-dependent navigation, mobile open/close state. Mobile tables are altered with imperative DOM queries.
- `frontend/src/context/LanguageContext.js`: Arabic default, localStorage persistence, HTML `dir` and `lang` toggling.
- `frontend/src/styles/App.css`: ~2,088 lines, directional `margin-right/left` rules, many fixed styling values; global body RTL.
- `frontend/src/pages/Dashboard/Dashboard.js`: stats and responsive Recharts dashboards.
- `frontend/src/pages/Cases/CasesList.js` and `CasesList.css`: filters, pagination, role-based actions, table view and mobile cards (mobile cutoff 768px), fixed minimum desktop table width.
- `frontend/src/pages/Portal/ClientPortal.js`: separately structured client portal, mobile menu breakpoint 1024px.
- `frontend/src/pages/Auth/Login.js`: basic login card, icon positioning hard-coded on the right.
- `frontend/src/hooks/useViewport.js`: existing mobile/tablet media-query hook.
- `frontend/src/utils/translations.js`: Arabic/English translations with mixed inline page fallbacks.

## Design goals

1. Arabic-first, full bidirectional RTL/LTR UI without reversed icons, clipped text, or logical-order problems.
2. Modern professional legal-workflow appearance; maintain existing case workflows and permissions.
3. Accessible keyboard/focus/menu/dialog behavior and minimum 44px touch targets where practical.
4. Fully usable 360/390px phones, 768px tablets, 1024px smaller laptops, 1440px desktops.
5. Data-heavy screens should remain readable and actionable with clear table-to-card patterns.
6. Separate client portal experiences, using shared tokens but not leaking admin navigation.

## Design system

- Introduce CSS custom properties for spacing (4/8/12/16/24/32px), colors (navy, restrained blue, neutrals, semantic statuses), radii, elevation, type and focus rings.
- Use CSS logical properties (`margin-inline-start`, `padding-inline`, `border-inline-start`) in place of duplicated left/right overrides.
- Keep numeric case IDs, email, passwords and URLs LTR where appropriate while surrounding labels follow language.
- Use accessible contrast, responsive typography, loading/empty/error states and confirmation dialogs for destructive actions.

## Phased implementation

### PR 1: Foundation and application shell
- Introduce scoped theme tokens and reusable page header, button, badge and field patterns.
- Update `Layout.js` with accessible mobile navigation, correct active and nested-route titles, and language-dependent logical layout.
- Remove implicit logout on entire user-info surface; give logout an explicit control.
- Add checks for keyboard navigation and RTL/LTR at screen widths above.

### PR 2: Dashboard
- Refine KPI hierarchy, visual chart labeling, action links, responsive stacked layout, and empty/error states.
- Preserve existing API contracts and role checks; add tests for translated headings and navigation.

### PR 3: Cases and client management
- Rework table/card breakpoints and filter bar; avoid DOM mutation to label table cells.
- Improve pagination, destructive-action confirmation, focus, case number formatting, and status/priority badges.
- Maintain existing search/filter URL semantics and role restrictions.

### PR 4: Case detail, sessions, documents and invoices
- Consistent details/timeline navigation, attachment UI, clear form sections and validation messages.
- Keep underlying data formats and permissions unchanged.

### PR 5: Client portal and final polish
- Bring portal colors, type and interaction patterns into same design system without merging auth flows.
- Verify Arabic and English translations for every visible control and responsive layout.

## Safety and verification gates

- No schema migrations, destructive SQL, real-client data changes, or credential updates in UI-only PRs.
- Use a staging/development Railway environment and non-production test data before any production deploy.
- Keep `main` and current Railway production unchanged until reviewed and tested.
- Run existing frontend and backend tests, frontend build, and manual smoke checks for admin and portal login.
- Test 360/390/768/1024/1440px both directions; keyboard-only navigation and zoom up to 200%.
- Exercise case list, filters, open case, client portal, sessions, invoices and logout before merge.
- Resolve security issues (public repository contents, previously exposed JWT secret, SSL settings) in a separately reviewed security workstream.
