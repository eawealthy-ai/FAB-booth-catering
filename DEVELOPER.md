# Developer guide — FAB Booth & Catering

Handoff notes for whoever continues development. Read `README.md` first for the one-time setup and roles.

- Live site: https://eawealthy-ai.github.io/FAB-booth-catering/
- Repo: https://github.com/eawealthy-ai/FAB-booth-catering (branch `main`, GitHub Pages from root)
- Backend: Supabase project `uibveomevwoclocpqlbo` (Singapore) — Auth, Postgres + RLS, Storage, pg_net, Vault

## 1. Architecture at a glance

```
index.html            the whole app: CSS + markup + one IIFE <script> (~2,100 lines, vanilla JS, no build step)
js/config.js          Supabase URL + publishable (anon) key — public by design, RLS protects data
js/supabase-shim.js   login/sign-up screen + an adapter that exposes window.claude.use("db"|"user"|"assets"|"downloads")
supabase/*.sql        schema, RLS, triggers (source of truth for the database)
assets/               logo
```

There is **no framework and no bundler**. Edit `index.html`, commit, push — GitHub Pages redeploys in ~1 minute.
External libraries load from cdnjs on demand: `@supabase/supabase-js` (shim), `html2pdf`/`html2canvas` (PDF/JPEG export), `ExcelJS 4.4.0` (Excel export).

### Why the shim exists
The app was first written against a document-style API (`db.doc(path).set()`, `db.collection(path).onSnapshot()`).
`js/supabase-shim.js` maps those paths to Postgres tables so the app code didn't need rewriting:

| App path | Table | Key |
|---|---|---|
| `brands/<b>/events/<id>` | `events` | `id` |
| `brands/<b>/events/<id>/pl/<day>` | `event_pl` | `(event_id, day)` |
| `brands/<b>/events/<id>/updates/<id>` | `event_updates` | `id` |
| `brands/<b>/events/<id>/payments/<id>` | `event_payments` | `id` |
| `brands/<b>/menus/<id>` | `menus` | `id` |
| `brands/<b>/settings/booth` | `booth_settings` | `brand` |
| `brands/<b>/activity/<id>` | `activity` | `id` |
| `reads/...` | `reads` | per user |

- Fields are camelCase in JS and snake_case in Postgres; the shim converts both ways (`vatIncluded` ↔ `vat_included`).
- Writes are `upsert` of only the fields given, so columns you don't send are left alone.
- Realtime: the shim subscribes to Postgres changes and re-fires `onSnapshot` callbacks.
- To add a column: `alter table ... add column` in Supabase, add it to `supabase/schema.sql`, then just use the camelCase name in JS. To add a new table, add a path mapping in the shim.

## 2. Data model (main tables)

- **events** — one row per booth/catering job. Key columns:
  - `format` ("Booth" or "Catering A/B…"), `dates text[]` (`YYYY-MM-DD`), `status` (`confirmed|tbd|cancelled`)
  - `packages jsonb` (catering menu lines), `catering_fee_per_day`
  - `feas jsonb` (booth budget inputs; TSC uses `feas.lines` + `feas.foodPct`), `feas_fc` (fixed-cost snapshot)
  - `vat_included` — เจ๊แดง events are entered inc. VAT; imported history and TSC are `false`
  - `actual jsonb` — **rollup** written by the client whenever P&L is saved: `{gross,net,cogs,np,days,byDay:{},byMonth:{}}`. Dashboard and overview read only this, never the daily rows.
  - `unlock_until` (job lock override), `docs jsonb` (uploaded manuals: `[{path,name,ext,size,type,by,at}]`)
- **event_pl** — daily P&L, key `(event_id, day)`.
  - `day` is `YYYY-MM-DD` for booths, `"event"` for catering (one sheet for the whole job), and `"extra"` for event-level extra costs/adjustments.
  - `sales [{menuId,name,price,qty,unitCogs?}]`, `waste [{menuId,name,qty,unitCogs}]`, `other_costs [{label,amount}]`, `adjust [{kind:'sales'|'cogs',label,amount}]`, `catering_fee`
- **menus** — `bom [{ingredient,qty,unit,unitCost}]`, `channel {booth|catering}`, `sort_order`. Menu cost = Σ qty×unitCost.
- **booth_settings** — per-brand fixed cost defaults (food %, wage, OT, allowance, hotel, transport…).
- **profiles** — `role`, `brands[]`, `department`. **activity** — notification feed (also triggers Telegram).

## 3. Business rules you must keep

