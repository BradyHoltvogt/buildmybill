# BuildMyBill — project guide for Claude

This file is the handoff/onboarding context for **any** Claude Code session working
on this project — it auto-loads when Claude is started in this folder, regardless of
which Claude account is signed in. Read it first, then continue the work.

> **Switching Claude accounts?** Nothing about the app is tied to a Claude account.
> The app lives entirely in **GitHub** (all code), **Supabase** (database + storage),
> and this local folder. A different Claude account works on it identically — it just
> needs this file for context. See "Continue on a new account / machine" at the bottom.

---

## What this is

**BuildMyBill** — a business-management SaaS for small-to-midsize service businesses.
It ships written for construction/trades, and a paid **workspace customization layer**
reshapes it per company for any industry (lawn care, plumbing, cleaning, hauling, auto
repair, a law office…). Live at **https://www.buildmybill.com**. Owner/operator: **Brady Holtvogt**
(Holtvogt Sand and Gravel), contact holtvogtsandandgravel@gmail.com.

Features built: quotes & invoices (line items, tax, PDF print), client CRM, jobs
(photos/videos, documents, map locations, crew, private/assigned visibility,
mobilization cost), team management (company join-code + owner approval + granular
per-section permissions), **time tracking with clocked-vs-logged efficiency**, daily
logs, work/manager logs, **safety & compliance** (build-your-own digital
forms with signature capture and photos, offline submission queue, submission
history, worker certifications with expiry alerts), equipment (maintenance readings + general billable equipment
usage, rolled into Billing & Reports + a per-item usage log), vehicle logs, safety
checks, inventory, **warehouses with a drag-and-drop floor-plan builder** (racks/zones
placed on a grid, per-zone stock, capacity fill, reorder-threshold alerts),
scheduling, subcontractors, contracts, billing/reports,
a market-priced subscriptions page, a **guided 3-stage workspace setup** that re-labels
and re-shapes the whole app per company, and an **installable phone-first field app (PWA)**
with clock-in/out geofence alerts (real phone notifications, foreground-only), live
crew location + trail for owners/managers while clocked in, hauling-load tracking,
"Local Sites" GPS-matched recurring billable locations, and employee self-serve
**shift-edit requests** (My Hours → request a correction → owner/manager email +
approval, since employees can't edit a clocked shift directly).

---

## Where everything lives (asset inventory)

All of these are **the owner's own accounts** — they do NOT change when the Claude
account changes. Sign in with the owner's normal credentials.

| Asset | Details |
|---|---|
| **Source code** | This folder. Everything is one file: `index.html` (~5000 lines, React 18 + Babel, all vendored in `vendor/`). |
| **Git remote** | `https://github.com/BradyHoltvogt/buildmybill` (public repo, branch `main`). This is the source of truth — `git clone` gives you the whole app. |
| **Hosting** | GitHub Pages (auto-deploys on push to `main`). Custom domain via `CNAME` = `www.buildmybill.com`. |
| **Backend** | Supabase project ref **`kjyduwbvgaauxsljmrcy`** (URL in `config.js`). Postgres + Auth + Storage, isolated per company by Row Level Security. |
| **Domain / DNS** | `buildmybill.com` registered at **Wix**; nameservers point to GitHub Pages (apex A records 185.199.108–111.153) + Resend email DNS. |
| **Transactional email** | **Resend** (domain buildmybill.com verified via DKIM/SPF). API key lives ONLY in Supabase `private.secrets` — never in the repo, never seen by Claude. |

### Secrets policy (important)
- `config.js` holds the Supabase **anon key** — this is **public by design** (RLS
  enforces security), safe in the public repo.
- The Supabase **service_role key must NEVER be used, requested, or stored.**
- The **Resend API key** is only pasted by the owner into the Supabase SQL editor
  (see `supabase/emails.sql`), stored in `private.secrets`. Claude never handles it.

---

## Architecture

- **Single-file React app.** `index.html` contains all UI in one inline
  `<script type="text/babel">`. React/ReactDOM/Babel/Supabase are vendored in
  `vendor/` (no build step, no npm). `config.js` sets `window.BMB_CONFIG`.
- **Data model.** One generic `records` table in Postgres: every row is
  `{ company_id, collection, data(jsonb) }`. Collections are listed in the
  `COLLECTIONS` array in `index.html` (jobs, quotes, clients, employees,
  timeentries, shifts, job_media, job_docs, quote_docs, equipment, inventory, zones, …). An
  in-memory `store` mirrors the current company's records; writes are optimistic
  (client generates a UUID, unshifts to the store, inserts in the background,
  rolls back + `notifyData()` on error).
- **Multi-tenant isolation via RLS.** `current_company_id()` (SECURITY DEFINER,
  active-members-only) is the linchpin; every record policy scopes by it. Team
  members join a company by 6-digit code → `pending` → owner approves → `active`.
- **Storage buckets** (private, company-foldered): `job-media` (photos/videos,
  downscaled on upload), `job-docs` (PDFs/documents for jobs AND quotes).
- **PWA / field app.** Small screens (or `?mobile=1`, or the desktop header's
  "📱 Field view" button) render `MobileShell`: bottom-tab app (Track / Daily Log /
  Schedule / Photos / More). Installable via `manifest.webmanifest` + `sw.js`.

---

## Deploy & test workflow

**Tools (Windows).** git at `C:\Program Files\Git\cmd\git.exe`, gh at
`C:\Program Files\GitHub CLI\gh.exe`. In this environment PATH isn't inherited, so
prepend it per shell: `export PATH="/c/Program Files/Git/cmd:$PATH"` (and the gh path).

**Deploy loop:** edit `index.html` → commit → `git push origin main`. GitHub Pages
auto-build **often lags** — force it and poll:
```
gh api -X POST repos/BradyHoltvogt/buildmybill/pages/builds
gh api repos/BradyHoltvogt/buildmybill/pages/builds/latest --jq '.commit[0:7] + " " + .status'   # wait for "<commit> built"
```

**Always validate before deploying** — a Babel compile error white-screens the
whole live app. Start the local server and load it first:
```
serve.ps1        # PowerShell TcpListener at http://localhost:8321  (no Node needed)
```
Check the browser console for errors before pushing.

**Testing gotchas:**
- SPA uses hash routing: navigating `#/x → #/x` (or any hash-only change) does NOT
  reload. To load new code, navigate to a genuinely different URL or `location.reload()`.
- Preview the mobile field app on desktop with `?mobile=1`.
- After a service-worker change, bump `CACHE` in `sw.js` so installed apps update.
- Commit messages end with the Co-Authored-By trailer per this environment's rules.

---

## Database migrations (all in `supabase/`, run by the owner in the SQL editor)

Run in order if rebuilding; all are re-runnable. **These have already been run on the
live project** unless noted:
1. `schema.sql` — companies/profiles/records tables, base RLS, `handle_new_user`.
2. `migration_team.sql` — join codes, pending/active status, permissions,
   `current_company_id()`/`current_role()`, `company_name_for_code()`.
3. `emails.sql` — pg_net + Resend, `private.secrets`, join-request/approval emails.
   (Owner pastes their Resend API key into the marked line.)
4. `migration_job_media.sql` — `job-media` bucket + policies + private-job media hiding.
5. `migration_private_assigned.sql` — jobs default Private; `job_hidden_from_me()` so
   assigned crew still see private jobs; updates the records SELECT policy.
6. `migration_job_docs.sql` — `job-docs` bucket + policies; extends the records SELECT
   policy to hide private-job documents.
7. `migration_private_jobs.sql` — earlier/superseded private-jobs policy (kept for history).
8. `migration_shift_requests.sql` — emails the owner + managers (via `private.send_email`
   from `emails.sql`, which must be run first) when an employee submits a shift-edit
   request from My Hours. Trigger lives on `public.records`, filtered to
   `collection = 'shiftrequests'` inside the function body (not the trigger clause).
9. `migration_safety.sql` — row-level rules for the Safety module: a worker sees
   and files only their OWN `formsubmissions`; owners/managers see all; only they
   can write `formtemplates` / `certifications`; submissions can never be edited
   or deleted. Re-creates the records SELECT policy including everything the
   job-media / job-docs / private-jobs migrations enforce — run it AFTER those.
   **NOT YET RUN on the live project** — and optional: without it the Safety
   module still works, but every member of the company can read every submission.

**RLS lesson (once caused an outage):** a policy on `public.records` must NOT run a
subquery against `public.records` — Postgres throws `42P17 infinite recursion`, which
500s ALL reads. Put any same-table lookup inside a `SECURITY DEFINER` function
(e.g. `job_hidden_from_me`, `job_is_private`).

---

## Workspace customization layer (per-company)

A company answers three screens at signup — **Your business** (industry, name, logo,
colours) → **How you work** (wording, workflow stages, which sections exist) → **Review
& launch** — and the whole app reshapes itself. Owners only; everyone else in the company
just gets the finished workspace. Reachable later from **Settings → Workspace setup** and
from the add-on card on **Subscriptions** (route `#/setup`).

- **Where it lives.** All of it is in `companies.settings` (jsonb) via the `BRANDING_KEYS`
  whitelist: `industry`, `industryDetail`, `terms`, `stages`, `modules`, `setupComplete`,
  `setupSkipped`, `setupCompletedAt`. **No migration needed** — `settings` already existed.
- **`syncWorkspace(company)`** runs *during* `AuthProvider`'s render (not an effect):
  plain helpers like `relabel()` are called mid-render, so the config has to be live before
  the first paint.
- **Wording — `relabel(str)`.** Rewrites app-authored copy ("Job" → "Work Order"). It is
  wired into the shared primitives only — `PageHeader`, `EmptyState`, `Field`, `Modal`,
  `DataTable` headers, `StatCard`, `Checkbox`, `TextInput` placeholders, `Toast`,
  `ConfirmHost`, nav labels — so **records are never rewritten**, only UI text.
  - It compiles **one combined regex, longest match first, single pass**. Do NOT refactor
    it into a chain of `.replace()` calls: that lets one term's output be caught by the
    next term's rule ("Job Site" → "Matter Site").
  - **Never relabel a string twice.** Anything already passed through `relabel()` /
    `relabelWith()` must not be handed to a primitive as a plain string — wrap it in a
    `<span>` (non-strings pass through untouched), as the setup screen's section
    checkboxes do.
- **Stages — `workflowStages()`.** The job status list. Custom stages with no entry in
  `STATUS_COLORS` get a colour from `STAGE_FALLBACK` by position.
- **Sections — `moduleEnabled(id)`,** checked inside `canAccess()`, so switching a section
  off hides it in the sidebar, the field app and the router for everyone, owner included.
  `CORE_MODULES` can never be switched off. Turning one back on returns its records
  untouched — nothing is ever deleted.
- **Presets are starting points.** `INDUSTRY_PRESETS` prefills wording/stages/sections/
  colours per trade; every one stays editable on stage 2.
- **Payment isn't wired.** The Subscriptions add-on card prices the setup
  (`SETUP_ADDON_PRICE`) the same way plan selection works today — a stated price, no card
  charged. Real enforcement needs Stripe (still unbuilt).

---

## Implementation notes — do NOT casually "simplify" these

- **Time-tracking / efficiency model.** Clock in/out writes a `shifts` record (the paid
  "envelope"). Job time is separate `timeentries` (source `mobile-worklog`/`mobile-log`).
  **Efficiency = logged hours ÷ clocked hours**, shown per employee and team. Legacy
  `source==='mobile-clock'` entries are excluded from "logged". Owner sees over-100%
  as a blue "verify" badge (someone logged more than they clocked).
- **Daily-log time display.** Durations show as `hmm()` — `2.75 h` renders "2.45"
  (h.mm, minutes after the dot) — but reports/payroll keep true decimal hours.
- **DLS land-location math** (`landToLatLng`). Converts Prairie legal descriptions
  (e.g. `SW-14-32-20-W2`) → lat/long offline. Constants `TWP_H=0.0873` and
  `RANGE_W=6.094` are **calibrated to a surveyed SK point (~130 m accuracy)** — do NOT
  revert to 6.0/0.0868 (that gives ~3 km error). An exact SK-gov lookup was rejected:
  the service needs a token whose source is CORS-blocked; owner chose the free math.
- **Address geocoding** uses OpenStreetMap Nominatim (keyless, low volume) via
  `geocodeAddress()`. **Job detail modal** re-renders locally (a `bump()` tick) on
  media/doc changes so it doesn't remount and close.
- **Equipment maintenance** in the daily log pushes the latest mileage/engine-hours
  onto the matching `equipment` record (running totals) — separate from general
  **equipment usage** (also loggable from the daily log), which bills hours at the
  equipment's rate and *adds* to its running total instead of overwriting it.
- **Warehouse floor plans.** A warehouse's plan is a grid (`warehouse.layout =
  {cols, rows}`); every rack/bin/pile is its own `zones` record holding its OWN
  `x/y/w/h` in grid cells plus a `capacity`. The spec sketched the rectangles both
  as a blob on the warehouse and as coordinates on the zone — storing them twice
  guarantees drift, so the **zone record is the single source of truth for its own
  rectangle** and the warehouse only owns the grid size. Don't "simplify" this by
  moving coordinates back onto the warehouse.
  - Inventory links to a zone by `zoneId`; `zoneLabel` + the warehouse *name* are
    the text fallback (`itemInZone`) for rows that predate zones or came back from
    an export where ids changed. `prepareEdit` on the Inventory page upgrades a
    label-only row to a real id the first time it's edited.
  - **Reorder-threshold alerts are derived, never stored.** `warehouseStats()`
    recomputes capacity/used/low-stock from live inventory on every render — there
    is no cron job and no cached rollup to go stale. `isLowStock` is the one rule.
  - The builder edits a local draft and writes nothing until Save; it then deletes
    removed zones (releasing, not deleting, their stock), upserts the rest, and
    saves the grid size. Renaming a warehouse cascades to its zones, inventory and
    equipment, since those match by name too.
  - `zones` is just another collection in the generic `records` table — **no SQL
    migration was needed** for any of this.
- **Quick Command** (⚡ in the desktop top bar / field-app header, Ctrl+K, and the
  More tab) turns a typed or spoken sentence into one of the app's existing
  actions. It is **not** a model and calls no service — it's an ordered catalog
  (`QC_ACTIONS`) where each entry owns its phrasings, a `parse` that pulls values
  out of the sentence, and a `run` that calls the **same db helpers the forms
  call**. Keep that last part true: a command must never write a record shape the
  manual form couldn't produce. Matching is longest-match with a `weight`
  tiebreaker (that's why "set the mileage" beats "hours" — see `qcMatch`), every
  parse is shown editable before it saves, and actions are hidden by the same
  `canAccess` permissions as the sidebar. Adding an entry to `QC_ACTIONS` is all
  it takes — the parser, review card, and examples pick it up automatically.
- **Photo-to-data** is the same catalog with an optional `fromPhoto` per action.
  OCR is Tesseract vendored in `vendor/tesseract/` — read
  `vendor/tesseract/README.md` before touching it; it explains why the language
  model is uncompressed, why `corePath` is a directory, and why those files are
  deliberately **not** in `sw.js`'s `SHELL` (they'd add ~6 MB to every install
  for a feature most sessions never use; the network-first worker caches them on
  first scan instead). `QC_PHOTO_KINDS` scores what a document is; the answer is
  always a dropdown on the review card, never a silent decision.
- **Safety forms are offline-first, and that's the whole point.** A crew in a pit
  has no signal, so EVERY submission goes into a localStorage queue first
  (`bmb_safety_queue`, status `pending`) and is pushed by `flushSafetyQueue()` on
  submit, on the browser's `online` event, and on a 45-second timer. The row id is
  generated client-side and reused on retry: if a push landed but the reply was
  lost, the retry hits the primary key, Postgres returns `23505`, and that counts
  as synced instead of writing a duplicate. Signature PNGs and photos ride in the
  queue as (downscaled) data URLs and upload during the flush, each path written
  back into the queue as it succeeds. Don't "simplify" this into a plain
  `db.create()` — that path rolls back and alerts when the network is down, which
  is exactly when a safety form must not be lost.
- **Safety files reuse the `job-media` bucket**, under `{company_id}/safety/`. That
  bucket's policy keys off the first path segment (the company id), so safety
  photos and signatures are already isolated per company — no new bucket, and the
  module works even before `migration_safety.sql` is run.
- **Safety data lives in `records` like everything else** — collections
  `formtemplates`, `formsubmissions`, `certifications`. The spec that drove this
  asked for three separate Postgres tables; they'd need a second data layer beside
  the store/`db` one, and every rule the spec wanted is expressible on `records`.
  See the header of `supabase/migration_safety.sql`.
- **Expired certifications warn, they don't block.** An expired ticket marks the
  name in the Jobs crew picker (`⛔ expired cert`) and raises a dashboard banner on
  every sign-in, but assignment still goes through — only the office knows whether
  a given job actually needs that ticket, and a hard block would stall real work.
- **Printable timesheets are built on `shifts`, not `timeentries`.** Work Logs →
  🖨 Timesheets prints a payroll hand-off for the accountant: a summary page, then
  a signed sheet per person. Payroll pays the **clocked envelope** (`shifts`), while
  `timeentries` is job time for billing and efficiency and routinely doesn't add up
  to a paid day — so the two must never be quietly summed. The sheet names its basis
  on the page, can be switched to logged time, and **warns by name** about anyone who
  has hours on the *other* basis but none on this one (someone who logs job time but
  never clocks in would otherwise print as zero and get paid nothing).
  - Days are subtotalled **by week**, deliberately, instead of one running total.
    Overtime rules vary by province and by agreement, so the sheet hands the
    accountant the weekly figure their own rule needs rather than encoding a guess.
    Don't "help" by adding an OT calculation.
  - Printing reuses the app-wide mechanism: one `id="print-area"` element is the
    only thing visible under `@media print`, `.no-print` hides the controls, and
    `.page-break` starts each person on a fresh page. Same as the quote preview.
- **Materials used on a job are billed like equipment hours, in `materiallogs`.**
  A trade that fits parts puts most of its invoice here, so `logMaterialUse()`
  always writes the billable line first, and only then takes stock off — and it
  takes it off through `logInventoryMovement()`, the one path that also writes
  the audit row. Nothing touches `currentStock` directly. A material that isn't
  a stocked item ("40 ft of tracer wire off the truck") still bills; it just
  moves no stock. **The unit price is copied onto the log at the time of use**,
  never read back off the inventory item later — what a spool cost in August is
  not what a November invoice should quietly change to. Logged from the field
  app's daily log (📦 I used materials), rolled into Billing & Reports beside
  labour and equipment, and in the CSV under MATERIALS USED. **No SQL
  migration** — `materiallogs` is another collection in the generic `records`
  table.
  - **Corrections move only the difference.** Owners/managers fix a line from
    Billing & Reports (`MaterialLogEditor` → `updateMaterialLog` /
    `deleteMaterialLog`). Editing 6 breakers down to 4 puts 2 back; it does not
    re-run the original 6. Repointing a line at a different material returns the
    old quantity whole and takes the new one whole, and carries the new
    material's price and unit across unless the caller passed one — keeping the
    old price is how a line ends up billing wire at breaker money. Deleting
    returns the full quantity. Every one of those goes through
    `logInventoryMovement`, so a correction leaves an audit row rather than a
    number quietly changing, and the modal says in plain words what saving will
    do to stock before it does it.
  - `BillingPage`'s memos are keyed to `useDataVersion()`, not `[]`. The page
    doesn't remount when the store changes, so a correction has to be able to
    show up in the very totals it was corrected from.
- **Pay periods are anchored, not rolling.** A company sets its cycle on the
  Timesheets screen (owner/manager): weekly, every 2 weeks, twice a month, or
  monthly, stored in `companies.settings` as `payPeriod` + `payAnchor` (both
  added to `BRANDING_KEYS`; **no SQL migration** — `settings` already existed).
  For weekly/biweekly the office nominates any past date a period began on, and
  `periodAround()` counts periods from there, forwards or backwards. That is the
  whole point: "last 14 days" always ends today, which is almost never what
  payroll is paying, so once a real cycle is set that button is removed rather
  than left sitting there being wrong. With no cycle set the buttons are exactly
  what they always were — nobody's habit changes until they choose one.
  - `dayIndex`/`addDays` do the arithmetic at **local noon**, so a daylight
    saving jump can't move a date across midnight. (Saskatchewan has no DST, but
    a customer in Alberta does.) Same reason the schedule compares date strings
    instead of going near `toISOString()`.
- **The payroll sheet's "Work" column is derived, never summed.** On the clocked
  basis the hours come from `shifts` and the day's description comes from that
  person's `timeentries` for the same date, deduped and joined as text (see
  `tsRows`). The two are deliberately never added together — that is the same
  rule the rest of the timesheet runs on. Somebody who clocked in and logged no
  job time still prints, with a dash where the work would be.
- **The field app's Photos tab is ordered, not alphabetical.** Their own jobs
  first, then everyone else's open ones newest-first, finished work behind a
  "Show finished" toggle rather than deleted from view (the office still goes
  looking for last month's photos), and a search box once there are more than
  six jobs. A crew member should never scroll a company-wide list to find the
  job they are standing on.
- **A shift stores gross clock time AND paid hours.** Clock-out asks how long
  lunch was (`MobileLunchSheet`, presets 0/30/45/60 plus a typed number) and
  writes three fields: `grossHours` (what the clock saw), `breakMinutes`, and
  `hours` — already net of the break, because `hours` is what payroll pays and
  what every existing report already sums. The break is clamped to the length of
  the shift, so `hours` can never go negative. Nothing is assumed: some days
  there is no lunch, and a shift that guesses is worse than one that asks.
  Old shifts have no `breakMinutes` and read as 0. Because in/out and hours no
  longer reconcile on their own, the printed timesheet and its CSV carry a
  **Lunch** column on the clocked basis — an unexplained gap on a payroll sheet
  is an argument waiting to happen. **No SQL migration** — more jsonb keys.
- **The job tells you what still needs recording** (`jobDayChecks` /
  `JobChecklist`, on the phone's job screen and again on the daily log once a job
  is picked). Four checks — what the work was, how long, a photo, materials —
  and they are **derived from the records on every render, never stored**, so a
  tick can't disagree with what actually saved. Who each check looks at is
  deliberate: work and hours are scoped to the person looking (`sameName`),
  since those are what they personally owe for the day; a photo or a material
  ticks for the whole job, because on a two-man crew whoever has clean hands
  takes the photo and the other one shouldn't be nagged for it. Legacy
  `mobile-clock` entries are excluded, same as everywhere else "logged" is
  counted. "Log it now" merges the job into the daily log's saved draft
  (`DL_DRAFT_KEY`) and switches tabs — **merged, not replaced**, so a half-typed
  entry survives being sent to a job.
  - Known soft spot: "Materials you used" has no way to be answered "none", so
    on a labour-only day it stays open. The hint says to skip it. Giving it a
    real "nothing used" answer means storing that answer somewhere, which is a
    decision, not an oversight.
- **The field app has a job screen** (`MobileJob`, opened from the schedule's day
  list). It's the driveway screen: the description, address with Directions, the
  client's number as a real `tel:` Call button, dates, crew, photos and docs. All
  of it existed before and was desktop-only, which is no use to a crew. `telHref`
  cuts an extension ("ext 4", "x204", "#12") before dialing and returns null when
  there aren't 7 digits left, so the caller renders plain text instead of a
  button that dials a stranger. `MobileSchedule` holds the open job's **id**, not
  the record, so adding a photo on that screen doesn't leave a stale copy behind.
- **Shifts have no direct edit UI.** Employees can't edit a clocked `shifts` record —
  they request a correction (My Hours → Request a correction), which lands in
  `shiftrequests` (`status: Pending/Approved/Rejected`) and emails the owner/managers.
  Approving on the Shift Requests page patches the `shifts` record directly.
  Matching to "whose shift is this" is done by plain-text name (`employeeName ===
  user.name`), same as everywhere else time gets attributed to a person — which is
  why the roster has to carry the account's spelling of that name (next bullet).
- **Team accounts are synced onto the `employees` roster — don't unlink them.**
  Two lists describe the same people: `profiles` (sign-in accounts, approved on the
  Team page) and the `employees` collection (the roster with the pay rate that fills
  every crew picker, work-log filter, and printed timesheet). They used to be
  unconnected, so anyone who joined by code and clocked in never appeared on the
  roster: their hours had no rate, timesheets printed them as a stranger, and the
  Employees count only ever showed hand-typed rows. `syncTeamRoster(members)` now
  gives every active member exactly one roster row.
  - It runs at sign-in (`bootstrap`, after `loadAllRecords` — an owner/manager syncs
    the whole team, anyone else only their own row, so a crew phone never writes
    rows for the rest of the shop) and again whenever the Team page loads.
  - Matching order is deliberate: `userId` (exact), then email (survives a name
    change), then normalized name (`sameName` — case/spacing-insensitive) so a
    hand-typed "john doe" is *adopted* rather than duplicated.
  - A linked row **adopts the account's spelling of the name**, because that is the
    string every shift and time entry is filed under. Don't "fix" this to preserve
    the office's spelling — the hours would stop matching the person.
  - It only ever creates and links. Nothing is deleted or deactivated: the roster
    also holds people who will never have a login (a casual hand, a seasonal hire),
    and `userId` is simply absent on those rows. **No SQL migration** — `userId` is
    another key in the record's jsonb.
- **The Schedule is one month calendar on both devices**, off one set of helpers
  (`jobIsDone` / `jobSpan` / `spanMap` / `jobsOnDay` / `isCarryDay` / `monthGrid`)
  that sit above `SchedulePage`; the field app's `MobileSchedule` imports the same
  ones, so "what's on Thursday" has one answer per device. Dates are compared as
  `YYYY-MM-DD` **strings** — they sort correctly as text, which sidesteps both Date
  arithmetic and the timezone bug `toISOString()` causes west of Greenwich.
  - **Finished jobs are hidden, and "finished" is a name list.** Stages are
    company-defined in Workspace setup, so there is no structural "done" flag to
    read; `DONE_STAGES` matches the final-stage names the shipped presets use
    (completed/done/closed/delivered/picked up/cancelled…), case-insensitively. A
    company that invents its own final stage name keeps seeing those jobs — that's
    the safe direction to be wrong in. The desktop page has a "Show completed"
    checkbox, default off.
  - **An unfinished job carries forward onto every day since its end date, through
    today** (`jobSpan().carried`), drawn in amber with a ↻. Work that ran long is
    still work someone has to do, and it belongs on today's square. It deliberately
    never projects past today — tomorrow's square is for what's actually planned —
    and the days it was genuinely booked for are not marked as carried
    (`isCarryDay` is true only *past* `planned`).
  - **The grid is `repeat(7, minmax(0, 1fr))`, not `repeat(7, 1fr)`.** A bare `1fr`
    floors at its content's minimum size, so one long job title widened its own
    column to 354px and squeezed the other six to 87px. With the floor at 0 the
    columns are always equal and the chip's text is what gives, via an ellipsis.
    Cell height is likewise fixed (`CAL_CELL_H`) so no week row is taller than its
    neighbours. Don't "tidy" either back to auto sizing — the squares being
    identical is the whole requirement. Overflow goes to "+N more", and clicking
    any day opens the full list (`ScheduleDayList`, shared by the modal and the
    phone's day panel).
- **The website's Daily Log asks exactly what the field app's daily log asks.**
  They always wrote to the same collections, but not the same amount of them:
  the phone could record equipment hours, materials fitted, loads hauled and a
  maintenance reading, and `DailyLogPage` could record none of it — a day logged
  from a desk was a thinner record than the same day logged from a truck, and
  the difference came off the bill. The desktop page now carries the same four
  sections, in the same order, under the same headings, and saves through the
  same helpers (`logEquipmentUsage` / `logMaterialUse`, `loads`, the maintenance
  patch onto the equipment record). `DLEquipmentEditor` / `DLMaterialEditor` /
  `DLLoadEditor` are the desktop dress on the *same row shapes* the field app
  uses (`emptyEquipRow` / `emptyMaterialRow` / `emptyLoadRow`) — if you add a
  field to one side, add it to the other or they drift apart again.
  - The desktop log used to file an entry under the job's **address**
    (`jobAddress || jobTitle`); the field app has always filed it under the
    **title**. The same job logged from both ended up under two names, and the
    billing filter, the job checklist and the crew's own "logged today" list only
    ever found one of them. The select now carries the job's id and the entry
    stores `jobName` = title plus `jobId`. Old rows keep the address they were
    saved with — nothing was rewritten.
  - What is deliberately *not* on the desktop page: "find nearby site" (a GPS
    match, meaningless at a desk) and photo attachment (that lives on the job
    itself, on the Jobs page).
- **Equipment is billed for its own hours, not the person's.** Both desktop entry
  points used to assume a machine ran for exactly as long as whoever logged the
  row worked, which is right by accident — a machine that ran two hours of an
  eight hour day was billed for eight, and there was nowhere to say otherwise.
  The Daily Log takes any number of machines each with their own hours; Time
  Tracking has an **Equip. Hrs** column beside its equipment picker that falls
  back to the row's hours when left blank, so nobody's existing habit changes.
- **Dictation can hang, so it is on a watchdog.** The Quick Command mic used to
  lock the command bar up: the browser's speech service will accept `.start()` on
  a phone — especially inside the installed PWA — and then never fire a single
  event, leaving the button showing "listening" while `.stop()` on a recogniser
  that never started did nothing. The only way out was killing the app. Now
  `stopListening()` is the one teardown path (detach every handler via
  `qcSilenceMic` *before* aborting, or the abort walks back into the teardown
  already running), a second tap always cancels, there is a visible **Stop**, and
  `armMic` guarantees one of those paths is taken: `QC_MIC_START_MS` (4 s) to
  prove the mic opens at all, re-armed to `QC_MIC_LISTEN_MS` (15 s) once
  `onaudiostart` fires so a long sentence isn't cut off. Don't "simplify" this
  back to trusting `onend`.
- **Nothing on the boot path is allowed to wait forever.** The whole app is behind
  one gate — the first auth check — and `setReady(true)` used to be reachable *only*
  from inside `supa.auth.onAuthStateChange`. That callback is not guaranteed to fire:
  on startup supabase-js refreshes the stored token before it reports anything, and
  if that call never comes back (backend unreachable or paused, phone offline, wifi
  that accepts the connection and then sits on it) no event is ever emitted and the
  app sits on "Starting BuildMyBill…" until it is force-quit. Offline was the worst
  of it — the field app is built to work with no signal, and a crew in a pit could
  not get past the splash to the safety forms already queued on their own phone.
  - `BOOT_AUTH_MS` (10 s) is a watchdog in `AuthProvider`: if the listener hasn't
    reported by then, the boot is decided from `storedSession()` — the
    `sb-<ref>-auth-token` row read straight out of storage, because at that point
    asking the library anything goes back through the machinery that just failed.
    A still-valid token carries on into `bootstrap()`; anything else lands on the
    sign-in screen with `bootStalled` set, which says why. It never races the normal
    path (`heard` short-circuits it) and a late event is handled exactly as before,
    so a slow-but-working connection self-heals.
  - `BOOT_DATA_MS` (45 s) wraps the three bootstrap queries in `withTimeout`, so
    "Loading your company data…" can't hang the same way.
  - `FullScreenLoader` grows a **Try again / Sign in again** pair after
    `LOADER_SLOW_MS`, and the pre-React `#boot` div has its own 15 s version for the
    case where a vendor script never loads. "Sign in again" is `hardResetSession()`,
    which drops the stored token itself rather than calling `signOut()` — signOut is
    a network call, and the network not answering is the reason we're on that screen.
  - Don't "simplify" any of this back to trusting the callback. Verified against five
    boot states (signed out; expired token + dead backend; expired token + offline;
    valid token + dead backend; valid token + offline) — the last four all hung
    forever before, and all four now reach a screen with buttons on it in ~10 s.

- **A job can be built from the phone** (`MobileJobForm`, the ＋ New job button on
  the field app's schedule). Jobs were website-only, which is the wrong way round
  for how work actually arrives — somebody rings while the truck is moving — so it
  got written on a hand and half of them never reached the system. It asks for
  what the Jobs page asks for, in the same order, and writes the same record,
  **including private-by-default visibility** (owners/managers only, same as the
  desktop form) and the `⛔ expired cert` marking in the crew picker. Location
  reuses the desktop's `LocationPicker` — address search, legal land description
  or a GPS pin — because a crew standing on the site has the best coordinates
  anyone is going to get. It starts on whichever day was selected on the calendar,
  and saving opens the new job's screen, since the next thing anybody wants is
  directions or a photo.
- **Change history hangs off `db` itself, not off each form** (`recordAudit`,
  `AUDITED`, collection `auditlog`). Every create/edit/delete through
  `db.create/update/remove` on quotes, jobs, timeentries, shifts, changeorders and
  payables writes one row: who (`CURRENT_ACTOR`, set at sign-in), when, which
  record, and field-by-field from → to (`auditDiff`; `5` vs `"5"` is not a change,
  line items are summarised by count). There are a dozen places that write a time
  entry; a history that relies on each one remembering to log is a history with
  holes. Viewed per record (`RecordHistory`, on the job, quote, bill) and company-
  wide on **Change History** (owners/managers only). **No SQL migration**, which
  also means the database does not yet stop someone deleting an audit row through
  the API. Locking that is a migration still to write; don't claim it's tamper-proof.
- **Time is logged against a task, not just a job** (`taskName` on `timeentries`).
  The company keeps one set list (Settings → Job tasks, `companies.settings.taskList`
  in `BRANDING_KEYS`, read through `jobTasks()` / `WS.tasks`); the crew picks, never
  types, because free text can't be added up. Until an owner saves a list, trades
  companies get `DEFAULT_TASKS_TRADES` and everyone else `DEFAULT_TASKS_OTHER`.
  `TaskSelect` keeps showing a task that has since been removed from the list rather
  than blanking the entry. The payoff is `taskBreakdown` / `TaskHoursTable`: hours,
  share, jobs and **average per job** by task, in Billing & Reports (respects its
  filters, in the CSV) and on each job.
- **Field writes go through the offline queue with `fieldQueued(() => …)`.** Inside
  it, `db.create/update/remove` route to the clock queue (`queueClockCreate` /
  `queueClockUpdate` / `queueClockRemove`, `bmb_clock_queue`) instead of the
  network, so the phone's daily log — time entry, equipment usage, materials,
  loads, maintenance reading, and edits/deletes from "today" — saves with no
  signal and syncs in order later. That is how the SAME helpers the office uses
  (`logEquipmentUsage`, `logMaterialUse`) work offline without offline twins. The
  queue's `update` op sends the whole record (last write wins). Don't route the
  desktop pages through it: an office with no internet should see the alert.
- **Service reminders run on use, not the calendar** (`serviceStatus`). Equipment
  can carry `serviceEveryHours` and/or `serviceEveryKm` plus the reading it was
  last serviced at (`lastServiceHours` / `lastServiceKm`). Due/soon (last 10% of
  the interval)/overdue is derived from `totalHours` / `currentMileage` on every
  render. A machine with an interval but no last-service reading says "needs
  reading" rather than assuming zero, which would flag everything overdue the
  moment an interval is typed. Every place a service/maintenance is recorded calls
  `markServiced(patch)` to capture the readings.
- **Sub & vendor bills (`payables`) are money going OUT, kept apart from payroll.**
  Payee, type (sub / equipment rental / supplier / other), job, their invoice #,
  amount, due date, and what's been paid (`amountPaid`, plus a `payments` list from
  "Record a payment"). Status (Overdue / Due this week / Part paid / Upcoming / Paid)
  is derived, never stored. The page shows the next 8 weeks of money going out, a
  bill's job cost shows on that job, and a sub's bills show on the sub.
- **Quote → job → invoice.** `Accepted` is a quote status: the client's yes. An
  accepted quote **stays a quote** and is the job's contract; invoices are their own
  documents linked by `jobId` (older ones match by `jobReference` title through
  `docJobId`). Change orders are `changeorders` records on the job (Pending /
  Approved / Rejected); approved ones add to the contract. `jobMoney(job)` derives
  quoted / change orders / contract / invoiced / left to bill — **all before tax**,
  so GST never reads as a mismatch — and the `issues` list: finished job with money
  unbilled, invoiced over contract, approved CO not on any invoice, pending CO on a
  finished job, quote out with none accepted, invoiced with no accepted quote,
  two accepted quotes. Shown on the job, the quote editor, the quotes list and the
  dashboard. `createJobInvoice` builds a progress invoice (a % of the quote, a set
  amount, or the balance) plus any approved COs; its lines carry `progressOf` /
  `changeOrderId`, which is how "already billed" is worked out — derived from the
  invoices, never kept as a running total that could drift from them. Invoicing
  a job still ends at an ordinary invoice to check and print; nothing is sent.
  "Finished" = job status matching `/complete|done|closed|finish/i`, since stages
  are company-defined.
- **Job profit is derived, never stored** (`jobProfit(job)`, shown by `JobProfitPanel`
  under Contract & billing on every job, and `JobsProfitCard` in Billing & Reports —
  both call the same function so they can't disagree). Owners/managers only.
  - **Brings in:** the contract (accepted quote + approved COs); before a quote is
    accepted, what's been invoiced; before that, logged work at the company's own
    rates (machine hours billed + materials billed + billable loads + mobilization).
    Labour has no billing rate, so it isn't in that last figure.
  - **Costs:** labour = hours × the person's *pay* rate × (1 + `labourBurdenPct`)
    (payroll taxes & WCB, asked in Workspace setup stage 2 and Settings → Job
    costing); fuel (below); materials at the inventory item's `unitCost`, never the
    sell price; trucking (below); sub & vendor bills. Machine wear, payments and
    insurance are NOT counted, and the panel says so.
  - **Anything it can't price goes in `gaps`** and shows as a warning — no pay rate,
    no material cost, no trip cost, no burn rate, no fuel price. Don't "tidy" those
    into silent zeros: a margin that's quietly too good is the failure this exists
    to prevent.
- **Fuel is opt-in** (`trackFuel` in `companies.settings`). Off by default: no fuel
  form anywhere and no fuel line on jobs. On: a `fuellogs` row per fill-up (machine,
  litres, $/L or total, hour meter or odometer) from the machine's page
  (`EquipmentFuelPanel`), the desktop Daily Log and the field app's Daily Log — all
  through `FuelFillForm` → `logFuelFill`, the phone's via `fieldQueued`. Fill-ups sit
  beside the daily log, not in a job row, because a machine gets filled at the tank.
  - Machine billing rates already include fuel, so fuel is a **cost** line only —
    never added to an invoice.
  - Litres on a job = machine hours there × `fuelBurn(eq)`: the machine's typed
    `fuelLitresPerHour` if set, else measured from fill-ups (litres after the first
    fill ÷ hour-meter span; needs two with readings).
  - Price = `fuelPriceOn(date, fuelType)` by `fuelPriceBasis`: litre-weighted average
    of that calendar month's fill-ups (default), of that Mon–Sun week, or the last
    fill-up before the work. No fill-ups in the window → nearest fill-up. Diesel is
    only priced off diesel when both sides know their fuel type.
  - A fill-up's reading moves the machine's `totalHours` / `currentMileage` forward
    (never back), so service reminders keep counting.
- **Truck trips: a load hauled or equipment moved.** Both are `loads` rows; a move is
  `loadType: "Moving equipment"` with `moved` (what went where), no yards, not
  billable (`loadRowRecord`, `TripKindToggle` on both daily logs). Each trip costs the
  job its typed `tripCost` (a hired truck) or the truck's `costPerTrip`. No SQL
  migration for any of this — new jsonb keys and one new collection.
- **Records open as full pages, not pop-ups** (`CRUDForm page`, `CRUDPage`). Create,
  edit and view on every CRUDPage section — and the warehouse form — replace the
  list with a page laid out like the quote editor: a sticky bar with Back/Save,
  fields grouped into cards by each field's `section`, wide inputs (`textarea`,
  `richtext`, `maps`, `multiselect`…) spanning the card. Under a saved record:
  "Your fields", attached documents (`record_docs`, the `job-docs` bucket under
  `records/<collection>/`), and change history. Pages with no `detail` of their own
  get `RecordSummary` (every filled field, grouped the same way); pages with one
  add `RecordSummary` for the fields they don't lay out themselves (`skip`).
  `listFilter` hides rows behind a switch — Jobs hides `JOB_HIDDEN_RE`
  (complete/done/closed/paid/invoiced) by default; On Hold stays visible.
  `recordTitle` names the page. Contracts have a rich-text Scope and Terms
  (`richtext` field type → `RichTextEditor`).
- **Your own fields** (`customFieldDefs` in `companies.settings`, keyed by
  collection; "⚙ Customize fields" on any full page, owners/managers). Types: text,
  long text, number, date, yes/no, dropdown. Values are flat on the record as
  `cf_<id>`, so history and exports see them. Removing a definition hides it; the
  saved values stay. This is separate from the older free-form `customFields`
  label/value list on Inventory and Warehouses, which still works.
- **Vehicle log book is a CRUDPage now** with 15 walk-around checks (the first
  three keep their original `brakesChecked`/`lightsChecked`/`fluidsChecked` keys),
  readings, fuel/DEF, defects with severity, trip. Passes = every check ticked and
  nothing "Major — out of service". A higher odometer/engine-hour reading is carried
  onto the matching equipment so the service reminders keep counting. Odometer is
  km (it was labelled miles before).
- **Haul loads keep `yards` as the quantity key** even when `unit` is tonnes or
  loads — the phone, daily log and Quick Command all write `yards`. `amount` =
  quantity × `ratePerUnit`, worked out on save. Trucks come from `isTruckType`
  (truck/semi/pickup in the type), trailers from type "Trailer".
- **Warehouse layout has three views.** Floor plan (the grid builder, unchanged),
  **Yard map** (`YardMap`: areas drawn on Esri World Imagery, stored on the
  warehouse as `yardAreas`; Esri's rural imagery runs out past zoom 17, so it's
  capped there and stretched — don't raise `maxNativeZoom`), and **3D view**
  (`Warehouse3D`: the floor-plan zones stood up to `zone.heightFt` inside the
  building's `lengthFt × widthFt × heightFt`, drawn on a plain canvas with
  back-to-front face sorting — deliberately no three.js). Esri's free tiles are for
  light use; heavy commercial use may need an Esri account.
- **Never call `notifyData()` to refresh a page you're standing on.** The shell keys
  `<main>` on `page + dataVersion`, so notifyData re-mounts the whole page and wipes
  its state — an open record page, a modal, the Safety tab. Use a local tick. A
  poller must use `db.refreshCollection(col, true)` (quiet) and re-render itself:
  Crew Locations used the loud version, which re-mounted the page, which re-ran the
  poll — a loop that closed the map the instant "View" opened it.
- **Safety opens everything as a full page too** — filling out a form (desktop),
  viewing a submission (with Print), the template builder (with who's filled it out),
  certifications (add/edit/view, fuller fields, attach a photo of the ticket), and
  equipment checks. `FullPage` is the bare frame; `PageChromeCtx` / `useHideChrome`
  let a section with its own header and tabs (Safety) hide them while a record is
  open. The phone's fill-out stays a bottom sheet.
- **Leaflet markers are drawn (`circleMarker`), not `L.marker`** — the vendored
  Leaflet has no pin image wired up, so a default marker renders as broken-image text.
- **Field time can be tracked against a contract** (phone daily log only:
  `openContracts`, `contractLabel`). The contract is its **own dropdown under the
  Job dropdown** — two separate picks, never merged. The entry keeps `jobName` /
  `jobId` as the job and adds `contractId` + `contractName` beside it (same on
  loads, equipment and material logs). Contracts for the picked job's customer
  are listed first; changing the job to another customer clears a contract that
  no longer fits, and a mismatched pick is flagged in amber.
  - **Clock-in deliberately has no job/contract picker** and clock-out bills
    nothing on its own. Brady's call (2026-12-02): billing a whole shift from the
    clock invites overbilling by employee mistake, so work only reaches a contract
    when someone chooses it on a specific logged entry. Don't add it back.
  - Finished/cancelled contracts drop out; a switched-off Contracts section hides
    the dropdown (the lawn-care preset switches Contracts off by default).
    **No SQL migration.**
- **Price list** (`companies.settings.priceList`, in `BRANDING_KEYS`; Settings →
  Price list = `PriceListCard`; the quote editor's 📋 Price list = `PriceListPicker`).
  The company's own services: group, name, how it's counted (per visit / hour /
  season / load…), rate, taxable. Ticking services in a quote adds them as
  ordinary line items, so nothing downstream changed. Works for any trade.
  `PRICE_LIST_STARTERS` (snow, junk, lawn, property, cleaning, trades) are
  service **names and units only, never rates** — a starter arrives with no
  price and can't be added to a quote until the company sets one. Don't add
  "typical" prices to the starters: a guessed rate on a customer's quote is
  worse than a blank. **No SQL migration.**
  - **Three doors, one list.** Owners and managers can edit it from Settings →
    Price list, from the 📋 Price list button on the Quotes & Invoices page
    (which also shows the 🧮 calculator's price card when one is loaded), and
    from ✏️ Edit services & prices inside a quote's picker. All three render the
    same `PriceListCard` and save to the same `companies.settings.priceList` —
    never give one of them its own copy.
- **Square footage** (`squareFeet` on jobs, contracts and Local Sites; `sqftOf`,
  `sqftSources`, `isSqftUnit`). A price-list service counted "per sq ft" (or
  "per sq ft per season") fills its quantity from a record's square footage in
  the 📋 Price list picker. The picker pre-selects the quote's linked job, else a
  record whose client matches the quote's Bill To name, else nothing — it never
  guesses a stranger's property. A company's own number field labelled like
  "Sq ft" / "Square footage" (Customize fields) is read too. The quantity is
  copied onto the quote line, so changing a property's size later doesn't
  rewrite old quotes. **No SQL migration.**
- **Quote calculator** (`qcPrice` / `QuoteCalculator` / `QuoteCalcCard`, the
  🧮 Price calculator button under a quote's line items). Prices a load from a
  pit, pile or supplier yard as four lines: material + haul (one-way miles ×
  tier rate) + road tax (taxed grid miles × the area's rate, half rate in the
  company's winter window) + fuel surcharge (diesel over a peg × litres per mile
  × round trip incl. inbound miles to a pile, plus per-loading litres, ÷ truck
  yards). **The engine is in the code; the numbers are not.** Every price, tier,
  truck, road-tax area, destination route and the diesel figure is the
  company's own data in `companies.settings.quoteCalc` (in `BRANDING_KEYS`),
  loaded from a JSON price setup on Settings → Quote calculator. This repo is
  public — never put a company's rates in `index.html`, not even as a preset
  or a test fixture.
  - **Cents:** nothing is rounded until the end — each line is its unrounded
    per-yard rate × yards, the lines are added, the total is rounded once
    (that is what the company calculator and `calcTotals` do; yards × the
    summed rate lands a cent off about 1 in 1,300). The quote lines it adds therefore carry an
    unrounded rate. Rounding each rate to the cent drifts the total off the
    company's own calculator; don't "tidy" it.
  - **No confirmed route, no price.** Delivered mode stays BLOCKED, with no
    total and no Add button, until someone fills in "Route confirmed by".
    What was priced, against which price date, and who confirmed the route is
    kept on the quote as `calcSources` (shown in the editor, never printed).
  - Miles round up once, *after* the pit access offset is added. A contractor
    customer is a tier choice made by the person quoting; the code doesn't guess.
  - **No SQL migration.** Note that `companies.settings` is readable by every
    active member of the company, so crew accounts can read the rates through
    the API even though only Settings (owner) edits them. Locking that down needs
    a migration.
- **Not built: video compression.** Photos are already downscaled and queued
  offline; videos upload at full size and still fail with no signal. Parked on
  purpose — the heaviest to build and the least used.

---

## Current state

The workspace customization layer is built and validated locally (not yet deployed at the
time of writing). Note: an existing owner with no `setupComplete` flag — including the
owner's own live company — lands on the guided setup once on their next sign-in, and can
skip it to keep the stock construction wording.

All planned work through this project's second build phase is **done, tested, and live**:
market-priced subscriptions page, "Remember me", map locations, job photos/videos with
per-photo customer sharing on quotes, the field-app PWA (installable, iPhone-safe),
efficiency time-tracking, daily-log polish, in-app location lookup, private-by-default
jobs, mobilization cost, job & quote documents, equipment maintenance totals.

**Quick Command** (branch `worktree-quick-command`) adds a natural-language command
bar — type or say what you want done and it performs the matching existing action,
or read it off a photo. Sixteen actions; all on-device, no external service.
Possible next steps for Safety: emailing an admin when a certification is about to
lapse (the plumbing exists in `emails.sql`), and required-certification rules per
form or per job.

Possible next steps discussed but not built: online payments (Stripe) on invoices,
QuickBooks/accounting sync, native mobile app, quote-document attachment already done.

---

## Continue on a new Claude account / machine

The app is not tied to any Claude account. To keep working under a different account:

1. **Same machine (just switched Claude account):** nothing to move — the code is
   already in this folder and pushed to GitHub. Start Claude Code **inside this
   folder** so it reads this `CLAUDE.md`, and continue.
2. **New machine:** install Git + GitHub CLI, then
   `git clone https://github.com/BradyHoltvogt/buildmybill` and start Claude Code in
   the cloned folder. That's the entire app. (Optional: install the same tools noted
   in "Deploy & test workflow".)
3. **Access you already own and keep** (log in with your normal credentials — unchanged
   by the Claude account switch): the GitHub repo, the Supabase project, the Wix domain,
   and the Resend account. Claude only ever *guides* changes to these; you hold the logins.
4. First thing a fresh session should do: read this file, run `git log --oneline -15`
   to see recent history, and load the app locally via `serve.ps1` to confirm it builds.
