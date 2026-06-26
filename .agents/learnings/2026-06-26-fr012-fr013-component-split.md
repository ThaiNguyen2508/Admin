# Development Journal: FR012 FR013 Component Split

- **Date**: 2026-06-26
- **Author**: Agent (Codex)
- **Story/Feature Reference**: docs/superpowers/plans/2026-06-26-autowash-pro-stitch-design-plan.md

## Summary of Changes
- Split FR012 UI into `Front-end/src/features/admin/pages/RevenueAuditPanel.tsx` and `RevenueAuditPanel.module.css`.
- Split FR013 UI into `Front-end/src/features/admin/pages/CampaignBuilderPanel.tsx` and `CampaignBuilderPanel.module.css`.
- Removed FR012/FR013 state, markup, and CSS from `AdminCustomerRegistryPage.tsx` and `AdminCustomerRegistryPage.module.css`.
- Added `Front-end/scripts/fr012-fr013-component-boundaries-test.mjs` to prevent these sections from being merged back into the admin page.

## Technical Decisions & Trade-offs
- Kept shared data ownership in the admin page for bookings, customers, and transactions, then passed only the props FR012 needs.
- Kept campaign publish state local to `CampaignBuilderPanel` because it owns the mock campaign workflow and writes directly to `mockStore`.
- Duplicated a small amount of table/button CSS in the new modules to honor the request that TS and CSS for these features stay separate from the shared admin page file.

## Key Learnings & Gotchas
- A simple boundary test is useful for style/structure requirements that are not covered by business-logic tests.
- The Vite dev server started earlier could not be interrupted through the exec session backend, so process cleanup required identifying the npm/Vite child processes by command line.

## Next Steps
- When legacy TypeScript errors are cleaned up, add the boundary script to the normal project test command.