- **P&L math** lives in `calcPL(e, pl)` (index.html). Net = gross ÷ 1.07 when `vatIncluded`; COGS = Σ qty×unitCogs (falls back to the menu BOM) + waste + `adjust` cogs; NP = net − COGS − other costs.
- **Booth budget** = `calcFeas(e)` / `calcFeasLines(e)` (TSC line-item style).
- **Catering day** = `cateringDay(e)`; `effPL(e, day, pl)` merges package sales into the catering sheet. `"extra"` days are passed through unchanged.
- **Rollup**: `rollupActual(e)` rebuilds `events.actual` from every `event_pl` row. Call it after any P&L write. `"extra"` is booked on the last event date and does not count as a day.
- **Job lock**: 7 days after the last event date writes are blocked (`LOCK_DAYS`, `lockInfo`, `unlockReq`). Enforced in RLS by `event_open(eid)` (Bangkok time) unless `unlock_until >= today`. See `supabase/job-lock.sql`.
- **Sign-up**: only `@fabfood.co.th` / `@ktr.co.th` get automatic roles (marketing→register, operations→sales, clevel→viewer, all brands for C-level). Trigger `handle_new_user` in `supabase/department.sql`.
- **Telegram**: trigger `activity_telegram` → `notify_telegram()` posts via pg_net. Bot token/chat id are Vault secrets `telegram_bot_token_<brand>` / `telegram_chat_<brand>` (only เจ๊แดง is configured). See `supabase/telegram.sql`.
- **Storage**: private bucket `slips` holds payment slips (`<brand>/…`) and event documents (`<brand>/docs/…`). Files open through signed URLs (`slipSrc(path)` in the shim, cached 50 min). Upload/delete requires `can_register()`.

## 4. Code map (index.html)

| Area | Functions |
|---|---|
| State & routing | `S` (global state), `boot`, `enterBrand`, `go(view, opts)`, `render`, `rerender`, `bind` (all event handlers after each render) |
| Access | `myRole`, `applyAccess`, `allowedBrands`; flags `S.isSys`, `S.isAdmin`, `S.canSales`, `S.isOwner` |
| Navigation | `viewHome`/`homeItems` (mobile launcher), `bottomNav` (mobile), `sideNav` (desktop ≥821px; home → dashboard) |
| Events | `viewEvents`, `calView` (calendar), `viewForm`/`readForm`/`boothInputs`, `viewEvent` (tabs: info / sales / pl) |
| Event info tab | `feasPanel`, `viewDocs` (manuals), `viewUpdates`, `viewPayments` |
| Sales entry | `dayPL`, `readPL`, `defaultPL` (new day starts at 0) |
| P&L tab | `plAgg`, `plStatement` (full P&L), `extraPanel` (extra costs + Adjust), `plCards`, `mixPanel`/`pieSvg` (best sellers) |
| Feasibility | `viewFeas`, `fzState`, `fzToEvent`, `fzExcel`, `fzPdfHtml` |
| Dashboard / overview | `viewDash` (date range), `rangeRows`, `viewOverall` (both brands) |
| Exports | `xMenu` (Export ▾ dropdown), `htmlToPdf`, `htmlToJpg`, `plSheet`, `rangeSheet`, `summarySheet` |
| Admin | `viewMenus`/`menuEditor` (BOM), `fcPanel` (fixed cost), `viewUsers` |
| Notifications | `logAct` (writes `activity`), `viewNotif`, `unreadCount` |

UI conventions: brand colours via CSS variables (`--brand`, `--brand-2`, …) set per brand; mobile breakpoint 820px; tables with class `rt` become stacked cards on mobile (`labelTables`); amounts use `fmt()`, percentages `pct()`, Thai dates `dLabel()`.

## 5. Working locally

```bash
git clone https://github.com/eawealthy-ai/FAB-booth-catering.git
cd FAB-booth-catering
python3 -m http.server 8080      # open http://localhost:8080
```

It talks to the **live** Supabase project (there is no separate dev database). For risky changes either create a Supabase branch/project and point `js/config.js` at it locally (don't commit that), or test with a throwaway event.
Add `http://localhost:8080` to Supabase → Authentication → URL Configuration → Redirect URLs if you need sign-up/reset emails to work locally.

Quick syntax check of the app script:
```bash
awk '/<script>/{f=1;b=""} f{b=b $0 "\n"} /<\/script>/{f=0;last=b} END{print last}' index.html | sed '1d;$d' > /tmp/app.js && node --check /tmp/app.js
```

## 6. Deploying

- Front end: push to `main` → GitHub Pages (Settings → Pages → `main` / root). Users may need to refresh (iOS Safari caches for a few minutes).
- Database: run SQL in Supabase → SQL Editor, then copy the change into `supabase/schema.sql` (or a new file in `supabase/`) so the repo stays the source of truth.
- Never commit the Supabase **service_role** key or Telegram tokens. The anon key in `js/config.js` is fine.

## 7. Access the new developer needs

1. GitHub: collaborator on `eawealthy-ai/FAB-booth-catering` (Settings → Collaborators).
2. Supabase: member of the organisation that owns project `uibveomevwoclocpqlbo` (Organization → Team → Invite), role Developer.
3. An app login with role `owner` or `sysadmin` (set in ผู้ใช้ & สิทธิ์ or `update public.profiles set role='sysadmin' ...`).

## 8. Known gaps / next ideas

- BOM missing for สันคอหมูย่าง and สันคอหมูย่าง+ข้าวเหนียว (cost counts as 0).
- Telegram bot for Top Secret Café not set up yet (Vault secrets only).
- Waste by raw-material weight (e.g. kg of คอหมู) is not supported; use P&L → Adjust → ปรับต้นทุนอาหาร.
- `index.html` is a single large file; splitting into modules would help if the team grows.
