# Development Journal: FR012 FR013 Admin Revenue Campaigns

- **Date**: 2026-06-26
- **Author**: Agent (Codex)
- **Story/Feature Reference**: docs/superpowers/plans/2026-06-26-autowash-pro-stitch-design-plan.md

## Summary of Changes
- Added FR012 revenue aggregation and points audit helpers in `Front-end/src/features/admin/revenueAudit.ts`.
- Added FR013 mock-AI campaign draft, publish, and active promotion filtering helpers in `Front-end/src/features/admin/campaignBuilder.ts`.
- Extended `Front-end/src/features/admin/pages/AdminCustomerRegistryPage.tsx` with Revenue Audit and AI Campaigns tabs.
- Extended `Front-end/src/services/mockStore.ts` and `Front-end/src/types/index.ts` to store admin-created promotions.
- Updated `Front-end/src/features/customer/components/PromotionDisplay.tsx` so customer promotions read active campaigns from the mock store.
- Added regression scripts `Front-end/scripts/fr012-revenue-audit-test.mjs` and `Front-end/scripts/fr013-campaign-builder-test.mjs`.

## Technical Decisions & Trade-offs
- Kept FR012/FR013 business logic in small pure helper modules so it can be tested with the repository's existing lightweight Node script pattern.
- Used mock-store persistence for promotions because the current app is mock-state first and has no backend API layer wired for these admin features yet.
- Added optional promotion fields (`targetTier`, `kmMultiplier`, `isActive`, `createdAt`) to avoid breaking existing static promotion constants.

## Key Learnings & Gotchas
- The runnable app currently routes to `AdminCustomerRegistryPage`, not the older `src/pages/admin/AdminPage.tsx`.
- `npm run build` through PowerShell can fail because `npm.ps1` is blocked by execution policy; use `npm.cmd run build` on this Windows setup.
- The full TypeScript build still has pre-existing errors in unused legacy pages and config, so feature verification should include the FR scripts and Vite transform/runtime checks until those older errors are cleaned up.
- Vite may need elevated permissions to write `node_modules/.vite-temp` on this machine.

## Next Steps
- Clean up legacy TypeScript errors in `src/pages/admin/AdminPage.tsx`, `src/pages/dashboard/CustomerDashboard.tsx`, and `src/config/axios.ts` so `npm.cmd run build` can become the single final gate again.
- Replace mock campaign publishing with API calls when the Spring Boot FR013 endpoints are available.
