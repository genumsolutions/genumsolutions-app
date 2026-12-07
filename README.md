# genumsolutions-app

> **Status: frozen reference (2026-12-07).** This is the original all-in-one app —
> working, live, and linked to the shared Supabase database and website. It was used
> as the source/UI reference for two new, independent apps: `genumsolutions-shop`
> (storefront) and `genumsolutions-remote` (control, the active development target).
> New development happens in those repos only; do not port changes back here.

Android mobile app (Expo SDK 54 / React Native) for **GENUM SOLUTIONS PVT. LTD.** —
native app with its own UI/UX. **Not** a WebView wrapper.

- Entry app code: `mobile/` (see `mobile/README.md` and `mobile/AGENTS.md`).
- Operating docs: `docs/ADMIN_COHERENCE.md` (the 9-tab admin contract shared with
  the website), `docs/STORAGE_BUDGET.md` (shared free-tier image/storage budget), and
  `docs/LINK_RESILIENCE.md` (why the car link drops, what the app does, how to read
  a drop from the admin logs).
- Releases: `mobile/scripts/upload-release.mjs` publishes APK + `release.json` to the
  shared `app-releases` Supabase bucket; the sibling `genumsolutions-website` repo syncs
  its bundled fallback from that manifest (`scripts/sync-app-fallback.mjs`).
- Shared contract with `genumsolutions-website`:
  - **Supabase project** `jxgmbodzkmxanuwfaqxo` — schema single source of truth is
    `genumsolutions-website/supabase/schema.sql` (this repo's `mobile/supabase/` is empty).
  - **DB tables:** `products`, `services`, `carts`, `orders`, `profiles`,
    `robo_car_modes`, `company_info`, `site_content`, `customer_messages`,
    `push_tokens`.
  - **Version contract** `3.2.0` (`mobile/app.json` `version` + `android.versionCode`,
    `mobile/src/config/site.ts` `APP_VERSION`, git tag `v3.2.0`). Bump these together;
    never let `APP_VERSION` drift from `app.json`.
  - **Brand palette:** navy/ink/gold, `Inter + Sora` fonts — mirrored in the website's
    `tailwind.config.ts`.
  - Keep `mobile/src/config/roboCarCatalog.ts` (and the other fallback catalogs) in sync
    with the website's `lib/` mirrors and the live DB.
