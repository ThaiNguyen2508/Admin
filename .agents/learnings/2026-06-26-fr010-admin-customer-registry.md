# Development Journal: FR010 Admin Customer Registry

- **Date**: 2026-06-26
- **Author**: Agent (Codex)
- **Story/Feature Reference**: FR-010 Admin Customer Directory

## Summary of Changes
- Added a focused FR010 admin registry entry point through `Front-end/src/App.tsx`.
- Added customer search, tier filtering, sorting, summary metrics, and a profile detail modal in `Front-end/src/features/admin/pages/AdminCustomerRegistryPage.tsx`.
- Added registry logic in `Front-end/src/features/admin/customerRegistry.ts` and a small Node test script in `Front-end/scripts/fr010-registry-test.mjs`.
- Extended `Front-end/src/services/mockStore.ts` with list getters and customer profile update support.

## Technical Decisions & Trade-offs
- Kept FR010 separate from the older `src/pages/admin/AdminPage.tsx` prototype because that file currently has unrelated TypeScript errors and mixes FR010-FR013 concerns.
- Used mock-state local data first, matching the project plan, so the screen is demoable before BE endpoints are ready.
- Added a direct `Open Admin FR010` demo button instead of wiring full role-based routing, because Nguyen asked for option 1 and this keeps the handoff fast.

## Key Learnings & Gotchas
- `npm run build` fails in the existing project before this feature because of pre-existing TypeScript errors in legacy/prototype files such as `src/pages/admin/AdminPage.tsx` and `src/pages/dashboard/CustomerDashboard.tsx`.
- On this Windows shell, use `npm.cmd` instead of `npm`; `npm` is blocked by PowerShell execution policy.
- Vite dev server may need elevated permissions to write temporary files under `node_modules/.vite-temp`.
- Playwright is not installed in this project, and Python could not be launched in the sandbox, so browser-level automation was not available.

## Next Steps
- Add real admin routing/RBAC when the auth model is finalized.
- Replace mockStore calls with `/api/admin/customers` and customer detail API calls when BE is ready.
- Clean legacy TypeScript errors so `npm.cmd run build` can become the main verification gate again.
