# storyboard — the app's ADMIN console

> Source of truth for **which tab/subtab owns which fact, in what order**, and what may never come back to it. Mirrors `genumsolutions-app/storyboard.md` (the remote screen) in shape: recorded here first, code renders it, tests pin it.
>
> Read with: `mobile/src/screens/AdminScreen.tsx` (the render), `mobile/src/screens/PrintAdminPanel.tsx` (the 3D print studio), `mobile/src/config/adminTabs.ts` (canonical tab list), and the pins — `mobile/src/config/admin-parity.test.ts` plus the website's `components/admin/admin-types.ts`.

---

## 0 · Shell — staff gate + console chrome

- **Staff gate (`AdminScreen`)**: non-staff sees "Staff only" and nothing else. No tab strip, no data loads. This is the web `/admin` redirect rule in app form.
- **Console bar** (top, `shrink-0`): role chip + email, data freshness, one refresh control for the current tab. Refresh spinner lives **inside** the button (no layout shift).
- **Tab strip**: horizontal `ScrollView`, one row, `minWidth 96`, `minHeight 44`, nowrap labels, uppercase 11 px. Active tab underlined in navy. `TABS` must equal `ADMIN_TABS` exactly (9 tabs). **Bug fixed 2026-12-10: `Learning` was missing from the local `TABS` array even though `adminTabs.ts`, `renderTabContent`, and `ADMIN_TAB_HINTS` all declared it — the tab was unreachable. Restored.**
- **Tab hint line**: one sentence under the strip, sourced from `ADMIN_TAB_HINTS[tab]` — identical wording to the website's `TAB_HINTS`. Must not diverge.
- **Tab panes**: lazy-mounted on first visit, stay mounted (display:none when inactive) so per-tab state + scroll position survive. Only one pane visible at a time (no split-screen).
- **One sub-tab panel at a time** on every multi-section tab (Dashboard/Orders/Content/Users/Settings/3D Products). Stacked flex-1 scroll views split screen height — forbidden.

## 1 · Tabs, in canonical order

| # | Tab | Sub-tabs | Owner of |
|---|-----|----------|----------|
| 1 | Dashboard | Overview · Activity | Order/user/cart/product/message counts + low-stock; activity log (paginated). |
| 2 | Orders | Orders · Finance | Order list + status changes + search/filter; finance lines derived from orders. |
| 3 | Electronic Products | (none) | `/products` catalog: pricing, stock, photos, import-by-link. |
| 4 | 3D Products | Catalog + 8 print sections | `/3d-printing` catalog (Catalog) **plus** print studio: Categories · Pricing · Costs · Promotions · Services · Gallery · Requests · Reports. |
| 5 | Projects | (none) | `/projects` bundles + pre-packaged kits (product editor with component linker). |
| 6 | Content | Services · Journal · Content | Services list; journal posts; home page title/body. |
| 7 | Learning | (none) | Training programs, curriculum highlights, pilot cost lines. |
| 8 | Users | Users · Projects · Robot Profiles · Messages · Logs | Accounts/roles; per-user project & robot profiles; contact messages; crash/app/user logs + profile entries. |
| 9 | Settings | Details · Contact · Social | Company info (DB-first, shared with website). |

## 2 · Single-copy map — where a fact lives, and where it must NOT

| Fact | Its ONE home | Must not appear in |
|------|--------------|--------------------|
| Order counts / low stock / unread messages | Dashboard → Overview (StatCards) | Finance tab (aggregates only, no duplicate cards) |
| Order list + status changes | Orders → Orders | Dashboard (links there via "Open orders") |
| Finance lines | Orders → Finance | Dashboard / Settings |
| Product catalog (electronic) | Electronic Products | 3D Products → Catalog (separate kind) |
| Product catalog (3d models) | 3D Products → Catalog | Electronic Products (scope filter enforces split) |
| Print studio (categories, pricing, costs, promos, services, gallery, requests, reports) | 3D Products → (non-Catalog sections) | Content (different concern: site services/journal/copy) |
| Project bundles + kits | Projects | Users → Projects (that one is *per-user* project profiles, not the catalog) |
| Site services / journal / home copy | Content | 3D Products → Services (print services, different table) |
| Training programs / curriculum / pilot costs | Learning | Content (no overlap) |
| Accounts, roles, tiers | Users → Users | Settings |
| Per-user project & robot profiles | Users → Projects / Robot Profiles | Projects (catalog) |
| Contact messages | Users → Messages | Settings (moved out — see residues) |
| Crash/app/user logs + profile entries | Users → Logs | a separate "Logs" tab (merged in U-R5) |
| Company details/contact/socials | Settings | Users |

## 3 · Residues removed — do not re-add

- **Duplicate search bar in UsersSection** (2026-12-10): `renderUserDirHeader()` was rendered both in the `FlatList` header and again after the list. Removed the trailing duplicate; the list now owns the search. (`UsersSection` gained `style={{ flex: 1 }}` on the `FlatList` so it scrolls.)
- **3D Products non-Catalog overflow** (2026-12-10): `PrintAdminPanel` sat in a plain `View`, so long sections (Pricing/Reports) overflowed and overlapped with no scroll. Wrapped in a `ScrollView` with padding; `PrintSectionTabs` stays pinned above.
- **Projects components hidden by default** (2026-12-10): `ComponentLinkerCard` defaulted to collapsed (`expanded=false`), hiding the component list. Changed to expanded so components show immediately.
- **Customer messages moved out of Settings into Users** (U-R4): Settings no longer hosts messages; the comment in SettingsTab confirms it. Do not re-add a messages section there.
- **System/User/Profile logs merged into one "Logs" sub-tab** (U-R5): do not split back into separate top-level tabs.
- **"Learning" tab unreachable** (2026-12-10): missing from the local `TABS` array — fixed. Do not remove it; it is canonical (9 tabs).
- **Duplicate print "Services" vs site "Services"**: intentionally distinct tables (print services vs site services). Label carefully; do not merge.

## 4 · Known / open items (not yet unified)

- **Per-tab content map beyond single-copy**: Dashboard "Overview" vs "Activity" overlap with Orders → Finance on revenue; verify Finance is the single source for money and Dashboard only links. (Open.)
- **Project editor tabs** (details/components/pricing) inside `ProjectTab` — components default expanded fixed; pricing still gated on `isSavedProject`. Confirm no duplicate product pickers between "components" and "pricing".
- **Admin tab storyboard doc** should be kept in sync with the website's admin panel; parity test guards the tab list + hints only, not sub-tab inventories.

## 5 · Pins that keep this storyboard honest

| Storyboard claim | Pinned by |
|------------------|-----------|
| 9 canonical tabs in canonical order | `admin-parity.test.ts` "exposes the 9 canonical tabs" |
| App tab strip contains every canonical tab | `admin-parity.test.ts` "reflected verbatim in the app AdminScreen tab strip" |
| Tab list matches website `TABS` | `admin-parity.test.ts` "matches the website AdminPanel TABS list" |
| Hints identical app ↔ website | `admin-parity.test.ts` "describes every tab with the same sentences" |
| Admin tabs parity (remote) | `genumsolutions-remote/mobile/src/config/admin-parity.test.ts` |
| Type safety of AdminScreen | `npx tsc --noEmit` (clean) |

_F-61: every line above is source- and test-level truth. A device pass on 5.2.9 makes it observed truth — rows live in `mobile/TESTING.md` / `organize/implementation/device-tests-2026-12-07.md`._
