# VillaDash Managed Website — Implementation Plan

## Goal and project structure
Deploy the supplied Thai VillaDash operations application as a permanent managed React/Express/tRPC web project with the managed MySQL-compatible database. Preserve the application’s existing auth, booking, Customer mapping, housekeeping and audit, LINE OA, competitor pricing, seasonal settings, finance, and admin capabilities. The public Sale Page and its editor will be upgraded in the same release. Booking documents must use the selected PDF template and saved field coordinates to overlay booking values; this is not OCR text reading.

- `client/src/pages/` contains dashboard, booking, finance, customer, housekeeping, Sale Page/editor, and settings views.
- `client/src/components/` contains shared UI, application shell, seasonal component, and booking-document renderer.
- `client/src/lib/directPage.ts` owns safe defaults and backward-compatible Sale Page data merging.
- `server/routers/workspace.ts` exposes authenticated workspace/booking workflows and scoped public booking APIs.
- `server/_core/` owns Express startup, secure sessions, health/readiness, scheduled callbacks, and security middleware.
- `drizzle/schema.ts` plus additive `drizzle/*.sql` migrations persist users, sessions, booking/workspace records, settings, and audit data.
- `public/manus-routes.json` declares the application routes; `Dockerfile`, pinned package manifest/lock, and workspace policy define production builds.

## Design
Use the existing editorial operations-dashboard system (teal `#0F766E`, warm neutral canvas, calm navy text, Thai-first system typography) for back office. Make the public page a premium villa/resort storefront with strong photography, generous whitespace, clear booking CTA, and restrained motion: a single short entrance treatment, subtle hover feedback, and no continuous decorative movement. Keep booking, forms, maps, and navigation usable on mobile, keyboard-accessible, and reduced-motion aware. The sidebar navigation groups collapse into an accessible accordion, with the active group expanded and a scrollable navigation area. The editor should provide configurable modular sections, theme presets, field controls, ordering/visibility, and a visible desktop/mobile preview without adopting WordPress branding or UI.

## Implementation constraints
Import archive application files without replacing the new managed project registration/configuration. Use the managed MySQL-compatible `DATABASE_URL` and preserve the idle-connection-safe MySQL pool. Inspect migration history and run only pending additive migrations; development and production share this database. Do not seed sample users or expose local demo credentials in production. First-admin setup remains one-time, Manus-authenticated, and requires an owner-chosen username/password; the initial website publication remains private unless the owner changes visibility. LINE and other private credentials must remain protected platform secrets.

Production uses the project Dockerfile, honors `PORT` (default 3000), serves frontend and APIs from one server, and exposes unauthenticated `/api/health`. Check type diagnostics, tests, production build, database migration state, route manifest, runtime readiness, and security before checkpoint and explicit publication.
