# GVSI SLI Tracker — Changelog

All notable changes to the **GVSI SLI Tracker** Progressive Web App are documented here.

---

## [Unreleased]

## [1.30.3] — 2026-12-10

### 🧭 The archived-month list does not depend on one flagged row

The list the merge reads used to be `sli_mtd` rows where `is_overall_total` is true. A month
whose overall row was missing, or written without the flag, dropped out of the picker and
the calendar while its figures sat in the table — and once the sheet purged that month there
was nothing left to fall back on. Every row now names its month, the label is rebuilt from
`month_key` so the archive and the sheet use the same name, and an empty MTD read falls back
to `sli_monthly`'s months. A month still appears only when its rows actually load, so a
failed read is never mistaken for an empty month.

## [1.30.2] — 2026-12-10

### 🗓️ A month archived after a release is not pinned by the service worker

November 2026 was archived to Supabase on 2026-12-06, but stayed missing from the
Executive MTD picker and the Provincial calendar: the archived-month list the app first
saw was the one from before the archive, and it kept being answered from the service
worker's cache. Supabase REST reads are cross-origin GETs whose URLs never change, so the
generic cache-first branch stored the first answer and returned it for the life of the app
version, even with `cache: 'no-store'` on the request. Cross-origin requests now go to the
network; only this origin's own files are cached. The archive is still re-read every load,
so a month appears on the next refresh after it is archived, with no release and no hard
refresh.

## [1.30.1] — 2026-12-02

### 📈 YTD performance leads the Year-to-Date section

The Executive Overview's Year-to-Date hero now shows the **YTD percentage of the annual
target** as its headline, with the finished-month pace badge beside it. The **plan-to-date**
comparison stays as a smaller bar — actual against the plan through the selected month, with
its LAG/HIT band and the behind/ahead figure — so the annual number still has the mid-year
context that makes it fair to read.

## [1.30.0] — 2026-11-10

### 🗂️ Past months come from Supabase, the running month from the sheet

The Provincial calendar and the Executive month picker could lose months depending on when
the page was opened. The merge loaded archived RAW rows only for the selected month and its
neighbour, then dropped **every** archived month from the sheet — so August and September
vanished as soon as a load merged October, and a month archived just before a load could stay
missing for the five-minute index TTL. Two changes: the archive month list is now revalidated
on every load (the cached copy is only the failed-read fallback), and every archived RAW
month is folded in, not just the selected one. A month is only dropped from the sheet when its
Supabase rows actually arrived, so a failed read falls back to the sheet instead of blanking
the month. The merge also stops at the running month: past months are Supabase's, the current
month stays the sheet's. The Developer console's Data source diagnostics now updates on each
read instead of waiting for its ten-second tick. The Executive MTD picker likewise stops at
the running month, so a December section the sheet has pre-created no longer appears while
November is still being worked.

### 🗄️ A closed month is archived with its Monthly Progress projection

`sli_monthly` used to be written best-effort after `sli_raw_daily` and `sli_mtd`, and the
archive gate only counted the first two — so a failed monthly write still let the month be
purged. October 2026 landed that way: `sli_raw_daily` and `sli_mtd` held all 11 rows per plan,
`sli_monthly` held none. The projection is now part of the same verified transfer: its row
count and `value` sum are read back before anything is deleted, and a month that fails the
check is neither purged nor trimmed and is retried on the next run. October 2026 was
backfilled from `sli_mtd` (33 rows, 11 per plan), so the app can read the closed month from
Supabase on its own.

### 📋 New module — RJO Report

The shared workbook's `RJO Report` tab (`gid=198146385`) is now its own screen, beside the
Installation SLA Breakdown: province × `DOABLE` / `NOT DOABLE` / `FULL NAP`, the sheet's own
`total` row as `OVERALL TOTAL`, and a summary card for each of the four figures. It is
plan-agnostic — FIBERX, BIDA and SME read the same tab — and it is fetched best-effort beside
the aging report, so an unpublished tab omits the screen instead of failing the sync.

- **Webview**: a sortable, searchable table with a proportional `MIX` bar per province.
- **Mobile**: one card per province with the same bar and a three-up legend, then the pinned
  total card — a different layout, the same figures.
- **Placement**: after SLA Breakdown in the webview utility menu and in the mobile navigation
  bar; `?view=rjo` opens it directly, like `?view=aging`.
- **Cached with the rest** (`gvsi_rjo_<plan>_v<version>`), so a plan switch renders it at once
  and it survives an offline reload.
- **Per-plan breakdown**: the module switches between `All Plans` and the workbook's
  `RJO-FIBERX`, `RJO-BIDA` and `RJO-SME` tabs, each drawn in the plan's own colour
  (#5423C7 / #D32F2F / #008B74).

### 🗓️ A month that has just closed keeps reading its own DATA tab

The Monthly Progress strip had gone back to ₱262,984 for SME's October while the Month-to-Date
card beside it read ₱290,741: the live-target override was keyed to the *calendar* month, so
the moment October closed the strip fell back to the year's plan (`sli_targets`), whose
October was still the copy taken on `Oct 7`. The `DATA`-tab targets now follow the month on
screen, and stay out of any month the archive already covers — so a month that has closed but
is not archived yet reads the tab, and once archived it reads its own row. The plan was
corrected to match: `Aurora`'s missing ₱27,757 is now in `sli_targets`, so the year's annual
target carries the same October as the strip.

### 🎯 The running month's target comes off the plan's own DATA tab

The Executive Overview showed two different figures for the current month's target: the
`MONTHLY TARGET` card read it off the `MTD` tab, while the Monthly Progress strip read it off
the year's plan (`sli_targets`) — the plan copied out of `TARGET 2026`. The plan is a statement
about the year, seeded once and edited by hand, so a month still being worked outgrows it. SME's
October made that visible: the plan still said ₱262,984 while the sheet's own `DATA` tab had
been raised to ₱307,529, and FIBERX's October was the same defect one province wide (`Isabela`
229 on the tab, 224 in the plan) — so the strip kept printing a figure the sheet had already
left behind.

The running month's targets are now read from the plan's own `DATA` tab — FIBERX DATA,
BIDA DATA and SME DATA, the tab the velocity chart already reads — at the latest date it
carries, in its own `TARGET` column (`N` on FIBERX and BIDA, `P` on SME). The strip, the
province grid's current-month column and the plan-to-date headline all agree with the
Month-to-Date card from now on. Every other month is untouched: the year's plan still states
them, the annual target is still the plan's own, and a closed month still takes its target from
the archived row beside its figure. Only the provinces the `DATA` tab names are replaced — it
lists ten of the plan's thirteen — so a province it does not track keeps the plan's figure
rather than a zero nobody stated.

The Developer console says which of the two spoke: the running month's target is badged
`target: the plan's own DATA tab` (with the day the row was read on hover) instead of the
year's plan.

### 🔍 The Developer console shows where each province-month came from

The console has said, month by month, which read supplied the Monthly Progress strip —
`sli_monthly`, the record, the year's own target plan, or nothing at all. That is one row per
month, and a month is sourced once as a whole, so it could not show the provinces a month's
read leaves out: the archive writes twelve-province months and the plan lists thirteen, and
September's archive holds ten. The section now reads the same vocabulary one level down, as a
province × month grid — one cell per province per elapsed month, colour-coded by the same
four names — so a month that reads `sli_monthly` as a whole still shows which of its provinces
that month's read never named. A cell reading `year plan` is the one worth finding: nobody
measured that province-month, so the only number behind it is the year's own target plan.

### 🧪 The deployed app is driven in a browser, not only read

Every check of the Year-to-Date change was made by reading the source and rendering the
components on a server, because the dashboard sits behind a sign-in gate — nobody had driven
the real thing in a browser. The deployed app is now checked end to end (`npm run test:e2e`,
Playwright, against GitHub Pages rather than a dev server). One test needs no account: the
deploy loads, the version gate lets the current build through, and `verify_login` refuses a
wrong password. The other signs in and checks the section against `sli_targets` itself — that
the app read the plan table for the active plan, that it never touches the retired `YTD 2026`
/ `TARGET 2026` tabs, and that the months still ahead and the annual total equal what the
database holds, computed from the database during the run so a corrected target is not typed
into the test as well.

## [1.29.0] — 2026-10-07

### 🎯 The year's targets and the province list now come from Supabase too

`YTD 2026` and `TARGET 2026` were still fetched on every visit for the two things nothing else
held: the year's **monthly and annual targets**, and the **province list** the grid is written
in — thirteen provinces, three of which (`Cagayan`, `Kalinga`, `Apayao`) no `RAW DATA` block
carries. Both are now copied **once** into `sli_targets` and read from Supabase, which leaves
the app with no reason to read either tab at all: the Year-to-Date section is built from the
year's own target plan and the app's own record, and the shared worksheet is a place a human
edits the plan rather than a source the dashboard reads.

- **`sli_targets`** — one row per plan × month × area: the target that month was asked for, and
  the plan's own `row_order`. It carries the *monthly* plan rather than one annual figure per
  province because the section needs three different things from it — the target under each
  cell of the strip, the plan to date behind `% of plan`, and the year a province is measured
  against.
- **The annual target is stated, not summed.** It is the total of the province's twelve rows —
  the figure the worksheet's `TOTAL` column prints, and the one `scripts/targets-seed.cjs`
  refuses to differ from — and it has to be stated, because the effective series is shorter: a
  month the record holds zeroes every province the record does not list, so FIBERX's `Aurora` is
  95 in `AUG`, a month the archive covers from a twelve-province list without her, and the
  overridden series adds up to 334 where the plan's year is 429.
- **The province list is the plan's own order**, so the grid comes out the way the plan is
  written instead of in whatever order the first archived month happened to list its areas.
- **`scripts/targets-seed.cjs`** prints the seed (`supabase/seed-year-targets.sql`, 468 rows)
  from a `TARGET` export of the shared workbook, and refuses to emit anything it cannot prove:
  every province's twelve months must add up to the `TOTAL` column the tab prints for that row,
  and every plan's block must list the same provinces in the same order. Re-running it is how a
  new year's plan is loaded; re-running it after a correction replaces the plan with the
  corrected one.
- **Both tabs are gone from the code path.** `fetchYearTables`, its 24-hour cache and keys,
  `YTD_URL` / `TARGET_URL`, the `parseYearTable` parser that understood the tabs' block layout,
  and the two diagnostics that existed only to compare the record against the worksheet
  (`summarizeWorksheetDependency`, `summarizeSourceClashes`) are all deleted — the section no
  longer has a second source to disagree with, so the panels that reported on it are gone rather
  than left showing nothing.
- **What the console shows instead.** *Data source diagnostics* gained a **Year target plan**
  block: the rows the read returned, provinces × months, the annual total they add up to, whether
  they came from Supabase or the cache, which read wrote them (`worksheet` for the copy above),
  and the same *next conversion* countdown the archive schedule uses. The *Monthly Progress*
  block now names a month's figure as `sli_monthly`, `record`, or **nothing read** — the last
  being the case worth chasing, since a month no read held is a zero nobody measured.
- **A corrected target lands without a reload.** A manual **Sync Data** now re-reads
  `sli_targets` the way it already re-checks the archive index — `fetchYearTargets(plan,
  { force: true })`, in the same round trip and before the load. The plan read is cached for
  five minutes and a plain plan switch may legitimately be served from that cache, so without
  this a row corrected in the database could sit invisible until the TTL lapsed or the page
  was reloaded. The Developer console says which happened: the **Year target plan** block
  labels a read the sync forced, and records the press with the number of target reads it
  forced, so pressing the button and watching the count move is how you tell it reached the
  database — even when the rows that come back are the ones already cached.
- **The section still degrades, and still says so.** Without `sli_targets` — offline with no
  cache, a fresh project, a failed read — it is built from the record alone and the annual
  target, remaining, required pace and projected-year figures go absent rather than partial,
  exactly as before.

Verified against the worksheet path it replaces, on live data: **3,264 checks over three plans
and three months, 0 failed** — every province-month figure and target, every field of every
row, all twelve cells of the strip, the annual totals, and the rendered Year-to-Date report and
provincial table, byte for byte. The degraded path is rendered too, and its banner and dashes
are asserted rather than assumed.

## [1.28.0] — 2026-10-07

### 🧭 The Year-to-Date section no longer needs the year tabs

`YTD 2026` and `TARGET 2026` were the last two reads the section could not do without: each is
one big tab holding a block per plan, and when either fetch failed the whole section vanished
behind "no year-to-date figures". That stopped being necessary once `sli_monthly` began holding
every elapsed month, so a failed read of the worksheet now rebuilds the section from the app's
own record instead of losing it.

- **What it is rebuilt from.** `sli_monthly` supplies the months *and* the province list — its
  rows carry an area each, in the plan's own order — and the live `MTD` tab supplies the running
  month's figure and its target, which is the one month the tabs are the only other source for.
- **What it cannot know, it says.** The annual targets and the months still to come live only in
  those two tabs, so a rebuilt section reports everything measured against the year as absent
  (`annualTargetKnown: false`): the Annual Target, Remaining and Required Pace figures read as a
  dash rather than measured against the months the record happens to hold, and the strip's
  months still to come lose their targets. The headline — actual against the plan to date, % of
  plan, pace, projection — needs only the months that have happened, and is unchanged.
- **The running month's target can differ**, because the two sheets are maintained separately and
  disagree about a month that is still being worked: FIBERX's Isabela reads 229 in the `MTD` tab
  and 224 in `TARGET 2026` today. The record's own answer is used, so the strip agrees with the
  Month-to-Date card beside it rather than with a tab that could not be read anyway.
- **The empty state now says what actually happened** — the two tabs could not be read and the
  record holds no 2026 month for the plan — instead of the stale claim that the tabs cover BIDA
  and FIBERX only.

Verified by rendering both modes from live data: every finished province-month identical figure
for figure and target for target, the same 13-province list, the same strip cell for cell, and
the plan-to-date differing only by that one live-month target.

### 🗂️ Every elapsed month now reads from `sli_monthly`

`sli_monthly` was only ever as complete as the archive, and the archive only began in August
2026 — so January to July, and SME's August, had no row at all and the strip fell back to the
shared `YTD 2026` / `TARGET 2026` worksheet for them. The table is now the app's **priority
source for every elapsed month**: the strip and the provincial grid read it wherever it holds
a month, the live month still comes from the sheet, and the year tabs are left holding only
the months still to come, the annual targets and the province list.

- **The missing months were backfilled** out of those two tabs —
  `supabase/seed-monthly-progress.sql`, one row per area per closed month, for all three plans:
  FIBERX and BIDA `JAN–JUL`, SME `JAN–AUG`. SME's August is in the file because the archive's own
  rows for it predate the MRC columns and hold ticket counts where the plan is measured in pesos.
- **A month is seeded only when the plan cannot already read it.** The guard is per month, not
  per row: a month the archive owns is left alone whole, so nothing here walks over a month the
  tracker measured itself, and re-running the file once the archive has picked a month up changes
  nothing.
- **No figure moved.** The dashboard's own numbers were compared before and after, province by
  province and month by month; only the read behind each month changed.
- **Each row says which read wrote it** (`source`: `archive` from the archive job, `worksheet`
  from this backfill), and the Developer console badges a backfilled month as such rather than
  counting it as the tracker's own measurement.

### 🔍 Which read each Monthly Progress month came from

The strip answers "how did the year go" one cell at a time, and a cell has two figures that can
come from two different places — the month's delivered total and the target under it. Nothing on
the dashboard says which, and now that `sli_monthly` supplies a closed month, "the worksheet has
this month" and "the archive has this month" look identical.

The Developer console shows it per month, next to the worksheet dependency it mirrors: the
strip's own figures, and for each the read behind it — `sli_monthly`, the record (the live `MTD`
tab's month, or `sli_mtd` for a closed one), or the year tabs — with a second badge when the
target comes from somewhere else. The counts read straight off the computed year
(`summarizeMonthlyProgressSources`), so the panel cannot disagree with the strip it describes.

### 📅 Monthly Progress now comes from Supabase, not the worksheet

The Executive Overview's Monthly Progress strip drew every month from the shared `YTD 2026`
worksheet, and the archive could only correct the months it happened to state in the plan's own
units. When September was closed into Supabase the sheet gave up the month, so the strip had
nothing left to read.

A closed month is now its own record. The archive job writes `sli_monthly` — one row per area
per closed month, the month's figure and the target it was asked for — in the same run that
writes `sli_raw_daily` and `sli_mtd`, derived from the rows that run just verified. The
Year-to-Date section reads a past month from there, figure and target together.

- **The current month still comes from the live sheet.** `sli_monthly` only ever holds closed
  months, so October reads exactly as it always did, and the worksheet keeps the months still to
  come, the annual totals and the province list.
- **A row carries its own units** (`measure`: `net` for SME's collections, `count` otherwise).
  A row that cannot be stated in the plan's units is dropped whole, so SME's `2026-08` —
  archived before the MRC columns existed — stays the worksheet's month instead of putting a
  174 beside its 465,023.
- **The target side is archived with the figure**, so the strip no longer needs `TARGET 2026`
  for a month the archive holds. The Developer console names those months.
- **Already-archived months were backfilled** from `sli_mtd`, so August and September 2026 read
  from Supabase immediately: FIBERX 2,543 / 2,790, BIDA 523 / 381, SME ₱324,195.54 for
  September.

### 🗄️ A month the archive holds is never remembered as empty

A closed month's rows are cached forever, which is only safe if what was cached is an
answer. `{ rows: [] }` is not: a select denied by RLS answers `[]` with HTTP 200 rather
than an error, so an empty body can be a permission or outage artefact rather than "this
month has no rows". Once such a read was remembered, the month read 0 for the life of that
app version — and by then the sheet had been purged, so nothing else could supply it.

September 2026 was reading exactly that in the Executive Overview's Monthly Progress strip
for FIBERX, BIDA and SME. The month is in Supabase and reads 2,790 / 381 / 324,195.54
there; a browser holding a remembered empty read had no way back to it.

- **An empty payload is no longer cached** — a month that comes back with no rows is
  reported in the Developer console (`mtdError` / `rawError`) and asked for again on the
  next load.
- **A remembered empty is retired on sight** — the stale entry is dropped from both stores
  rather than trusted, so a browser already in that state repairs itself.
- **The month list follows the same rule** — an empty archive index is not remembered
  either, because remembering it would hide every archived month at once.

## [1.27.0] — 2026-10-06

### 📏 A chart's measure travels with its series

The Velocity card read its measure from the plan — one `collectionBased` flag — and applied it to
everything it drew. That is right almost always, because the caller hands SME its NET collections.
But the plan's measure and the series' measure are two different facts, and only the first one holds
when a money plan has no money series to show.

The series now carries its own measure, set where it is built, and the card reads it there.

- **The bars, their tooltips and the running average follow the series** — a series that fell back
  to ticket counts is never written, named or captioned as money
- **The plan's own figures stay in the plan's measure**: the rate SME has to run at, the drift from
  an even track and the requirement the dashed line draws are money, because SME's target is
- **The chart draws only while the two agree.** A money plan with no money series is left with
  ticket counts, and counts drawn to a peso-per-day line are the invisible bars this chart was
  fixed for once already — so it charts nothing and says which series it is waiting for, rather
  than charting the wrong thing under a correct-looking line
- **FIBERX and BIDA are untouched** — their series and their target are both counts, so the two
  measures have always agreed there

### 📊 The hero's 30-day sparkline plots money on SME

The sparkline under SME's Achievement Rate was the one thing on the card still counted in
installations: a line of 0–12 a day, sitting directly beneath a peso achievement rate, a peso
month-end projection and two peso collection cards.

The hero and the Velocity card now draw the same window in the same measure, from one series.

- **On SME the line is money**: the month's daily collections, the same series the Velocity bars
  are drawn from, instead of `TOTAL COMPLETED` counts
- **The delta beside it is money too** — `-₱1,786 (-56%)` where the same window previously read
  `+25 (+36%)` in installations
- **The window names its own length**: a money plan's series is the month to date, so early in a
  month it reads `5-DAY` where a ticket plan reads `30-DAY`, and the tooltip gives both the
  measure and the exact range it covers
- **FIBERX and BIDA are unchanged** — they still count completed installations, because that is
  what their target is measured in
- **The label follows the series, not the plan**: if a money plan's NET column were ever blank
  there is no money to plot, so the hero falls back to its counts and drops the peso sign rather
  than printing `₱` over counted installations

### 🗺️ A day in Velocity breaks down by province

The day dialog that a bar opens said the day came in short, and by how much. It could not say which
areas made up what it did bring, or which stood still — the question a supervisor asks next, and the
one the provincial table answers only for a whole month.

The dialog now carries the day's own split by area, taken from the same trend tab the bar is drawn
from: every area's figure for that day, its share of the day, and the areas that produced nothing.

- **In the plan's own measure**: a ticket plan reads each area's `TOTAL COMPLETED` for the day; SME
  reads money, so each area's day is that area's `NET` step since its own previous reading inside the
  month — the same cumulative-counter rule the overall chart already uses, because NET is a running
  month-to-date figure that resets at the month boundary
- **Sorted by what it brought**, so the areas that carried the day sit on top and the share bars make
  the concentration visible at a glance — `Benguet ₱3,213 · Nueva Vizcaya ₱1,874 · Ilocos Norte
  ₱1,606`, then seven areas at `—`
- **The laggards are named, not hidden**: an area with nothing that day is listed with an em dash
  rather than dropped, and a caption closes the section — `Benguet carried 48% of the day; 7 of 10
  produced nothing` — so a day that came up short says where the gap was
- **It reconciles**: each day's areas sum exactly to the figure the bar above them draws, on all
  three plans
- **A gap in the window can no longer move a label onto the wrong day**: the bars paired each date
  with its value before dropping the days with no reading, where filtering the values alone would
  have slid every later date — and now every later area split — one bar to the left

## [1.26.0] — 2026-10-06

### 👆 Tapping a day in Velocity opens its figures

The Velocity chart could say only that a day came in under the line — that is what a rose bar is.
The figure behind it lived in the bar's `title`, which a pointer can hover and a finger cannot, and
which says nothing at all on a phone.

Every bar in the chart is a button now. Tapping one opens that day's own figures, the way tapping a
month in the Monthly Progress strip opens the month's.

- **The day, laid out**: what it brought in, the rate it had to meet, and the difference between
  them — `Collected ₱1,428 · Required that day ₱11,022 · Short by ₱9,594`. A day that met the rate
  reads `Above by` in emerald instead, and a month whose target is already cleared says so rather
  than showing a shortfall of zero
- **The day in context**: its share of the day's requirement (`13%`), and the running total through
  that day — the month to date on SME, the last N days on a ticket plan
- **On SME everything in it is money**, because the bar and the dashed line above it are money; on
  FIBERX and BIDA it is completed work, in counts, so the same dialog serves all three plans
- **The tooltip stays** for a pointer, and each bar names its own day and figure for a screen
  reader, so the chart can be read without hovering
- **It closes** on the backdrop, on `Escape` or on the Close button — a sheet at the bottom of a
  phone, a centered card from `sm` up, the same shape as a month's details

## [1.25.0] — 2026-10-06

### 📈 SME's velocity chart plots money, not tickets

SME's Executive Overview showed the VELOCITY card's figures — `₱4,195/day` against a `₱11,022/day`
requirement — over an empty chart: the amber required line, the two dates, "30 days of completions",
and nothing between them.

The bars were the plan's `TOTAL COMPLETED` column, a count of 0–12 a day, drawn to scale against a
peso-per-day requirement of 11,022. Every bar landed on the chart's 1.5% floor — about 1.6px, in the
same dark red as the card behind it. A count was being compared with an amount because the series
the chart was handed never asked which measure the plan is read in — the pace beside it (ACTUAL,
REQUIRED, the drift from an even track) is NET, the figure SME's target is measured against.

- **SME's velocity is charted in money.** A bar is one day's collection, taken from the month's
  running `NET` counter. NET is a month-to-date total rather than a daily one — 30 Sept closes at
  324,195.54 and 1 Oct opens at 3,213.39 — so a day's figure is the counter's step since the reading
  before it. October's five days read `₱3,213 · ₱6,694 · ₱5,088 · ₱4,553 · ₱1,428`, which is the
  20,975 NET the card above already shows
- **The window is the current month on a money plan.** The step can only be taken inside one month:
  subtracting September's closing total from October's first reading would hand October's first day
  a negative. The axis therefore runs 1 Oct → 5 Oct and the caption counts *collections*, where a
  ticket plan keeps its 30 days of *completions*
- **The figures around the chart follow that measure too** — the ACTUAL and REQUIRED rates, the
  drift from an even track and each bar's tooltip are written as pesos, so `-28,626` reads
  `-₱28,626` on SME
- **The accelerating / slowing verdict waits for a run of days.** Early in the month a money plan's
  recent window is the whole month, and reading that against the month-to-date rate compares a
  figure with itself
- **FIBERX and BIDA are untouched**: their 30-day bar chart of ticket completions renders exactly
  as it did, and nothing on a plan without a `NET` column builds a money series at all

## [1.24.0] — 2026-10-01

### 📱 Tapping a month in Monthly Progress opens its details

The strip has always explained a month through its `title` — `Aug · 465,023.00 of 419,464 target
(111%)` — which a pointer can hover and a finger cannot. On a phone the cell was a guess. Every cell
is a button now, and tapping it opens that month's figures.

- **The same facts the tooltip carries**, laid out: what the month delivered, the month's target,
  and the percentage between them. Nothing new is invented for the dialog
- **A month that has not been reached says so** — the target alone, and "not yet reached", rather
  than a delivered figure that reads as a zero
- **A sheet on a phone, a centered card from `sm` up**, portaled to `document.body` so the strip's
  own horizontal scroll cannot clip it. Backdrop click and Escape close it, as the Executive Report does
- **A phone is not the only beneficiary.** The title tooltip stays for a pointer, and the cell is a
  real button: focusable, keyboard-activated, and announced as opening a dialog

### 📅 SME's Monthly Progress keeps its decimals

SME's Year-to-Date strip is the one place in the app where a whole year is read in pesos — 413,275
for January, 465,023 for August — and it wrote those amounts as whole numbers. The delivered figure
now keeps its two decimals on a large screen, the way the Net Collection figure does.

- **`465,023.00` at `lg`, in the cell and in its tooltip.** The shortened form below `lg` is
  untouched: `465k` is a glance at the shape of the year, not a figure to audit
- **The monthly target underneath stays whole**, and so do the hero and the four stat cards above
  the strip — the same rule the `TARGET` column and the Monthly Target card follow. Only the amount
  the month *delivered* is money collected
- **`formatNumberExact`** joins `formatNumber` and `formatPesoExact` in `dataProcessor.js`:
  thousands separators, two decimals always, `—` where the figure is absent
- **A count plan is unaffected.** BIDA and FIBERX keep whole numbers in the same strip

### 💰 SME's Net Collection keeps its centavos

Net Collection is money, and the sheet carries it to two decimals — but two roundings stood between
the sheet and the screen, so `₱41,988.13` was read as `₱41,988`. In the app the figure went through
a formatter written for a ticket count (`maximumFractionDigits: 0`); in `RAW DATA` the column
itself was formatted `#,##0`, and the CSV export writes what a cell shows. Both are fixed: the app
formats the figure as it stands, and the source column shows the centavos it has always held.

- **Executive Overview → Net Collection** — the headline card now reads the amount as it stands,
  to the centavo
- **Provincial Breakdown → NET** — every area row, the `OVER ALL TOTAL` row and the mobile card
  list, so a province's own collection and the region it sums into are written in the same unit
- **`formatPesoExact`** joins `formatPeso` in `dataProcessor.js`: two decimals always, with the
  sign outside the symbol (`-₱1,234.50`) and `—` where the column is absent. `formatPeso` is
  untouched, so `GROSS` and the money `TARGET` still read as whole pesos
- **`SMESCRIPT.gs`: `RAW DATA` column `O` (NET) is `#,##0.00`.** It sat inside a `C:P` run of
  `#,##0`, so the column displayed — and exported — whole pesos while the cell held the centavos.
  `C:N` (the counts, `LAST MTD`, `GROSS`), `P` (TARGET) and `Q` (%) are unchanged, and the `MTD`
  tab already carried `GROSS`/`NET` at `#,##0.00`, so the two tabs now agree
- **SME's script has to be re-pasted**: its build id moved to `1.24.0+22051347` (`Show Version`).
  The version in that stamp names the release the file ships in, so it moves with every bump while
  the hash behind it moves only when the code does — which is why an entry written before a release
  names the version before it, at the same hash. The formats are applied by the import
  (`applyRawDataFormat`), so run **Full Sync** once after pasting — a reload alone would not touch
  them. FIBERX and BIDA are untouched: their `RAW DATA` has no collection columns
- **A count plan is unaffected.** FIBERX and BIDA render no peso figure from this path, and the
  `NET` column only exists on a plan that measures collections

## [1.23.0] — 2026-09-30

### 🗂️ An archived month carries every area the plan works in

A closed month's area list was taken from its **last day**, so a province that reported on the
12th and not on the 31st was archived as if it had never existed — and a province whose block the
month's report never carried got no row at all. `Aurora` is the second case: `sli_mtd` holds
twelve rows for `bida` / `2026-08` while the plan works in thirteen areas and `YTD 2026` carries
her. The app was left holding one source's silence against the other source's figure, which is
how a non-zero worksheet cell could look like data the record agreed with.

- **The list is the plan's, not one day's.** Every area the month's own rows name on any day,
plus every area the plan names on the mirror's most recent date — so a mid-month-only province
keeps what it did, and an area the report never mentioned still gets its row
- **A covered area with no rows is archived as zeros**, never left out: for a closed month, "no
rows" and "no work" are the same finding, and an explicit zero is what lets the two sides be
compared province by province. A nonzero worksheet cell beside a covered area is now a reported
disagreement rather than an unaccounted figure inside a region total
- **No figure moves.** An appended zero adds nothing, the `OVER ALL TOTAL` row is still the
sheet's own, and the rows that carry figures are unchanged — BIDA's August region total is still
523, with its own `Kalinga` 17 and `Apayao` 5 exactly as the record has them
- **The MRC columns are mirrored, not invented.** A zero row carries `GROSS`/`NET` as 0 only
when the month's own rows carry them at all, so a count plan's zero row is not given a collection
column its report has no room for, and SME's is not left blank
- **Takes effect on the next archive run.** A month already in `sli_mtd` keeps the rows it has
until it is archived again, which for a closed month means a fresh run while it is still in the
mirror window — the area list is read at archive time, never back-filled by the app

With the area list no longer deciding which areas a month can speak for, BIDA's August was settled
at the source instead: `YTD 2026`'s `AUG` column now reads `Aurora` 0, `Kalinga` 17, `Apayao` 5 and
`Cagayan` 131 — the record's own figures — so all thirteen provinces agree on both sides, the
region is still 523, and the console reports nothing for the month. `2026-08` was not re-archived:
it no longer needs to be, and September's archive is the first that carries `Aurora`.

### ⚖️ BIDA's August is 523, not 540

Which source a month comes from was decided province by province, so a month the archive held
only in part still read the worksheet for the provinces the archive did not list — and the region
total came out as one source's cells added to the other source's month. BIDA's `2026-08` was the
live case, and 540 was the wrong number.

The two sides actually agree about that month. The archive holds twelve rows for `bida` /
`2026-08` — Abra 16, Apayao 5, Benguet 31, Cagayan 131, Ifugao 10, Ilocos Norte 53, Ilocos Sur
36, Isabela 149, Kalinga 17, Mountain Province 0, Nueva Vizcaya 61, Quirino 14 — and they sum to
**523**, which is what the archive's own `OVER ALL TOTAL` row for the month says. The worksheet's
August column totals 523 as well; only its province labels disagree on three rows, with its
`Aurora` cell holding the same `17` the archive files under `Kalinga`, and its `Kalinga` holding
the `5` that sits on `Apayao` in the archive.

- **The month's source decides the whole month.** Once the record speaks for a month, every
province in it comes from the record, and a province the record does not list counts as zero in
it. Reading the worksheet for exactly the provinces the record leaves out is what produced 540:
half of one source's month added to all of the other's
- **BIDA's August now reads 523** in the YTD view, the region row and every export, and the series
still adds up as the sum of its province rows
- **The archive decides it from its own contents.** Which months it speaks for is derived from
the overrides themselves — a month with no figure this plan can use contributes no entry — so
the rule that decides a month's source and the rule that reports on it cannot disagree
- **A worksheet-only month is untouched.** SME's `2026-08` archive row is twelve ticket counts
with no `NET`, so it speaks for no month at all and August stays the worksheet's, whole
- **The console says the cell is *withheld*, not *added***. `partialMonths` reports the `Aurora`
cell as a figure that was left out of the total — it looks like data, and it is not counted —
while the province-level disagreement between the two sides stays reported as it was

Verified with a self-contained probe built on the archive's real twelve rows and the worksheet
shape around them: the region reads 523 and never 540, the record's own `Kalinga 17` / `Apayao 5`
stand, `Aurora` reads 0 for the month the record defines, a month the record does not hold is
still the worksheet's whole, and the two console reports name the withheld cell and the
disagreeing province pair. Build clean.

## [1.22.0] — 2026-09-30

### 🏷️ A pasted script can say which build it is

Pasting a plan script into its Apps Script project leaves no trace: the sheet behaves and
looks the same whether the editor holds today's file or the one from before the last change,
and the only way to find out was to notice a fix not happening. Each script now carries a
build id, and **Show Version** in the plan menu reports it — so the question "did my paste
land?" has an answer you can read off the sheet instead of inferring from behaviour.

- **The build id is `version+hash`** — the app version plus a short hash of the hand-maintained
head and the generated template. Any edit to either one, and every version bump, changes it,
so two copies can be compared by eye
- **It is generated, never hand-written.** `scripts/apps-script/sync-gs-tail.cjs` computes it
per plan as it renders the shared tail, so there is nothing to remember to update — and
`--check` treats a file whose stamp no longer matches its own head as stale, which is what
stops the stamp from quietly lying
- **The menu item is logged as well as alerted**, so whoever ran it has the answer in the
Executions log too
- **Stamped into all three plans**, each with its own hash — the heads differ, so the three
build ids differ, and a wrong-file paste is visible rather than plausible

### ⚡ The MTD formatting pass writes once, not once per row

`applyMTDFormatting` set the number format of every data row with its own sheet call. Once
`generateMTDReport` had been taught to build its grid in memory and write it in one call, that
pass became the dominant cost of a sync — roughly 160 round trips on a year of sections, pure
running time against Apps Script's six-minute limit. It now reads the block's values and its
number formats, replaces the format run of each data row inside that matrix, and writes the
whole block back in a single call.

- **~160 round trips become 3** — one `getValues`, one `getNumberFormats`, one
`setNumberFormats` — so the formatting pass stops being the thing a sync waits on
- **Every format outside this pass's business goes back exactly as it was read.** The title, the
month labels, the AREA headers and the blanks keep what they carried, which is what stops a
month label holding a stray date format from turning into a long Date string — the case the
row-shape test exists for
- **Which rows are formatted did not change**: the same skip rules (title, AREA header, blank
label, month label, any label with no figures) and the same columns — B..L on SME, B..K on BIDA
and FIBERX, with the column after the run left alone
- **All three plans, proved rather than assumed.** Each script is loaded into a VM with a
stubbed sheet that records every call, and the formats it writes are compared cell for cell
against the implementation it replaces: identical across a 140-row fixture, with the round
trips down from 141 to 3

### 🔗 The PACE chips count, and the URL carries the filter

Two things the Provincial table's chips could not do: say how many areas they held without
being clicked, and survive being sent to someone. Each chip now carries its own number —
**All 10 · On pace 3 · Behind 1 · Critical 5** — and the active chip and the area search ride
in the query string, so `?plan=sme&date=2026-09-28&pace=behind&area=ilo` opens that exact
table for whoever the link reaches. The existing **Copy link** button picks both up for
nothing, because it copies the URL the app keeps in step.

- **A chip's number is what the chip would return**, not the plan's total. It is counted after
the search, because the search and the chip intersect: with "ilo" typed, **Behind** means the
areas in Ilocos, which is what a click hands you and what the number says
- **A chip with nothing behind it dims** — and its tooltip says how many areas it holds — but
stays clickable, because the empty table it opens is the answer to "really, none?"
- **The counts cannot drift from the rows.** Both come from the same searched list, so the
table shows exactly the number of rows the active chip claims
- **The filters live in the URL and not in localStorage**, unlike plan/date/month/view. A filter
hides rows, and a table that opens empty because of a chip someone clicked days ago reads as
missing data rather than as a filter. A shared link carries it; a plain table keeps a plain
URL, and clearing the chip or the search removes the param instead of spelling out a default
- **The app's own URL write never drops them.** The plan/date/month/view effect rebuilds the
query string around whatever is already there, so stepping through dates with a filter on
keeps the filter — and the search box is capped at the 60 characters a share link will carry

### 💰 The Executive Report reads SME in pesos

The one-pager's **Provincial Standing** table judged a province's pace by how many
installations it had completed while printing a peso target in the column beside it. On SME a
month of 27 installations against a ₱62,098 target is under one percent of it, so every area in
the table read **Critical**, and the ranking put the province with the most tickets at the top of
a list whose other column was money. The sheet is now read the way the plan is measured — NET
against the peso target, the same figure the dashboard's PACE column and the achievement rate
already use.

- **The ranking, the printed cells and the pace badge all use one basis**, so the table can no
longer sort provinces by one figure and badge them by another. On SME the column is headed
*Net Collected* and every amount is a whole peso; on a count-measured plan nothing moves
- **An area with no NET is left out of the table** rather than paced and ranked on its ticket
count — the same rule the year-to-date totals already apply to a money plan
- **The KPI row speaks the same unit**: *Net Collected* against the peso target, with a peso
*To Go*; *Total Completed* and its counts are unchanged on FIBERX and BIDA
- **The pace pills finally carry their words.** They were rendering as an empty coloured pill,
so colour was the only signal a reader had — which is why "always Critical" was so easy to
believe once every area was compared against the peso target
- **`computeAreaPace` no longer falls back to the ticket count** on a plan whose target is
money: with no NET there is no pace to compute, and the area answers `—` instead of a false
Critical, in the report and in the daily table's PACE chips alike

### 🎯 The PACE chips return what the PACE badges show

The filter buttons after the search bar judged a row by one figure while the PACE column
beside it judged it by another. A collection plan paces **NET** against its peso target; the
filter was still reading the ticket count, so on SME every area that had collected 27 MRCs
against a ₱62,098 target looked like it belonged under `Critical`. On Sep 28 that made
**On pace** and **Behind** return no rows at all, while **Critical** listed all nine areas —
including the three that were on pace.

- **`paceOf` is now the one call the badge and the chips both make**, with the plan's
measurement basis passed through it, so the two cannot drift apart again
- **A count-measured plan is untouched.** FIBERX and BIDA return the same rows they always
did; only a plan whose target is money answers differently, and it matches its own badges
- **Search and a chip still intersect**, and an area with no target at all still answers to
neither filter — it keeps its `—`

### 🚀 A release is one command

A release used to be four edits that had to agree: bump `package.json`, promote the CHANGELOG's
`[Unreleased]` section to `[x.y.z]`, commit, and push a tag. The release workflow then checks
that tag against the version and publishes that section as the notes — so the two halves could
only be put together in the right order by hand, and a working copy is not a safe place to
remember an order.

- **`npm run release <version>`** does the whole thing — `major`, `minor`, `patch`, or an
explicit version. **`--dry-run`** prints the edits, a real diff of each file and the commit
message without writing anything, and **`--no-push`** stops after the tag
- **It refuses rather than half-does it.** An empty `[Unreleased]` section (the notes would be
empty and the release job would fail), a version that does not move forward, a tag that
already exists, or a branch other than `main`. Nothing is written when it refuses, and the
run stops with a reason instead of a commit
- **Only the version files and the scripts it re-stamps go into the commit**, whatever else
happens to be staged in the same working copy. The promoted section is read back by
`scripts/extract-changelog-section.cjs` — the very command the release workflow runs — before
the commit is made, so a section that cannot become notes is caught while the files can still
be put back
- **The plan scripts are re-stamped in the same commit.** Each one carries the version in its
build stamp, so a bump re-renders all three and commits them with the version files —
otherwise every script would keep claiming the version before last and `--check` would refuse
all three. The preview in `--dry-run` renders them for real, in a throwaway copy, and shows
the one-line diff
- **It refuses when those scripts have uncommitted changes**, because a re-render reads the
working copy: an unrelated edit sitting in a plan script would otherwise ride into the release
commit as though the release had written it
- **`package-lock.json`'s own version fields are kept in step as well.** They had drifted to
`1.8.0` against `package.json`'s `1.21.0`: nothing installs from them, but a lock that names
a version thirteen releases old is a claim someone will eventually believe. The next release
brings it back into line
- **Afterwards it says what to check** — the deployed `version.json`, which is the thing that
makes every open app update itself; the release page the tag publishes; and a reminder to
re-paste the plan scripts when the released work changed them, since that one part of a
release is still done by hand in the Apps Script editor. A release that only moved the build
stamps is not one of those: the reminder compares the scripts with that single line taken out,
so it fires when the code changed and stays quiet when only the version moved

## [1.21.0] — 2026-09-29

### 🩺 The Developer console says when the record and the worksheet disagree

A month both sides hold is read from the record, so the worksheet's version of it is not shown,
not corrected and not mentioned. The August mismatch that started this was found by eye, holding
`MONTHLY PROGRESS` up against the spreadsheet. The **Data source diagnostics** section of the
Developer console now reports it instead.

- **`summarizeSourceClashes()`** in `utils/yearTables.js` walks every province-month both sides
  carry and compares them, beside the rule that decides which side is displayed. A gap has to
  clear both a relative and an absolute threshold (0.5%, and 2 of the plan's own units), so
  single-digit rounding on a small count stays quiet while 12% on any figure does not
- **The 12% is not an arbitrary pick.** SME's `MTD` carries `GROSS` and `NET` and
  `GROSS = NET × 1.12` exactly, so a worksheet column read in the other basis shows up here as
  a uniform 12% across every area — which is the one guess a reader should be able to make
- **A record month that cannot be expressed in the plan's units is reported too**, and separately.
  These are not disagreements: SME's archived `2026-08` is twelve ticket counts with no `NET`, so
  the record says nothing at all about August and the worksheet is the only voice. The console
  names those months and why, because silence there is indistinguishable from agreement
- **Checked against the live exports, the live `MTD` tabs and the archive rows**, rendered through
  the panel itself, it reports two things on today's data. **BIDA's August**: `Kalinga` reads 5 in
  the worksheet against the record's 17, and `Apayao` 0 against 5 — the two areas where the
  archive's August rows and the tab part company, and the sheet's own `TOTAL` row agrees with
  either pairing, so nothing else would have caught it. **SME's August**: twelve province-months
  the record holds but cannot express. FIBERX agrees on all twelve province-months it holds, a
  one-unit rounding gap on a small count stays quiet, and a plan with no record at all says
  nothing
- **A month the record covers only in part is reported too.** The provinces the record holds
  decide the month's source, and the ones it does not keep their worksheet cell — which is the one
  way a month's own total can come out larger than either source's. Every archived month in
  `sli_mtd` was written from a twelve-province area list with no `Aurora`, so **BIDA's August now
  reads 540 where either source alone says 523**: the archive's twelve rows add to 523, the tab's
  `Aurora` cell holds `17`, and the archive's `Kalinga` holds that same `17` — `Aurora` is 0 in
  every other month of the year. The console names the month, the count and the added figure
  instead of leaving a number nobody can account for
- **Observation only.** Nothing reads the result back; this changes no figure on the dashboard

### 🧮 SME's month is money, and the record may only contribute money

`MONTHLY PROGRESS` and the two year tabs disagreed. `YTD 2026` says SME delivered **465,023** in
August; the strip showed **174**. The fault was not which side wins — it was what the record is
allowed to *say*.

- **SME's record contribution was a ticket count.** The plan is measured in money, NET against a
  peso target, but the override read `LAST MTD`: the archived `2026-08` row (`last_mtd` 174, with
  `gross` and `net` null, written before the MRC columns existed) put a count beside eleven months
  of pesos. `buildOverrides` now takes the plan's basis, so a collection-based plan contributes
  NET only, and a record row with no NET at all contributes nothing rather than standing in for
  money. That archived row therefore has nothing to say about August, and the month falls to the
  worksheet — which is the honest outcome, not a workaround
- **Precedence is unchanged: the app's own record still wins for any month it holds** — the
  archived month in Supabase first, then the live `MTD` tab — and the worksheet fills only what
  the record does not carry. The record is the app's own measurement, taken at trim time and
  immutable afterwards; the worksheet is a cell somebody maintains. August now reads from
  Supabase on FIBERX and BIDA, as it should, and the earlier "record first" rule is restored
  along with the fix that actually mattered
- **Checked against the live exports:** SME and BIDA reproduce `YTD 2026` exactly for `JAN`–`AUG`
  and `TARGET 2026` for all twelve months — SME reads 413,275 · 404,880 · 556,719 · 382,557 ·
  227,753 · 555,365 · 452,037 · 465,023 — with `SEP` taken from the live `MTD` tab (SME 290,900,
  BIDA 341)
- **The dependency report follows the same rule**, so it names the side that really supplied each
  province-month: `S` archived in Supabase, `L` the live sheet tab, `W` the worksheet. August now
  reads `S` on FIBERX and BIDA (12 provinces each) and `W` on SME, and September reads `L` on all
  three

### 📱 `MONTHLY PROGRESS` — the delivered figure reads short on a narrow screen

Twelve month cells share the strip, and a seven-figure delivery — `413,275` — needs about 54px
of text inside a cell that is only 30px wide on a phone, so one month's digits ran into the
next one's. Every delivered figure now falls back to a shortened form below `lg` and returns to
its exact value where the cells are wide enough to hold it.

- **`formatCompact()`** in `utils/dataProcessor.js` floors to one decimal and adds `k` or `M`:
  `413275 → 413.2k`, `414880 → 414.8k`, `899 → 899`, `1250000 → 1.2M`. Floored rather than
  rounded, so a delivered figure never reads as more than it is
- **The exact figure is not lost** — it is still in the cell's `title`, beside the target and
  the hit ratio, and it comes back in the cell itself from `lg` up
- **The cell floor grows from `44px` to `64px`**, sized against the shortened text, so the strip
  gives up a month of width and scrolls a little sooner instead of letting digits cross borders
- **`lg` is the break where the exact figure returns** because that is where the strip is
  genuinely wide enough for it (measured: 73px per cell at a 1024px viewport, and `413,275`
  needs 68px; the earlier break would have left it 2px short)

### 🔢 `MTD` columns read at a glance — one number format per column, per plan

The `MTD` sheet mixed formats across the row: `K` (`TOTAL INCOMING`) carried no format at all,
so a large figure arrived unthousands-separated, and `LAST %` showed two decimals on the plans
where one is enough. Each column now has one format, applied to every synced row.

- **FIBERX and BIDA:** `B`–`I` and `K` are `#,##0`; `J` (`LAST %`) is `0.0%`. `K` is newly
  formatted and `J` loses a decimal
- **SME:** `B`–`H` and `K` are `#,##0`; `I`–`J` (`GROSS`, `NET`) are `#,##0.00` — thousands
  separator and two decimals, because those two are read as centavo-precise collections; `L`
  (`LAST %`) stays `0.00%`
- **A row left holding a stale date format is repaired on the next sync.** The formatter used
  to decide "is this a data row?" from the *type of `B`*, and a cell that still carries an old
  date format comes back from `getValue()` as a `Date` rather than a number — so the test failed
  and that row was skipped, every time. BIDA's first October row read `12/30/1899` across `B`–`K`
  (its `17` target showing as `January 1900`) while every row under it read correctly, because
  only that one row had ever been date-formatted. A data row is now recognised by its *shape* —
  a label in `A` and figures in `B`–`K` — so the format is rewritten no matter what the cell is
  holding
- **The formatter reads once per block and writes once per row.** The whole `A`–`K` block is a
  single `getValues()`, and each data row is a single `setNumberFormats()`, in place of two reads
  and up to five writes per row
- Title, month labels, `AREA` headers and blank rows are still skipped
- All three `.gs` must be re-pasted into Apps Script for this to reach the live sheets

### 🧾 SME — the `MTD` report day is a day that carries a collection

`RAW DATA` column `Q` (the sheet's own `%`) never reached `MTD` column `L` (`LAST %`), and
`GROSS` / `NET` came out as `0` for every area. The figures were being read correctly — the
report was being built from the wrong day.

The sheet pre-creates the rest of the month as blank day blocks. Those blocks carry the
month's `MTD` and `TARGET` forward but hold no collection at all, and their `%` is the sheet's
own `MTD ÷ TARGET` (`0.04%` for `137` against `307,529`). v1.19.0's report-day rule was "the
last day that carries a target", and that day is one of those blanks: September 2026 reported
from **Sept 30** — `GROSS 0`, `NET 0`, `LAST % 0.04%` — where **Sept 28** held `325,808` /
`290,900` and `94.59%`. Running `SMESCRIPT.gs` itself against today's `RAW DATA` reproduced the
live `MTD` sheet row for row, blanks included, before the fix.

- **The report day is now the last day that carries a peso collection.** The target rule stays
  as the fallback, so a plan with no MRC block (BIDA, FIBERX) keeps the report day it had —
  `verify-archive.cjs` passes 30/30 on both
- **A numeric `0` in `RAW DATA` `Q` no longer turns into a blank `LAST %`.**
  `String(row[16] || '')` swallowed it; `#DIV/0!` and `0.00%` still come out verbatim
- **The archive derives its `MTD` rows by the same rule** (`deriveMtdArchiveRows_`, in the
  shared tail template, so all three scripts move together). `verify-archive.cjs` now also
  proves a blank pre-created block is never the report day and that the archived `OVER ALL`
  row carries the month: **41 checks on SME**, 30 on BIDA and 30 on FIBERX
- **One harness check still fails on all three plans** — "and with no later month to start at
  it refuses too" — because the live window has rolled to include `2026-10`. That failure is
  pre-existing and data-driven: the unmodified script fails it the same way
- **`SMESCRIPT.gs` must be re-pasted and a Full Sync run** before `MTD` fills in: the app reads
  `MTD`, and only the script writes it. The tail changed, so `BIDASCRIPT.gs` and
  `FIBERXSCRIPT.gs` are re-paste candidates too

## [1.20.0] — 2026-09-28

### 📈 SME — MTD and NET COLLECTION as the headline cards

An SME month is read in two numbers: how many were installed and how much of the target was
collected. Both now sit directly under Achievement Rate, so they are the first thing seen
after the achievement figure, and the peso target they are judged against is spelled out
beside the collection.

- **`TOTAL INSTALLED (MTD)` is back on the Executive Overview.** The month's ticket count
  (`LAST MTD`) had nowhere to show on a collection plan — the collection cards stand in for
  the Total Completed card — so it now has its own headline card
- **MTD and Net Collection are the headline pair**, at a size between the hero and the cards
  below. Gross Collection, Monthly Target (with its gap to target) and Total Incoming move to
  the supporting row, restyled to match the card the other plans use
- **Count plans are unchanged** — FIBERX and BIDA still show Total Incoming / Total Completed
  / Monthly Target / To Go exactly as before

## [1.19.0] — 2026-09-27

### 💰 SME MRC Collections — GROSS / NET / TARGET

SME's `NEW REPORT` grew four columns (`GROSS`, `NET`, `TARGET`, `%`) when its MRC collection
block landed, and the tracker was reading the old layout: it took `TARGET` from what is now
the `GROSS` column, so every SME target was **`0`** and `%` was the collection figure divided
by nothing. The target and its collections are now carried end to end — sheet → `RAW DATA` →
`MTD` → dashboard → Supabase archive.

- **A plan can now measure money instead of counts.** `src/config/plans.js` gains
  `collectionBased: true` on SME. Gross Collection, Net Collection and Monthly Target replace
  the Total Completed / Monthly Target / To Go trio on the Executive Overview, and `GROSS` /
  `NET` join the Provincial table before its pinned `MTD · TARGET · %` group. BIDA and FIBERX
  are untouched — they still read their unconditional rows, and their `RAW DATA` / `MTD`
  keep the 15- and 11-column shapes they always had
- **Achievement is measured on `NET`, not `GROSS`.** The target is a net figure, so `%`,
  `To Go`, `Variance` and the pace badge are all `NET ÷ TARGET`. `GROSS` is carried beside it
  but never used as the yardstick, and the two are formatted as pesos (`₱470,270`) rather than
  bare counts
- **The workbook, not the script, decides the columns.** Both the import and the archive read
  `RAW DATA` / `NEW REPORT` by **header name** (`GROSS`, `NET`, `TARGET`, `%`), so the same
  script serves SME's 17-column block and the 15-column one the other plans still use — a
  missing header simply reads as `null`. The old code's positional reads (`row[11]` for the
  target) are what broke SME in the first place
- **A month whose target is not filled yet no longer reports a false achievement.** SME's
  September 26–30 blocks have `TARGET = 0` / `% = #DIV/0!` until MRC is entered, and Aurora
  has a blank target; a blank or zero target now renders as `—`, and the MTD report-day rule
  takes the month's figures from the **last day that actually has a target** rather than from
  a blank trailing row
- **`SMESCRIPT.gs` must be re-pasted and a Full Sync run** before any of this is visible: the
  app reads `RAW DATA` / `MTD`, and only the import rewrites them. Then **Archive Closed
  Months to Supabase** stores each closed month's `gross` / `net` / `target`.

### 🗄️ Archive — collections columns

- **`sli_raw_daily` and `sli_mtd` gain `gross` and `net`** (`numeric`), so a closed month's
  collections are archived alongside the counts. Migration `sme_collections_columns`, in
  `supabase/schema.sql` and applied to the project; already present in production and
  verified via `information_schema.columns`
- The archive now derives `LAST MTD` / `GROSS` / `NET` / `TARGET` / `LAST %` by header name
  and takes them from the report day, and the harness (`verify-archive.cjs`) proves it against
  SME's real block: `GROSS = 47027`, `NET = 41988`, `TARGET = 62098` read from column `N`,
  `%` `"67.62%"` verbatim, and the whole-block `90.62%`. **39 checks pass on SME**; BIDA and
  FIBERX still pass their 30
- The SME fixture's mirror is now `'SME DAILY'!A:O`, and the trim/preview/rollback checks
  derive the end column from the fixture instead of assuming `M`

### 🐛 Fixes

- **A blank cell no longer falls back to the old column position.** Reading `RAW DATA` by
  header name only went half way: the fallback to the old position still ran whenever a cell
  was blank, and SME's `%` is blank on every day before a target is filled. The old `A:M`
  index 14 is exactly where `NET` now sits, so those days reported the whole net collection as
  the achievement rate. A row's own column key is now authoritative when it declares that
  column — blank or not — and the positional fallback runs only where the row genuinely lacks
  it, which is what keeps BIDA and FIBERX's 15-column `RAW DATA` mapping correctly
- **The pinned `TARGET` column has room for the money it now holds.** A peso target of
  `₱307,529` was clipped to `47` at the old 96px. Each pinned column's `stickyRight` offset is
  the summed width of the columns to its right, so the three widths now come from one set of
  constants and a wider `TARGET` moves `MTD`'s offset out with it

### 📚 Documentation

- `docs/DATA_PIPELINE.md` — the per-plan `RAW DATA` / `MTD` shapes: SME's 17- and 13-column
  blocks with `GROSS` / `NET` before `TARGET`, and the header-name rule
- `docs/ARCHIVE.md` — the collections columns and the report-day rule in the derived MTD
  figures; the mirror's end column is now per plan (`A19:M` on BIDA/FIBERX, `A19:O` on SME)
- `docs/DATASOURCE.md` — where the collection figures are read (Executive, Provincial,
  Compare) and which archive columns hold them

## [1.18.0] — 2026-09-24

### ✨ Features

- **The Developer console now shows whether each plan's sheet actually let a month go.** The
  trim's verdict — moved or refused — only ever reached one cell, `LAST_ARCHIVE` in that plan's
  `CONFIG` tab, so a month that was safely in Supabase but still sitting in its sheet looked
  exactly like one that was never due. The console reads each plan's `CONFIG` tab (each has its
  own gid) and shows the switches plus the last run's verdict, with the refusal translated into
  English — including the one that matters most, `PLAN_SHEET_TRIM_ENABLED`: a plan can hold its
  window while its `CONFIG` says `ARCHIVE_TRIM = TRUE`. The recorded line is quoted verbatim
  underneath, because it is evidence and should not be paraphrased away. Read outside the
  dashboard's data path: a plan whose `CONFIG` cannot be read breaks only its own row
- **SME's window moves too, so all three plans now shed an archived month.** SME's August 2026
  reached Supabase and passed the gate on 2026-09-24 (`archived 13 RAW + 13 MTD rows`), and the
  run then recorded exactly why nothing left its sheet: `Formula trim: hindi isinagawa — hindi
  naka-enable ang formula trim para sa sme (PLAN_SHEET_TRIM_ENABLED = false)`. `ARCHIVE_TRIM`
  was already `TRUE` in its `CONFIG`, and that is the point of the split — the `CONFIG` row
  decides *whether* a run may shrink a sheet, the per-plan constant decides whether *this*
  plan's history is certifiably in the database yet
- **FIBERX's window can now move too**, so its archived months leave `FIBERX NEW REPORT` the
  same way BIDA's leave `BIDA NEW REPORT`. The per-plan switch is on for all three plans now.
  FIBERX's archive of August 2026 reached Supabase with `PLAN_SHEET_TRIM_ENABLED = false`,
  which is why its window had not moved yet — the CONFIG's `ARCHIVE_TRIM` could not act alone,
  by design
- **A window written as `!A:M` is read as row 1 instead of being refused.** FIBERX's mirror
  names its range with whole columns and no start row, which the parser used to reject as
  "not an `A<n>:M` IMPORTRANGE" — a spelling, not a difference in meaning. It now parses,
  and the formula written back is always the explicit `A19:M` form, so a plan cannot be
  locked out of the trim by how its range was typed

- **The spreadsheet can finally stop growing.** A month that has been copied to Supabase and
  verified can now be taken out of `NEW REPORT` even when that tab is a live `IMPORTRANGE`
  mirror — by moving the range's start row past it, `A1:M` to `A19:M`, instead of deleting
  formula output. The archive previously refused outright: removing a spilled formula's rows
  does not remove data, it tears the formula out of `A1`, which is what had to be pasted back
  by hand on 2026-09-21. The mirror's block layout, cell types and 13-column contract are
  untouched, because the range still spills whole rows straight from the source
- **The new start row is read from the source spreadsheet**, not counted in the mirror. The id
  and tab name come out of the formula itself, so the answer stays correct when rows near the
  top of `BIDA DAILY` are deleted; if the source cannot be opened it falls back to counting in
  the mirror, and the audit line says which was used
- It runs **once per archive run**, after every due month has been uploaded and verified. The
  trim now has **its own switch, `ARCHIVE_TRIM`, and it is `TRUE` by default** — pressing
  *Archive Closed Months to Supabase* (or letting the 02:00 trigger run) is now enough for the
  archived month to leave `NEW REPORT` as soon as Supabase is verified to hold it, with no
  second setting to remember. It no longer rides on `ARCHIVE_PURGE`, which stays `FALSE` by
  default because deleting rows from a hand-encoded tab is the one step that cannot be taken
  back: a window move is a single range that **Restore Full History** undoes, so the two acts
  are gated separately. `Setup / Edit CONFIG Sheet` seeds the new key
- The two switches now answer different questions, and the audit line says so. With
  `ARCHIVE_TRIM = FALSE` the run reports `hindi naka-TRUE ang ARCHIVE_TRIM, kaya hindi
  gumagalaw ang window ng …` instead of a generic "nothing was deleted", so the reason a sheet
  did not shrink is readable from `LAST_ARCHIVE` alone
- Two new menu items: **Preview Formula Trim** (the formula it would write and each guard's
  verdict, writing nothing) and **Restore NEW REPORT Formula (full history)** (back to `A1:M`,
  then a Full Sync). Enabled for all three plans (`PLAN_SHEET_TRIM_ENABLED`, a constant in
  each generated `.gs`)

### 🐛 Fixes

- The archive harness now proves the trim end to end: one **real** (non-dry) run of
  `archiveClosedMonths` with `ARCHIVE_PURGE = FALSE` and `ARCHIVE_TRIM = TRUE`, with the three
  Supabase calls held in memory so the checksum gate is judged against what the run actually
  uploaded rather than against a hand-fed answer. It asserts the month is archived, the window
  moves to September in the same pass, no rows are deleted, and the run's own `LAST_ARCHIVE`
  line records both halves
- **The window never narrows past a month the database does not have.** Every month older than
  the new start must have been archived *in that same run*, or the trim refuses and reports
  which month it would have dropped. It also refuses when there is no later month to start at —
  a month whose successor has not been filled yet stays in the sheet for a day rather than
  leaving the mirror empty — and it never moves backwards
- **A move that does not land is undone.** `IMPORTRANGE` recalculates asynchronously, so after
  writing the formula the run waits for the spill to actually reach the new month; if it does
  not settle within 20 seconds the old formula is written back and the audit line says so. That
  check is also what catches a source sheet whose rows shifted under the trim
- **SME's harness fixture was a placeholder** — an unnamed source workbook and an `A1:M`
  formula — so SME could only ever pass the stand-down path and its trim was never exercised.
  It is now pinned to the real `SME DAILY` (gid `1619266816`, one of two similarly named tabs
  in that workbook) with the whole-column `!A:M` spelling its mirror really uses, and SME runs
  the same 30 checks as the other two: `A1:M → A19:M`, 497 → 479 rows, no `deleteRows`
- **The harness now reads the tab the mirror actually names.** Its BIDA fixture fetched the
  source workbook's first tab — an older report also called "BIDA" — so it was exercising a
  sheet no plan reads, and it went red the moment that tab was edited. It is pinned to
  `BIDA DAILY`'s gid now, and FIBERX's fixture is pinned to `FIBERX DAILY`, whose whole-column
  `!A:M` spelling it renders with the same "absent row means row 1" rule the script uses

## [1.17.0] — 2026-09-23

### ✨ Features

- **The Provincial Year-to-Date table exports to CSV.** One row per province plus the overall
  total, with every column the table shows — `YTD`, `PLAN TO DATE`, `% OF PLAN`, `ANNUAL TGT`,
  `% OF TGT`, `REMAINING`, `REQ / MO`, `PROJ` and the `PACE` verdict — behind a small download
  button in the table's own header. `PLAN` and `THROUGH` lead every row, so the file still says
  what it covers after the filename is gone, and percentages and rates are rounded to two decimals
  rather than flattened to the table's own rounding, so a reader can check the fraction
- The file always holds **every province**, even with a pace filter applied: the `OVER ALL TOTAL`
  row it carries covers all of them, and a filtered file would contradict its own total. A province
  with no verdict exports the reason (`Starts Sep`), not the machine value, and the build is a pure
  function (`buildYtdCSV`) separate from the download (`exportYtdCSV`), so the exact bytes can be
  tested without a browser

## [1.16.1] — 2026-09-23

### ✨ Features

- **The Provincial Year-to-Date table now shows the share of the annual target each province has
  actually completed.** A new `% OF TGT` column sits beside `ANNUAL TGT`, so the two yardsticks in
  the table are finally both stated: `% OF PLAN` (YTD against the months elapsed — the fair read
  mid-year) and `% OF TGT` (YTD against the whole year). On mobile, where there is only room for
  one, the card now carries the annual figure and labels it `of target`, because the annual target
  is what the year is judged on
- **The annual figure is tinted by the pace verdict, not by its own percentage.** 46% in September
  is not a failure, so the monthly thresholds would have painted the entire column red and taught
  the reader to ignore it. The chip now takes the colour of the `PACE` column beside it — green,
  amber, red — so one row never carries two contradicting verdicts, and a province with no verdict
  yet stays neutral
- **The Year-to-Date table's last column is now called `PACE`, not `STATUS`.** It holds the same
  verdict the daily table's `PACE` column holds, from the same three-way vocabulary as the filter
  chips above both tables, so the two tables now name the same thing the same way

### 🐛 Fixes

- **A province with no pace verdict now says why, instead of showing a dash.** BIDA and FIBERX
  Aurora are 0 in the worksheet for every month JAN–AUG and 26/28/25/26 and 83/83/85/83 from SEP
  on — its target has not started, so there is no finished-month target to measure August against
  and the app refuses to invent a verdict from zero. `—` read as missing data, so the cell now
  reads **`Starts Sep`**, a province with no target at all reads **`No target`**, and January reads
  **`Too early`**. The remaining-month pace is unaffected and still shown: Aurora needs **81/month**
  for the last three months against a 334 target

## [1.16.0] — 2026-09-23

### ✨ Features

- **The dashboard now answers for the year, not only the month.** The Executive Overview gains a
  **Year-to-Date** section and the Provincial Breakdown a **Year-to-Date** table, both driven by
  two new tabs in the shared workbook — `YTD 2026` (completed installations, one column per month)
  and `TARGET 2026` (that same grid as the monthly target plan, plus each province's annual
  target). Neither exists anywhere in the app today for the months before August 2026, and the
  targets for the months still ahead existed nowhere at all
- **The projection is stated as work, not as a percentage.** Per province and for the portfolio:
  remaining installations to the annual target, the pace the remaining months need after this
  month's own target is accounted for, and where the year lands if the finished months keep their
  average pace. Example — BIDA Benguet, September 2026: 470 achieved against 526 planned, 181 left
  after September's target, so **60 per month** across October–December
- **The verdict is judged on finished months, never on a partial one.** A province is not called
  behind on the 2nd of the month for not yet delivering the whole month. The headline percentage
  is measured against the **plan to date** rather than the annual target — in September, 47% of a
  year is not a failure, and a bar measured against December would say it was — while the progress
  bar fills against the annual target, because that is the number being filled
- **Every figure that supersedes the worksheet says so.** BIDA's `AUG` column in `YTD 2026` holds
  **August's target** — 1,044 for the block, province for province identical to the target column —
  where the archive holds 31, 36, 53… The app therefore prefers its own recorded month over the
  worksheet for any month it holds, the same rule the RAW/MTD merge already follows, and the YTD
  table states which month was substituted
- **A plan with no block is explained, not left blank.** The two tabs cover BIDA and FIBERX only,
  so SME's Year-to-Date section says so instead of rendering an empty table
- Both tabs are read **once for every plan** and cached for **24 hours** — an annual table cannot
  change between two page loads, so the two extra requests are not paid per plan or per visit. The
  Developer console shows that read (source, payload, cache age) beside the per-plan sheet reads
- **The Developer console now says which provinces and months still need `YTD 2026`.** A new
  **Worksheet dependency** panel reports it per plan, with a province × month grid marking each
  elapsed month as the worksheet's, Supabase's, or the live sheet tab's. Nothing on the dashboard
  could show this — an actual reads the same whichever tab it came from — and the countdown is the
  point: each closed month converts to the archive `ARCHIVE_AFTER_DAYS` days later, so the
  worksheet's share shrinks on its own. For BIDA in September 2026 it is **98 of 117
  province-months**. It also states what will *not* move: `JAN–JUL` never converts (they fall before
  the first month the tracker held), Cagayan, Kalinga and Apayao have no record yet, and every
  target cell is the worksheet's permanently, so the target side is reported without a countdown
  rather than with one that can never count down
- **A plan whose archive is not running is called out, not left to hope.** The panel compares the
  closed months that have passed their cutoff against the months Supabase actually holds, and names
  the mismatch — FIBERX and SME have eight due months and none archived, so `ARCHIVE_ENABLED` is off
  in `CONFIG` for them; saying so beats printing a conversion date that will pass in silence

### 🐛 Fixes

- **The import no longer second-guesses which provinces a month has.** The Apps Script held an
  exclusion list (`EXCLUDED_AREAS`, defaulting to `CAGAYAN, APAYAO, KALINGA`) that was applied after
  reading a NEW REPORT block, so `RAW DATA` and `MTD` carried nine provinces while the
  `OVER ALL TOTAL` row — copied from the sheet unchanged, and the row the MTD generator takes its
  `LAST MTD` from — still counted the twelve the block lists. BIDA's August 2026 read **523** for a
  month whose imported rows summed to **370**, which is what the Daily To-Date card and the archive
  were showing. The list is gone, with the reader and the cache behind it: every row a block carries
  is imported, so the sheet is the only area list. Retiring a province now means removing it from
  NEW REPORT, and its numbers leave the total with it because the total is the sheet's own
- **The `CONFIG` tab is kept for the archive settings it actually holds.** `Setup / Edit CONFIG
  Sheet` seeds a missing `ARCHIVE_*` key with the value the archive already falls back to and never
  overwrites an existing one, instead of managing a retired-area key that nothing reads
- **The app refuses to run a build the server has already replaced.** A stale bundle signed
  users out the morning after a release, and a hard refresh was the only cure. The root cause
  was in the service worker: the app's own document was cached stale-while-revalidate, and that
  document is what names the current bundle — so a release reached nobody whose browser had
  opened the app before. The document is now network-first, with the cached copy kept only as
  the offline fallback, and it is loaded *before* the shell-asset branch instead of after it.
  On top of that, every launch now reads `version.json` — written from `package.json` at build
  time, like the manifest — and if the version it holds is not the one on the device the app
  **does not start**: an "Update required" screen replaces the whole app, the login form
  included, and its one button unregisters the service worker, drops every cache and reloads
  onto the new build. A missing or unreachable `version.json` counts as "cannot tell" and never
  blocks, so offline launches and rollouts keep working
- **The dismissible "New version ready" prompt is replaced by that gate.** It arrived after the
  app had already been used, and "Later" was one tap away — the wrong shape for a build that
  can no longer read its own data source
- **The service worker no longer registers on the dev server.** It was caching `/src/*.jsx` and
  Vite's pre-bundled dependencies, so after the dev server re-optimized them a page could load a
  mix of old and new modules — which showed up as `Invalid hook call` / two copies of React behind
  the error boundary, and cleared only when the caches were dropped. Production is unaffected:
  the guard folds to `true` at build time and the bundle is byte-identical

### 📚 Documentation

- `README.md` — the *Releasing* section now names `version.json` and documents the update gate,
  including the one release it cannot cover: the first one, whose users are still on a build
  with no gate to show
- `docs/DATA_PIPELINE.md` — the `CONFIG` tab section is now **The area list**: the scripts hold no
  list, the import filters nothing, the `OVER ALL TOTAL` reconciliation is spelled out, and the
  retired key is documented as retired rather than as a setting
- **`docs/YTD_SCOPING.md`** — what the two tabs contain, what they add over the sheet the app
  already reads (the `MTD` tab's `TARGET` column already equals `TARGET 2026` for the live month,
  so the new value is the rest of the year), the August column that needs correcting, the YTD
  arithmetic, and the open decisions
- `docs/DATASOURCE.md` — the two new tabs, their gids, and the one rule that differs from the rest
  of the app: for these tabs, the app's own recorded month wins. Now also where the worksheet
  dependency is reported, and how the app's mirrored `ARCHIVE_AFTER_DAYS` relates to the Apps Script
  `CONFIG` key

## [1.15.0] — 2026-09-21

### 🐛 Fixes

- **The archive no longer reads the `MTD` sheet.** `collectMtdArchiveRows_` is replaced by
  `deriveMtdArchiveRows_`, which sums the `RAW DATA` rows the run already holds. The old
  reader could see a **blank** `MTD` tab: `generateMTDReport()` cleared it before rewriting
  it, and an installable `onChange` trigger rebuilds it on *every* spreadsheet edit — so
  enabling the archive cleared the very sheet the archive was about to read. A blank read
  then uploaded nothing **successfully** (`POST []` is HTTP 200) and passed the old gate
  because `0 === 0`. Verified against the live sheets for FIBERX, BIDA and SME: 4 month
  sections, 13 fields per row, **0 differences** from what the `MTD` tab held
- **The archive refuses when the month looks incomplete.** The gate now requires MTD rows as
  well as RAW rows, and reports `VERIFICATION FAILED — WALANG BINURA` instead of purging.
  This is what twice stopped a run from deleting August while its MTD figures had never been
  uploaded — the month would have disappeared from the dashboard entirely
- **`generateMTDReport()` writes the report once.** The grid is built in memory and written
  with a single `setValues()`, so the sheet is never blank for more than an instant while it
  rebuilds. The old code wrote row by row: **29 sheet round trips** between `clear()` and the
  last value. Output is unchanged — every value, background, font, number format and merge
  was compared cell-by-cell against the previous implementation and matches. A blank
  `RAW DATA` no longer wipes the previous report either, since the check now runs before any
  clearing
- **A formula-driven sheet is never purged.** `planSheetIsFormulaDriven_` reads column A and
  reports when the sheet is an `IMPORTRANGE` mirror. Deleting a row inside a spilled array
  formula does not remove data — it **destroys the formula**, which is why a purge against
  the BIDA mirror had to be restored by hand. The archive now uploads and leaves the sheet
  alone, and the message points at the source sheet instead
- **`scripts/apps-script/verify-archive.cjs --as-of YYYY-MM-DD`** — moves the sandbox's
  clock so the cut-off table for any future day can be inspected now. The month-by-month
  report reads its rules from the plan script itself (`archiveCutoff_`, `lastDayOfMonth_`,
  `todayMidnight_`) instead of restating them, and renders dates from local components
  rather than `toISOString()` — the script builds `new Date(y, m, d)`, so a UTC render
  showed every date a day early

### ⚙️ Configuration

- **`ARCHIVE_PURGE`** (new `CONFIG` key, absent = `FALSE`) — the archive uploads a closed
  month to Supabase but **leaves the sheet untouched** unless this is `TRUE`. Any failed
  verification, and any formula-driven sheet, refuse regardless

### 📚 Docs

- **`docs/ARCHIVE.md`** — why the MTD figures are computed rather than read off the sheet,
  the incident that proved it, the `ARCHIVE_PURGE` gate and the formula guard
- **`docs/DATA_PIPELINE.md`** and **`docs/DATASOURCE.md`** — `NEW REPORT` is an `IMPORTRANGE`
  mirror, not hand-encoded data, and the pipeline now says which parts come from Supabase

### 🔤 Language

- **Every user-facing string is professional English.** The console, the maintenance screen,
  the sign-in screen and the maintenance banner in the header were written in Taglish —
  "Aktibo ngayon", "Naka-ON ang maintenance mode", "Walang ibang aktibo sa loob ng 2 minuto".
  The wording is now the register a C-suite reader expects from an internal reporting tool.
  Nothing else changed: same layout, same behaviour, same keys in state

### 🔍 Developer console

- **Build status** (new section) — the version from `package.json`, the hashed bundle the
  browser actually loaded, and whether Supabase is configured. The bundle name is the same
  thing DevTools → Network shows, so "is the deploy I just pushed the one running?" is
  answered without opening it. The archived-month list is read with `force`, deliberately
  bypassing the 5-minute index cache, and refreshes that cache for the app as it does so
- **Data source diagnostics** (new section) — per plan, which months came from Supabase and
  which from the Google Sheet, with the payload size and row count on each side, plus the
  split the merge actually produced. `src/utils/dataSourceDiagnostics.js` records every read
  the data path makes (sheet export, archive fetch, per-month cache hit or miss) and the panel
  renders the snapshot. It is pure observation — every entry point returns nothing and is
  called for its side effect only — so a bug in it can make the panel wrong but cannot change
  what the dashboard shows
- **The instrumentation is what makes the archive's central claim checkable.** "The sheet
  payload stays flat as the archive grows" was an assertion in the docs; now the Sheet payload
  line shows the export the app actually downloaded next to the Archive payload it folded in,
  so the two are directly comparable

---

**Version:** package.json bumped 1.14.0 → **1.15.0**. As before, the service worker cache
names, the versioned manifest and the data and archive cache keys all derive from that one
value, so this is the only edit a release needs. Nothing here requires a database change.

A pushed `v*` tag publishes the GitHub release from this section.

---

## [1.14.0] — 2026-09-20

### 🗄️ Cold Archive — closed months move to Supabase

The sheet was going to grow forever: `RAW DATA` and `MTD` are rebuilt from `NEW REPORT` on
every sync, so every day of every month stayed in the spreadsheet. A finished month is now
copied to Supabase and purged from the sheet, and the app reads past months from there.

- **`supabase/schema.sql`** (new) — `sli_raw_daily` + `sli_mtd`, RLS on with no anonymous
  policy, upsert-safe unique keys so a re-run can never duplicate a month
- **Apps Script `archiveClosedMonths()`** — a month is due on day 7 of the following month
  (`ARCHIVE_AFTER_DAYS`, in the `CONFIG` tab) and only once it looks complete. Upload →
  **verify row counts AND a checksum** → purge the month's day blocks from `NEW REPORT` →
  Full Sync. A failed verification deletes nothing
- **`OVER ALL TOTAL` rows are archived verbatim**, flagged `is_overall_total`, never
  recomputed: they are not always the sum of the area rows (BIDA August: total `387`, area
  sum `370`) and they are the number the dashboard showed while the month was live
- **Purging `NEW REPORT` is the point** — `RAW DATA` alone is not enough, because the import
  rebuilds it from `NEW REPORT` every 5 minutes and on every edit, so an old month always
  came back
- **`scripts/apps-script/gs-tail.template.txt` + `sync-gs-tail.cjs`** — the `TRIGGERS & MENU`
  section onwards of the three plan scripts is now generated from one template, so the three
  copies cannot drift
- **`src/utils/archiveFetcher.js`** (new) — renders archived months back into the exact row
  shape the Google Sheet export produces (same column order, same `September 1, 2026` date
  key, same `91.20%` percent text), so `dataProcessor` needed no changes at all. The merge
  happens in `dataFetcher` before parsing, which means every consumer — Executive, Compare,
  prefetch — gets it for free
- **Archive-aware cache:** the month index has a 5-minute TTL, while a month's rows are cached
  **without a TTL** because they never change. The Google Sheet payload therefore stays flat as
  the archive grows, and a past month is fetched once per browser
- **`App.jsx` month → date sync:** selecting a month now moves the date-driven views into it,
  so an archived August shows August's Daily To-Date and Provincial Breakdown instead of the
  live month's. Also fixes the `handleMonthChange` stale closure
- **MoM delta keeps working** for a month the sheet no longer holds, because the archived month
  section is prepended to the sheet's own
- **Supabase being unreachable is not an outage:** the merge is best-effort and the app falls
  back to sheet-only data without throwing
- **`GVSI Auto-DB → Test Supabase Connection`** (new) — says whether the Script Properties
  key can reach and *write* the archive tables, before anything is switched on. It reads the
  key's JWT role, so a pasted `anon` key is named as that instead of surfacing as a mystery
  permission error, and it proves write access with an **empty-row insert**: Postgres checks
  the grant and RLS before constraints, so a permitted key gets a not-null rejection and
  **nothing is stored**, while a key that may not write gets `42501`. Also reachable from the
  shell as `verify-archive.cjs <plan> --connection`, which skips the sheets entirely

### 🔐 Login moves to Supabase, with real sessions

The `Login Credentials` tab was link-shared, so every password hash was downloadable by anyone
with the URL.

- **`sli_users` + `verify_login`** — accounts live in a table with RLS on and no anonymous
  policy; the browser sends the SHA-256 of the password and Postgres compares it. Verified:
  `GET /rest/v1/sli_users` with the public anon key returns `401 permission denied`
- **Session tokens** — a sign-in opens a `sli_sessions` row and returns its token, so sessions
  can finally be revoked. A session stored by an older version is discarded (one re-login)
- **`src/utils/auth.js`** — `fetchCredentials`/`verifyCredentials` are replaced by a single
  `signIn()`; the credentials prefetch on the login screen is gone
- **Offline sign-in still works** through the remembered session; the first sign-in needs the
  network, exactly as before
- The old sheet path is kept behind `SUPABASE_ENABLED` as a kill switch, **not** as a fallback

### 🛠️ Developer Console

`role = Developer` unlocks a console (desktop utility icon + mobile ⋮ menu) that no one else
can see — and, more importantly, cannot use: every action calls an RPC that re-checks the role
against the caller's session token inside Postgres.

- **Active now** — who is signed in, their plan/view, session start, a live-ticking duration
  and a badge count, from a one-minute heartbeat (`presence_ping`), which also reports whether
  the token is still valid so a revoked session signs itself out
- **Maintenance mode** — blocks every non-Developer behind a message screen, shows Developers an
  amber banner instead so they can verify the state they set, and **auto-offs after 2 hours by
  default** (enforced by the app *and* the server, so a forgotten switch cannot lock the team
  out). When Supabase is unreachable it **fails open** and keeps working
- **Recent sessions + Force sign-out all** — the audit trail and the "everyone re-logs in" button
- **Honest scope:** maintenance mode is a coordination tool, not a security control — the check
  runs in the browser and the data still comes from public sheet exports
- **`src/components/MaintenanceScreen.jsx`**, **`src/components/DeveloperPanel.jsx`**,
  **`src/utils/presence.js`**, **`src/hooks/usePresence.js`** (all new)

### ⚙️ Apps Script triggers

- **`setupManagedTriggers()`** reconciles exactly three triggers — `autoSync` every 5 minutes,
  `archiveClosedMonths` daily at 02:00, and `fullSync` on spreadsheet change — and leaves every
  other trigger alone
- **Footgun removed:** the old `setupAutoTrigger()` deleted **every** project trigger before
  installing its timer, which silently removed the hand-made on-change `fullSync` trigger. The
  on-change trigger is now created by code, and the old function names simply delegate
- New menu items: **Setup / Stop Managed Triggers**, **Archive Closed Months to Supabase**,
  **Archive Dry Run**

### 🐛 Fixes

- **`src/App.jsx`** — a month picked in the Executive Overview no longer snaps back to the
  live one. Switching plan fetches in the background, and `applyPlanData` reset
  `selectedMonthYear` to the current month when that result landed seconds later — so
  picking August and then watching the dropdown jump to September was really the fetch
  overwriting the choice. The reset now happens once, eagerly, as the switch starts, and a
  late result is dropped if the month has moved on, which also keeps the hero and the
  tables from being parsed for a different month than the dropdown names
- **`scripts/apps-script/verify-archive.cjs`** (new) — runs a plan's `.gs` verbatim in Node
  against the live sheets and Supabase, so the archive gate can be exercised before the day
  it purges: every `deleteRows` is recorded instead of applied

### 📚 Documentation

- **`docs/ARCHIVE.md`** (new) — the archive runbook: cut-off rule, the verification gate,
  Script Properties, the `CONFIG` keys, first-run dry run, backups and rollback, troubleshooting
- **`docs/DEVELOPER.md`** (new) — accounts, sessions, presence, the console, maintenance mode
  and every RLS boundary
- **`docs/DATASOURCE.md`** — Supabase as a second source, the "current month → sheet / previous
  months → Supabase" rule, the archive cache keys
- **`docs/DATA_PIPELINE.md`** — the archive step, the new `CONFIG` keys and menu, and the
  generated script tail
- **`README.md`** — security posture updated: what changed (hashes no longer downloadable,
  server-side roles, revocable sessions) and what did not (still a browser-side gate)

> **Kailangang i-rotate ang mga password:** ang limang hash na na-migrate mula sa sheet ay
> publikong mababasa dati, at unsalted SHA-256 ang scheme.

---

**Version:** package.json bumped 1.13.0 → **1.14.0** — the only edit a release needs,
because the service worker cache names, the versioned manifest and the archive cache keys
all derive from it. Every other change here is code or documentation; the database side
(`supabase/schema.sql`) is applied separately and is not part of the bundle.

A pushed `v*` tag then publishes the GitHub release from this section.

---

## [1.13.0] — 2026-09-15

### 📈 30-Day Trend Sparkline

The Executive Overview hero card now carries a 30-day rolling sparkline of
daily completions beside the achievement rate, so a month that is technically
"on pace" can still be read as trending up or down.

- **`src/config/plans.js`** — new per-plan `trendUrl` pointing at the plan's own
  tab in the shared **SLI TRACKER Database** (`FIBERX DATA` / `BIDA DATA` /
  `SME DATA`). It uses the `RAW DATA` column layout, so the existing parser
  handles it unchanged
- **`src/utils/dataFetcher.js`** — fetches the trend tab alongside MTD / RAW /
  aging, with its own `trend` cache key (`gvsi_trend_<plan>_v<version>`); the
  key embeds the app version, so this release retires the previous cache set
- **`src/App.jsx`** — new `trend30Day` memo, widening the existing 7-day trend
  builder to 30 days. It anchors on `findLatestDataDate()` rather than the last
  row in the sheet, so a pre-entered trailing day of zeroes cannot flatten the
  series and make a healthy line look like a collapse
- **`src/components/ExecutiveOverview.jsx`** — sparkline plus period delta
  (`+4 (+5%)`); hidden for a past month, matching the projection rule, because
  the tab holds a rolling window and not a per-month one
- **Latent bug fixed:** `plan` was never passed to `ExecutiveOverview`, so every
  plan-accented element inside it silently fell back to teal. It now receives
  `currentPlan`, which also brings the sparkline and Monthly Target into the
  selected plan's colour

---

### 🚀 Velocity Report

Answers the question the run-rate projection only implies: how fast is work
actually closing, and how fast does it need to?

- **`src/components/VelocityReport.jsx`** (new) — month-to-date rate next to the
  required rate, recent 7-day momentum with an accelerating / slowing read,
  drift from an even track (`completed − target × daysElapsed ÷ daysInMonth`),
  the projected finish day, and a per-day bar chart with the required rate drawn
  as a dashed reference line — days that missed it are rose, days that met it
  emerald
- **`src/components/ExecutiveOverview.jsx`** — renders between Month-to-Date and
  Daily To-Date, gated on the projection, so a closed month shows no per-day
  requirement it can no longer act on

---

### 🗂️ Data Sources Consolidated on the Shared Database

- **`src/config/plans.js`** — `AUTH_URL` now reads the shared **Login
  Credentials** tab instead of the FIBERX sheet, and `agingUrl` the shared
  **COMPLETED AGING REPORT** tab, so users can be added, and SLA data kept, in
  one place rather than per plan
- MTD and `RAW DATA` deliberately stay on the per-plan sheets: they are written
  by each plan's Apps Script, and the split keeps a plan's writers out of the
  shared file

---

### 🐛 Fixes

- **`src/App.jsx`** — `handleMonthChange` had an empty dependency array, so it
  kept reading the cache of whichever plan was active on the first render:
  switching to BIDA and then changing the month showed FIBERX numbers. It now
  depends on `activePlan`
- **`src/App.jsx`** — the same stale-closure shape in `loadData`, where
  `activePlan` was missing from the deps. Reachable when both the cache and the
  network fail during a plan switch, after which an auto-refresh would re-fetch
  the previous plan
- **`src/components/ExecutiveOverview.jsx`** — projections are suppressed for a
  month that is already over. It compares month index and year rather than
  sorting the label, which orders "December 2026" before "January 2026"
- **`src/components/DailyTable.jsx`** — table headers reveal the full column
  name and its definition on hover (BF, ABL, COMP RJO, RJO FPMos, CO, PACE, …)
- **`src/components/SLITable.jsx`** — deleted; unreferenced dead code, which also
  dropped ~1.4 KB of CSS left behind by Tailwind's purge

---

### 📚 Documentation

- **`docs/DATASOURCE.md`** (new) — every part of the app mapped to the sheet and
  tab it reads, with the cache keys, the prefetch behaviour and the gotchas
  (including that `NEW REPORT` is an upstream encoding tab the app never reads)
- **`README.md`**, **`docs/DATA_PIPELINE.md`** — corrected the now-stale
  credentials and aging-report locations after the move to the shared database,
  and added the trend tab

---

**Version:** package.json bumped 1.12.0 → **1.13.0**, the only edit a release
needs — the service worker cache names, the versioned manifest and the data
cache keys all derive from it.

---

## [1.12.0] — 2026-09-13

### 🎨 Plan-Coloured Table Chrome

The Provincial Breakdown now reads as the selected plan's screen instead of a
teal-tinted one, and the bottom bar's SLA tab no longer wears SME's colour.

- **`src/config/plans.js`** — new `accentClasses.head` and `accentClasses.total`
  per plan (`bg` / `text` / `border`) for the table header strip and the OVER ALL
  TOTAL row. Both backgrounds are **fully opaque on purpose**: the AREA and
  MTD · TARGET · % cells are pinned, so an alpha tint let the columns scrolling
  underneath show through. The total row deliberately uses one solid colour for
  the whole row, so the pinned cells no longer sit on a darker patch than the
  rest of it
- **`src/components/DailyTable.jsx`** — takes a new `accent` prop
  - the header row and its four sticky cells are tinted in the plan colour, with
    the plan colour on the labels, the sort arrows and the bottom border
  - the **OVER ALL TOTAL** row follows the plan as well — on the desktop table and
    in the mobile card — which removes the last hardcoded teal from the table
  - the 7D TREND sparkline in the total row picks up the plan colour too
  - the active PACE filter chip uses the plan colour instead of hardcoded teal
  - all of it falls back to the previous neutral/teal styling when no plan is in
    context, so the component still works standalone
- **`src/components/AgingReport.jsx`** — the Installation SLA Breakdown is now
  amber-accented so it matches its own bottom-bar tab: the heading badge, the
  sort arrows, the search focus ring and the OVERALL TOTAL row all moved off
  teal. Its total row was an alpha tint as well, and the PROVINCE cell there is
  pinned too, so it gets the same solid treatment via one `TOTAL_ROW_BG` constant
  (the mobile card matches the desktop row). The ≤24h / ≤72h / >72h stat cards
  keep their own semantic green / amber / red
- **`src/App.jsx`** — passes `currentPlan.accentClasses` down to the table
- **`src/App.jsx`** — the mobile bottom bar's **SLA** tab was `teal-500`, which
  was indistinguishable from SME's plan colour two slots away. It now has its own
  `slaAccent` (amber) for the indicator bar, icon and label — a colour that
  collides with no plan accent

**Version:** package.json bumped 1.11.0 → **1.12.0** (the service worker cache
names, manifest icon query and data cache keys all follow it).

---

## [1.11.0] — 2026-09-13

### 🔐 Login Gate

The dashboard now sits behind a username/password screen, backed by a
`Login Credentials` tab so users can be added or removed without a code change.

- **`src/components/LoginScreen.jsx`** (new) — full-screen sign-in: username +
password with a show/hide toggle, "Keep me signed in on this device", inline
error message, autofocus, and Enter-to-submit
- **`src/utils/auth.js`** (new) —
  - `sha256Hex()` hashes the entered password with Web Crypto (needs https or
    localhost)
  - `fetchCredentials()` reads the credentials tab and maps columns **by header
    name** (`Username` / `PasswordHash` / `FullName` / `Role`), so column order
    can change freely
  - `verifyCredentials()` matches the username case-insensitively (unknown user
    and wrong password both return the same generic result)
  - session helpers — 30 days when remembered, 12 hours otherwise; the password
    hash is never written to storage
- **`src/context/AuthContext.jsx`** (new) — `AuthProvider` + `useAuth()`. It
renders `LoginScreen` until a session exists, so the dashboard never mounts and
**never fetches sheet data** before sign-in
- **`src/main.jsx`** — wraps `<App />` in `<AuthProvider />`
- **`src/App.jsx`** — `Sign out` joins the shared header actions, so it appears in
both the desktop utility group and the mobile ⋮ menu; the signed-in user shows as
a chip in the navbar (lg+) and as a name/role header at the top of the mobile menu
- **`src/config/plans.js`** — `AUTH_URL` for the shared `Login Credentials` tab
(gid `895191585`), read from the FIBERX sheet for all plans

**Security note:** this is a **convenience gate, not security.** The credentials
tab is publicly readable through the CSV export, the hashes use no salt or key
stretching, and the check runs in the browser — it can be bypassed and its hashes
brute-forced offline. Documented in the README so the limits are explicit.

### 🎨 Brand Mark

The in-app logo is now the app's canonical icon instead of the placeholder teal
"SLI" tile.

- **`src/components/AppLogo.jsx`** (new) — one shared brand mark used by the
  mobile header, desktop navbar, footer, login screen, install banner and the
  printed executive report. The asset path lives in this one file, so artwork
  can be swapped or renamed in a single place, and `import.meta.env.BASE_URL`
  keeps the `/GVSI-SLI-Tracker/` prefix out of every call site
- **Two variants:** `variant="full"` (the default) is `public/icon-512.png` —
  the app icon with its "SLI TRACKER" wordmark, generated from
  `public/icon-source.svg` and already declared by `manifest.json`, used where
  there is room (login screen, install banner, printed report). `variant="mark"`
  is the new `public/brand-mark.svg`: the same artwork with the wordmark removed
  and heavier strokes, so it still reads at 20–36px (mobile header, desktop
  navbar, footer) instead of smudging
- The mark joins the service worker's shell pre-cache list next to the PWA icons
- Every hard-coded `bg-gradient-to-br from-teal-500 to-teal-700` logo tile is
  gone, and the previously used `public/new/` icon set is no longer referenced

**Version:** package.json bumped 1.10.0 → **1.11.0** (one line — the service
worker cache names, manifest icon query and data cache keys all follow it).

---

## [1.10.0] — 2026-09-13

### 🌐 Spreadsheet-Driven Area Config (Apps Script)

Retired provinces no longer require a code edit — the list of exported areas
is read from a new **`CONFIG`** tab in each plan's spreadsheet.

**Root cause of "removed provinces keep coming back in MTD":** the MTD
report does **not** read the NEW REPORT sheet. It builds its area list from
`RAW DATA`, and `RAW DATA` is only ever rewritten by the *Import* step.
Running only *Generate MTD Report* reproduces whatever was imported last, so
provinces deleted from NEW REPORT (leaving zero rows or `#REF!` formulas)
stayed in both `RAW DATA` and `MTD`.

**`FIBERXSCRIPT.gs` / `BIDASCRIPT.gs` / `SMESCRIPT.gs`** (all three plans):

- New **`CONFIG` tab** — column A holds the `EXCLUDED_AREAS` key, column B
the area names (e.g. `CAGAYAN, APAYAO, KALINGA`). Separators may be commas,
semicolons, slashes or line breaks, and the key may repeat to list one area
per row; `EXCLUDED_AREAS` / `EXCLUDED_AREA` and loose spacing are accepted
- `getExcludedAreas()` / `readExcludedAreasFromConfig()` / `isExcludedArea()`
— matching is case-insensitive (`Cagayan` = `CAGAYAN`) and the tab is read
once per run, so hundreds of row checks cost a single read
- **Blank value = exclude nothing**; **missing tab or key = safe fallback**
to the built-in `DEFAULT_EXCLUDED_AREAS`, so a deleted tab can never
silently blank out the reports
- Filtering applied at **both** stages — the RAW DATA import skips excluded
areas, and `parseRawData()` skips them again, so a stale `RAW DATA` cannot
leak them into MTD; they are also left out of `OVER ALL TOTAL` sums
- New menu item **`Setup / Edit CONFIG Sheet`** — creates the tab with its
header + current list and reports what is configured, without ever
overwriting existing values; script header bumped to v9

### 📚 Data Pipeline Documentation

- **`docs/DATA_PIPELINE.md`** (new) — pipeline diagram, sheet roles, the
Apps Script file per plan, the NEW REPORT → RAW DATA column mapping, how
MTD sections / areas / totals are built, the `CONFIG` tab format and rules,
the **Full Sync requirement** (and why *Generate MTD Report* alone is not
enough), the menu reference, and troubleshooting (`#REF!` / `#DIV/0!`,
stale app data, newly added provinces)
- **`README.md`** — the stale single-sheet **Data Source** section now lists
the three live plan spreadsheets used by `src/config/plans.js`, plus a new
**Documentation** section linking the pipeline doc and this changelog
- **`scripts/SETUP_GUIDE.md`** — marked legacy with a pointer to the new doc
(it documents the retired FIBERX v1 `scripts/MTD.gs` path; its menu labels,
trigger behaviour and MTD columns are out of date)

### 🔖 Version & Cache Refresh — package.json Is Now the Single Source

**`package.json`** — version bumped 1.8.0 → **1.10.0** so the app version catches
up with this changelog (1.9.0 shipped without a package bump). It is now the
**only** file to bump on a release — every version carrier below derives from it:

- **`vite.config.js`** — injects `__APP_VERSION__` and adds a `versionedManifest()`
plugin that fills `{{VERSION}}` in `public/manifest.json` (served substituted in
dev, written substituted into `dist/` on build)
- **`src/utils/version.js`** (new) — exports `APP_VERSION`
- **`src/main.jsx`** — registers the worker as `sw.js?v=<APP_VERSION>`
- **`public/sw.js`** — cache names now come from the worker's own `?v=` query
(`gvsi-sli-v1.10.0` / `gvsi-sli-data-v1.10.0`), so a release never edits this
file; the changing URL also guarantees the browser picks up the new worker
- **`src/utils/dataFetcher.js`** — `CACHE_VERSION` derives from the app version
(`gvsi_mtd_fiberx_v1.10.0`, …), and retired versions are now **swept** instead of
hand-listed: anything matching the data-key prefixes that isn't part of the
current set is removed from localStorage on every load and from IndexedDB once
per version (`gvsi_idb_purged` marker)
- **`src/utils/idbCache.js`** — new `idbKeys()` and `idbRemoveMany(keys)` purge a
whole retired version from IndexedDB in a single transaction
- **`public/manifest.json`** — icon cache-buster is the `{{VERSION}}` placeholder
- Verified that the sweep leaves `gvsi_theme`, `gvsi_active_plan` and the
`gvsi_selected_*` view state untouched
- **`public/manifest.json`** — icon cache-busting query `?v=1.8.0` →
`?v=1.10.0` to match the released version

---

## [1.9.0] — 2026-09-10

### 🖥️ WebView / Desktop C-Suite Navbar Redesign

**`src/App.jsx`** — the single-row toolbar is replaced by a hierarchical,
frosted navbar on `md:` and above (WebView / Desktop / Tablet). Mobile
(`< md`) keeps the brand row + ⋮ menu + bottom tab bar unchanged:

- **Left — Branding & Active Context:** SLI logo + app title + muted
  subtitle `Gallopvision Services, Inc. — Daily Status` (`text-slate-400
  text-xs`)
- **Center — Main View Navigation:** segmented pill tabs
  `[ Executive | Provincial | Compare ]` with smooth active-state
  transitions (`transition-all duration-200`)
- **Right — Plan Switcher & Utilities:** segmented `[ FIBERX | BIDA |
  SME ]` switcher with per-plan accent colors; SLA / Report / Export /
  Copy Link collapsed into **icon-only buttons with tooltips** inside a
  frosted wrapper (`bg-slate-800/40 border border-slate-700/50 rounded-lg
  p-1`); standout **Sync Data** button with a live time badge (e.g.
  `2m ago`)
- Sticky frosted chrome: `sticky top-0 z-40 bg-[#070A0F]/80
  backdrop-blur-md border-b border-slate-800/80`
- Mobile bottom tab bar now covers everything below `md` (`md:hidden`) —
  the cramped `sm`-only single-row toolbar is gone

**`src/components/PlanSelector.jsx`** — new `variant="navbar"` styling
tuned for the dark frosted navbar (inactive pills muted slate, active
pills keep their plan accent); dropped a broken dynamic shadow class.

---

### 📱 Mobile — Latest Available Badge Order + Meatball Cleanup

- **`src/components/DatePicker.jsx`** — new `badgeBefore` prop renders the
  "Latest available" badge **before** the date controls
  (`[Latest available] [◀] [date] [▶]`); default position unchanged for
  Provincial Breakdown
- **`src/components/ExecutiveOverview.jsx`** — Daily To-Date DatePicker
  passes `badgeBefore`, so mobile shows the badge first; Provincial
  Breakdown untouched
- **`src/App.jsx`** — **SLA** removed from the ⋮ meatball menu (already
  available in the bottom tab bar)

---

### ✨ Active Tab Scale-Up Micro-Interaction (Mobile Bottom Nav)

**`src/App.jsx`** + **`src/config/plans.js`** — the active bottom-nav tab
now zooms & elevates its icon + label (`scale-110 -translate-y-0.5` on an
inner wrapper, `transition-all duration-200 ease-out`), with a per-plan
accent glow (`accentClasses.glow` drop-shadow: indigo / red / teal) and
brand-colored text; inactive tabs stay `scale-100` muted. Transforms only
— no layout shifts, overflow, or clipping.

---

### 🎯 Single Active Navigation Fix

- Plan tabs (mobile bottom nav) now deactivate in SLA / Compare views:
  `activePlan === planId && view !== 'aging' && view !== 'compare'`
- Desktop plan switcher receives `activePlan={null}` while SLA / Compare
  is active, so no plan pill highlights alongside the SLA icon
- `handlePlanChange` exits SLA / Compare views (`setView('executive')`)
  when a plan is selected — exactly one navigation element can be
  highlighted at any time; `activePlan` still drives which plan's data
  loads

---

### 🧹 Provincial Breakdown WebView Cleanup

- **`src/App.jsx`** — the `Back to Executive Summary` button is hidden on
  `md+` (`flex md:hidden`; the navbar tabs handle navigation) and the
  control bar right-aligns the DatePicker + last-sync stamp via
  `md:justify-end`; mobile keeps the back button
- The **sync time badge** no longer floats over the Sync Data button
  (`absolute -top-2 -right-1.5` removed) — it now flows inline as a
  frosted pill beside the button (`flex items-center gap-2`) with the
  live freshness dot

---

## [1.8.0] — 2026-09-10

### 📊 Phase 3 — Portfolio Compare Mode (F4)

**New `src/components/CompareView.jsx`** — renders all three service plans
(FIBERX / BIDA / SME) side-by-side:
- One card per plan in its accent color: achievement rate + HIT/MISS/LAG
  badge + pace pill, projected month-end, total completed (of target),
  to go, total incoming, mini progress bar
- **PORTFOLIO TOTALS** card below: achievement %, total completed, target,
  to go, and total incoming summed across all plans
- "Open {plan}" button on each card jumps straight to that plan's executive
  view

**`src/App.jsx`** — new `compare` view:
- Header **Compare toggle** button (active state violet) next to the plan
  selector; toggles Single ↔ Compare
- Compare data loads **cache-first** (instant render from warm caches,
  thanks to Phase 1 prefetch) then background-refreshes each plan
- `?view=compare` persists in the URL / localStorage like the other views;
  month picker re-parses all plans without refetching

**`src/components/DailyTable.jsx`** — Provincial Breakdown toolbar:
- **Area search box** (case-insensitive substring filter, with clear button)
- **Pace filter chips** (All / On pace / Behind / Critical) using the
  existing run-rate pace flags
- "X of Y areas" live counter; OVER ALL TOTAL row always stays visible;
  friendly no-match state

### 🧭 Header Decluttering — 2-Tier App Bar (UI TODO #1)

**`src/App.jsx`** — restructured the sticky header so the mobile "tab" is no
longer a cramped multi-row wrap:
- **Tier 1 (brand row, mobile):** SLI logo + truncated title + compact
  status pill (pulsing dot + time-ago, UI TODO #2) + theme toggle — 4
  elements, clean
- **Tier 2 (action strip, mobile):** horizontally scrollable bar
  (`overflow-x-auto` + new `.no-scrollbar` utility in `index.css`) holding
  the plan tabs (FIBERX/BIDA/SME) + Compare + Report + Export + Sync as
  icon+label buttons
- **Desktop (sm+):** unchanged single row — status pill (countdown + time
  ago) + plan selector + Compare/Report/Export/Sync + theme toggle
- Compare/Report/Export/Sync are now shared action definitions rendered by
  both breakpoints (`headerActions` + `renderHeaderAction`), so the two
  layouts can never drift apart; also fixed a pre-existing stray quote in
  the Sync button className (`shadow-lg'`)

### 📉 Daily To-Date Cards — Sparklines Removed

**`src/components/ExecutiveOverview.jsx`** — removed the small 7-day
sparkline line-charts under each Daily To-Date metric value, keeping only the
compact day-over-day delta (e.g. `-9 (1%)`, `+90 (115%)`). Cleaner numbers-only
look; the 7D TREND column in the Provincial Breakdown table still uses
sparklines. Unused `Sparkline` import dropped from this file.

### 🔗 Copy Snapshot Link (UI TODO #3)

**New `src/utils/copyLink.js`** — `copySnapshotLink()` copies the current
shareable URL (`?plan=&date=&month=&view=`, kept in sync by urlState) to the
clipboard via the async Clipboard API, with a hidden-textarea
`execCommand('copy')` fallback for older browsers / non-secure contexts.

**`src/App.jsx`** — new **Copy Link** action in the shared header buttons
(mobile strip + desktop row): copies the current snapshot link and shows a
"Link copied" toast (auto-dismisses after ~2.2s). Self-updating link — anyone
who opens it gets fresh data for that exact screen state.

### 🎠 Compare Mode Mobile Carousel (UI TODO #4)

**`src/components/CompareView.jsx`** — on phones the three plan cards no
longer stack into a long vertical scroll; they now form a horizontal
**snap-scroll carousel**:
- `flex + overflow-x-auto + snap-x snap-mandatory`, each card `snap-start`
  `w-[85%]` so the next plan peeks at the edge (swipe to compare FIBERX /
  BIDA / SME); hidden scrollbar via the existing `.no-scrollbar` utility
- **Scroll indicator dots** (mobile only): active card is a wider violet
  pill; dots are tappable and smooth-scroll to that plan
- Desktop (sm+) keeps the original 2/3-column grid unchanged

### 📱 Native-Style Mobile Bottom Tab Bar

**`src/App.jsx`** — the mobile header is no longer a compressed action
strip; navigation now lives in a **fixed bottom tab bar** (native app
pattern, `< sm` only):
- Four evenly-spaced tabs: **FIBERX / BIDA / SME / Compare** — each with a
  per-plan glyph icon + label; active tab shows its plan accent color
  (indigo / red / teal) or violet for Compare, plus a slim top indicator
  bar; inactive tabs are muted slate
- Plan tabs route to that plan's executive view (`handleOpenPlan`); the
  Compare tab toggles Compare ↔ Executive
- Safe-area bottom padding (`env(safe-area-inset-bottom)`) + a mobile
  spacer keeps the footer clear of the fixed bar

**Secondary actions** (Sync Data / Report / Export / Copy Link) moved into
a **⋮ overflow menu** on the mobile brand row (reuses the same action
icons; closes on outside tap). Desktop header is unchanged — single row
with the plan selector + all actions.

**`src/components/PWAInstallBanner.jsx`** — banner now floats above the
bottom tab bar on mobile (`pb-[68px] sm:pb-4`) so it never covers the
nav; desktop unchanged.

### 📅 DatePicker Quick Jump (UI TODO #5)

**`src/components/DatePicker.jsx`** — no more clicking through months one
arrow at a time:
- The **month/year label is now a button** (with ▾ chevron) that opens a
  quick month/year selector: a year stepper (◀ year ▶) plus a 12-month
  grid; picking a month jumps the calendar straight there, with the
  current view month highlighted
- New **Today** button in the calendar header — jumps to the current
  month/year and, when today has data, selects it and closes (URL state
  updates immediately); otherwise it just lands the view on the current
  month so nearby dates are one tap away
- Existing `< Month Year >` arrows, day grid, and mobile modal all
  unchanged

### 📊 Table UX Hardening (UI TODO #6)

**`src/components/DailyTable.jsx`** — Provincial Breakdown table now
handles wide data much better:
- **Fixed column widths** — every column has a consistent `width`
  (72–150px), so numbers stay perfectly aligned while sorting
- **Right-sticky MTD · TARGET · % columns** — mirror the AREA sticky
  column: they stay pinned to the right edge while the middle columns
  scroll, with a subtle left shadow-fade signaling more columns exist
  (offsets 180 / 84 / 0px); solid per-row backgrounds keep them opaque
- PACE and 7D TREND moved before the sticky group so they are never
  covered while scrolling
- Same treatment on the OVER ALL TOTAL row (teal sticky cells)

---

### 📱 Installation SLA Breakdown — Mobile Card List

**`src/components/AgingReport.jsx`** — the SLA table now uses the same
two-line card list on mobile (< sm) as the Provincial Breakdown:
- **Left:** province name (bold) + color-coded buckets
  (`≤24h` green / `≤72h` amber / `>72h` red)
- **Right:** TOTAL (bold) with a "Total" subtext
- OVERALL TOTAL pinned as a teal card at the bottom; search applies to
  both layouts
- Desktop (sm+) keeps the full sortable table unchanged
  (`hidden sm:block`)

---

### 📱 Mobile Date Bar & Card Readability Polish

**`src/components/DatePicker.jsx`** — the "Latest available" badge no
longer shifts the date controls on mobile: it now renders **after** the
date picker (`[<] [date] [>] [Latest available]`), keeping the picker
stable; on desktop it stays **first** via `sm:order-first` (badge → prev
→ toggle → next → counter).

**`src/components/DailyTable.jsx`** — mobile card `MTD x · TGT y` subtext
is now larger (`text-xs`) and high-contrast (**bold white** labels +
numbers, `text-slate-100`/`text-slate-700`) for low-vision users.

---

### 📱 Provincial Breakdown — Mobile Card List

**`src/components/DailyTable.jsx`** — the wide scrollable table is replaced
by a **two-line card list on mobile** (< sm), styled like a native billing
list (Lumen Billing reference):
- **Left:** province name (bold) + pace badge (On pace / Behind /
  Critical) + `MTD x · TGT y` subtext
- **Right:** achievement % (color-coded by HIT/LAG/MISS) + `CO n` subtext
- OVER ALL TOTAL stays pinned as a teal card at the bottom; search and
  pace filter chips apply to both layouts
- Desktop (sm+) keeps the full 16-column sortable table unchanged
  (`hidden sm:block`)

---

### ⏱️ New Module — Installation SLA Breakdown (shared across plans)

**`src/components/AgingReport.jsx`** (new) — reads the **COMPLETED AGING
REPORT** tab (`A1:D15`, gid `1502867991`) and presents it as the
**Installation SLA Breakdown**:
- Four summary stat cards: **Total Aging**, **≤24 Hours** (green),
  **≤72 Hours** (amber), **>72 HRS** (red) — each with its share of the
  total
- Sortable + searchable province table with a computed per-province
  TOTAL column and the sheet's **OVERALL TOTAL** row pinned in a teal
  footer row; SLA buckets are color-coded (compliant / mid / breach)

**Plan-agnostic by design:** the module is shared across **FIBERX + BIDA
+ SME** — it always renders the same report regardless of the active
plan, and the data source currently lives in the FIBERX sheet (badge
"All Plans"). Add the tab to the other sheets later and it flows
through the same pipeline.

**`src/config/plans.js`** — each plan now has an `agingUrl` pointing at
its COMPLETED AGING REPORT tab.

**`src/utils/dataFetcher.js`** — `fetchAllData`/`getCachedData` now also
fetch + cache the SLA report (always pulled from the FIBERX sheet,
best-effort so a missing tab never fails the main MTD/RAW load); cache
version bumped to **v7**.

**`src/utils/dataProcessor.js`** — new `parseAgingReport()` maps the
4-column sheet (PROVINCE / ≤24h / ≤72h / >72HRS) into structured rows
plus the overall total.

**`src/App.jsx`** — new `aging` view (`?view=aging`, URL/localStorage
persisted):
- **SLA action button** in the desktop header + mobile ⋮ overflow menu
  (clock icon, toggles Back)
- **SLA tab** added to the mobile bottom tab bar (5 tabs: FIBERX /
  BIDA / SME / **SLA** / Compare), teal when active
- Header subtext shows "Installation SLA Breakdown" in this view

---

## [1.6.1] — 2026-09-09

### 📲 PWA Install Banner Restored on Mobile

**`src/components/PWAInstallBanner.jsx`** — the install prompt relied entirely on the
`beforeinstallprompt` event, which never fires on iOS and is suppressed on Android
Chrome until engagement criteria are met (or after its native mini-infobar is
dismissed). Rebuilt so the install option never silently disappears:
- **iOS Safari fallback:** always shows a 3-step Share → Add to Home Screen guide
  (no `beforeinstallprompt` support on iOS)
- **Android fallback:** if Chrome never fires the prompt within 4s, shows manual
  steps (⋮ menu → Install app / Add to Home screen)
- **Faster re-show:** "Not now" dismiss expiry shortened from 7 days → 3 days
- Desktop behavior unchanged (uses the browser's own install icon)

**`public/manifest.json`** — added `id` and `display_override`
(`["standalone", "minimal-ui", "browser"]`) so Android Chrome recognizes the app
as installable sooner and fires `beforeinstallprompt` more reliably.

**`index.html`** — removed `user-scalable=no` / `maximum-scale=1.0` viewport lock
(no impact on screenshots — web pages cannot block OS screenshots — but restores
pinch-zoom and accessibility gestures); added `apple-mobile-web-app-title`.

**Version bump:** 1.6.0 → 1.6.1; service worker caches refreshed to
`gvsi-sli-v15` / `gvsi-sli-data-v11` so installed clients fetch the new banner,
manifest, and index.html immediately.

### 📱 Mobile Header Overflow Fix

**`src/components/ExecutiveOverview.jsx`** — the DAILY TO-DATE section header
(title + "Latest available" badge + date navigation) previously sat in one row
(and later relied on `flex-wrap`, which still clipped on ~400px phones where it
barely fit). The header now **forces a stacked layout on mobile**
(`flex-col sm:flex-row`): title on line 1, the date controls right-aligned on
line 2 (`self-end`) below `sm`, and side-by-side only on larger screens — so
the texts can never overflow regardless of device width.

**`src/App.jsx`** — Provincial Breakdown control bar: the DatePicker + "Last
sync" text sat in a non-wrapping flex row that overflowed below ~350px
viewports; the container now uses `flex-wrap` + `justify-end` so the sync
stamp wraps onto its own line on narrow phones.

**`src/components/DailyTable.jsx`** — sticky AREA column polish: the pinned
province column (already sticky since v1.6.0) had its own hover color that
mismatched the row hover, leaving a visible seam while scrolling. Rows now
carry `group` and the sticky cell uses `group-hover` so the pinned cell and
the scrolling cells highlight together. Verified: AREA stays pinned at
`left: 0` through the full 924px horizontal scroll.

---

## [1.6.0] — 2026-09-08

### 📈 Run-Rate Projection & Health Alerts (Phase 1 — Tasks 5–7, completed)

**`src/utils/dataProcessor.js`** — new projection math:
- `projectRunRate(totalCompleted, target, refDateStr)` — `projected = totalCompleted / daysElapsed × daysInMonth` plus `daysElapsed`, `daysInMonth`, `remainingDays`, `requiredDaily`, current & projected percentages
- Pace classification: **on-pace** (projected ≥ target) / **behind** (≥ 80% of target) / **critical** (otherwise); days-elapsed derives from the latest **data** date (not calendar today)
- Guards: empty/invalid inputs return `null`; **target ≤ 0 returns `null`** — areas without a set target no longer show a misleading "On pace" badge
- `computeAreaPace(areaEntry, refDateStr)` wrapper + `getPaceBadgeStyle(pace)` badge classes

**`src/components/ExecutiveOverview.jsx`** — projection UI:
- Pace pill beside the achievement badge (On pace / Behind pace / Critical)
- `Projected month-end: 2,657 (152% of target)` line under the hero score
- Total Completed card shows `Projected: 2,657`; To Go card shows `Need 49/day for 23 days`

**`src/components/DailyTable.jsx`** — new **PACE** column in the Provincial Breakdown (per area + OVER ALL TOTAL), driven by a `refDate` prop (selected date)

### 📊 Trend Analytics (Phase 2 — F1, completed)

**`src/utils/dataProcessor.js`** — trend math utilities:
- `buildSeriesFromBlocks` / `summarizeSeries` / `buildDailyTrend` — chronological 7-day windows of any RAW metric, day-over-day + period deltas, NaN-safe
- `computeMoMDelta(mtdData)` — achievement % vs the previous available MTD month; returns `null` until a second month section exists (future-ready)
- `parseMTDData` now also exports `overallByMonth` (every month's OVER ALL TOTAL) to feed MoM deltas

**New file: `src/components/Sparkline.jsx`** — reusable inline SVG sparkline (area fill + line, up/down coloring)

**`src/components/ExecutiveOverview.jsx`** — momentum visible everywhere:
- MoM delta chip beside the achievement rate (`▲ +6.8 pts vs August`) once MTD holds a prior month
- 7-day sparkline + day-over-day delta on every Daily To-Date card (BF, INC, COMP ABL, COMP RJO, RJO, RJO FPMos, TOTAL RJO, Completed, CO) — e.g. `INC +90 (115%)`

**`src/components/DailyTable.jsx`** — new **7D TREND** column (sparkline + delta per area row and OVER ALL TOTAL)

**`src/App.jsx`** — computes `momDelta`, `dailyTrends`, `areaTrends` via `useMemo` and passes them down

### 🖨️ One-Click Executive Report (Phase 2 — F3, completed)

**New file: `src/components/ExecutiveReportModal.jsx`** — print/PDF-ready C-suite one-pager (portaled to `document.body`):
- Brand header (SLI badge, plan name, month/year, data-as-of, generated timestamp)
- MTD KPI grid (Achievement Rate + MoM delta, Total Completed / target, Total Incoming, To Go)
- Daily snapshot grid for the selected date; Provincial standing table (top movers + stragglers w/ pace); GVSI Jeremy footer

**`src/App.jsx`** — new **Report** header button (document icon) next to Export

**`src/index.css`** — `@media print` rules (body gets `report-open` while the modal is up):
- Hides the whole `#root` shell (not just children) so the empty container can't push the report to a second page
- Forces a white page during print (dark-mode grid background can't leak onto paper)
- `break-inside: avoid` on report blocks and table rows
- Pace badges on the sheet use **light-only** colors (`REPORT_PACE_STYLE`) so they stay legible on white paper even when the app is in dark mode

---

## [1.5.0] — 2026-09-08

### 🗺️ Roadmap Document

- Added `ROADMAP.md` — feature/architecture proposal for the next phase: Momentum & Trend Analytics (WoW/MoM/DoD), Run-Rate Projection & Health Alerts, One-Click Executive Report & Shareable Snapshots, Portfolio Compare Mode, and Instant-State Pack.
- Added detailed **Phase 1 scope** (planning only): URL/localStorage state persistence, background prefetch of non-active plans, and run-rate projection — with a task list and file-level plan.

### 🔗 State Persistence (Phase 1 — Tasks 1–2, completed)

**New file: `src/utils/urlState.js`**
- `readUrlState()` / `writeUrlState()` — shareable view state via URL query params (`?plan=&date=&month=&view=`)
- Date/month conversion helpers: `2026-09-06` ↔ `"September 6, 2026"`, `2026-09` ↔ `"September 2026"`
- Uses `history.replaceState` (never `pushState`) so date-stepping doesn't spam browser history
- `STATE_STORAGE_KEYS` — `gvsi_selected_date`, `gvsi_selected_month`, `gvsi_selected_view` (plan reuses `gvsi_active_plan`)

**`src/App.jsx`**
- Initial-state resolver: URL params → localStorage → defaults, resolved in `useState` initializers (no flash of wrong state)
- URL + localStorage sync effect on plan/date/month/view change — shareable deep links now work
- Validation: invalid or no-longer-available restored dates/months fall back to `findLatestDataDate` / current month — never crashes
- Plan persistence centralized in the sync effect (removed duplicate write in `handlePlanChange`)

### ⚡ Instant Plan Switching (Phase 1 — Tasks 3–4, completed)

**`src/utils/dataFetcher.js`**
- New `prefetchAllPlans(activePlanId)` — background-prefetches RAW + MTD for every non-active plan into the plan-scoped cache
- Skips plans whose cache is still fresh (within the 5-min `CACHE_MAX_AGE`) to avoid hammering Google's export endpoints
- Dedupe guard: concurrent calls share one in-flight run (promise resets when it settles); never throws — failures are logged and ignored

**`src/App.jsx`**
- `handlePlanChange` is now **cache-first**: cached data renders instantly (no loading skeleton), then a background refresh swaps in fresh data when it arrives
- New `applyPlanData()` helper — single code path for cache/live/fallback results (MTD, RAW, source, timestamp, latest date)
- Race-condition guard (`planChangeRef`) — rapidly switching plans can no longer let a stale fetch overwrite the latest selection
- Prefetch triggered on initial load and after every plan change, so future switches are near-instant

### ⏳ Phase 1 — Planned (Tasks 5–7, not yet implemented)

- Run-rate projection math (`projectRunRate`, `computeAreaPace`) and per-area pace badges
- Run-rate projection math: `projectRunRate`, `computeAreaPace`, `getPaceBadgeStyle` (`dataProcessor.js`)
- Projection UI: MTD hero pace pill + projected month-end, To-Go required-daily-rate, per-area pace badges (Executive Overview / Provincial Breakdown)

---

## [1.4.0] — 2026-09-07

### 📅 Date Selector & Daily View

- Calendar-grid date picker (popover on desktop, centered modal on mobile) shared by Executive Overview and Provincial Breakdown.
- Reordered date bar: `Latest available` badge → prev day → date toggle → next day → date counter.
- `Latest available` badge now appears **only on the newest date with actual input (INC > 0)**, tolerating delayed Google Sheet entries; app defaults to that date instead of an empty "today" block.
- Excluded future-dated rows from the RAW DATA parser so pre-entered days don't surface as available dates.
- Mobile: responsive trigger (truncating label), full-width modal calendar, readable day grid.
- MM/DD/YY formatting removed in favor of consistent `MMM d, yyyy` labels.

### 🐛 Bug Fixes

- Fixed missing next-month chevron / trapped month navigation in the calendar modal.
- Fixed Next-day arrow state after navigating to earlier dates.
- Fixed date picker crash (`d is not defined`) and stale `currentDateIdx` reference.
- Fixed console `Response body already used` and `chrome-extension` cache errors in the service worker (earlier hotfixes).

---

## [1.3.0] — 2026-09-03

### 🔧 Backend — Apps Script Column Layout Update

**Remove Column J (TOTAL RJO) from NEW REPORT sheets across all 3 plans**

| Plan | Sheet | Change |
|------|-------|--------|
| FIBERX | FIBERX NEW REPORT | Removed Column J (TOTAL RJO) |
| BIDA | BIDA NEW REPORT | Removed Column J (TOTAL RJO) |
| SME | SME NEW REPORT | Removed Column J (TOTAL RJO) |

**New NEW REPORT Layout (13 columns A-M):**
```
A:AREA  B:BF  C:INC  D:TOTAL  E:COMP FROM TOTAL  F:COMP FROM RJO  G:COMP TOTAL
H:RJO FOR THE MOS.  I:RJO FROM PREV MOS.
J:CARRY OVER  K:MTD  L:TARGET  M:%
```

**Apps Script Changes (FIBERXSCRIPT.gs, BIDASCRIPT.gs, SMESCRIPT.gs):**
- `totalRjo` is now **calculated** as `rjoThisMo + rjoRedispatched` (H+I) instead of reading from Column J
- Column indices shifted: `carryOver=row[9]`, `mtd=row[10]`, `target=row[11]`, `pct=row[12]`
- Updated file header comments and column mapping documentation

**RAW DATA Output — Unchanged (15 columns):**
```
Date | AREA | BF | INC | Total Jo | COMPLETED FROM TOTAL | COMPLETED FROM RJO | TOTAL COMPLETED
RJO INCOMING | RJO REDISPATCHED | TOTAL RJO | Carry Over | MTD | TARGET | %
```

---

### 🎨 Frontend — Executive Dashboard Redesign

**Visual Overhaul:**
- Blueprint/tech grid background pattern (light & dark modes)
- Deep dark slate card surfaces (`bg-[#0E1622]`)
- Frosted glass borders and subtle hover micro-interactions
- Full light mode support with proper `dark:` prefix utilities

**Executive Overview — Achievement Rate Hero:**
- 3-column layout: Score + Badge | SVG Gauge Meter | Linear Progress Bar
- Semi-circular gauge with glow filter, scales to 150% max
- Status badges: HIT (≥100% emerald), LAG (80-99.9% amber), MISS (<80% red)

**MTD Section:**
- 4-column grid: Total Incoming | Total Completed | Monthly Target | To Go
- Plan-accented colors (purple/red/teal per plan)
- Month/Year dropdown picker with custom chevron styling

**Daily To-Date Section:**
- 7-card grid: BF | INC | COMP ABL | COMP RJO | RJO | RJO FPMos | TOTAL RJO
- Highlighted Total Completed card with plan accent border
- Carry Over card at bottom

**Navigation & Controls:**
- Merged countdown + freshness into single status pill
- Removed "Online/Offline" badge
- Month/Year dropdown with improved styling
- SVG icons replace all emojis (checkmarks for target achieved)

---

### 📱 Mobile Responsive Fixes

- Header wraps cleanly on mobile (flex-wrap)
- Plan selector tabs compact on small screens (`px-2 py-1 text-[10px]`)
- Sync button icon-only on mobile
- Sticky AREA column in Provincial Breakdown with solid opaque backgrounds
- Proper z-index layering for sticky columns

---

### 🗄️ Data & Caching

**IndexedDB Fallback Cache:**
- New `src/utils/idbCache.js` module
- localStorage tried first (synchronous, fast)
- Falls back to IndexedDB on QuotaExceeded error
- No practical size limit — supports years of data

**CSV Export:**
- New `src/utils/exportCSV.js` module
- Downloads all RAW DATA as CSV with plan-scoped filename
- BOM character for Excel UTF-8 compatibility
- Filename format: `SLI_FIBERX_RAW_DATA_2026-09-03.csv`

**Cache Invalidation:**
- Service worker skips `chrome-extension://` URLs
- Cache keys scoped per plan (`gvsi_mtd_fiberx_v6`, etc.)

---

### 🐛 Bug Fixes

- Fixed sticky AREA column text bleed (solid opaque backgrounds instead of transparent)
- Fixed service worker `Failed to execute 'put' on 'Cache'` for extension URLs
- Fixed `Failed to execute 'clone' on 'Response'` in service worker
- Fixed light mode color contrast (all cards now have proper `dark:` prefixes)
- Fixed Provincial Breakdown button icon blowing up to full viewport
- Fixed `getCachedData()` async/await flow after IndexedDB integration
- Fixed month/year dropdown not updating MTD data on change

---

### 🏗️ Multi-Plan Architecture

**New Files:**
| File | Purpose |
|------|---------|
| `src/config/plans.js` | Plan registry with URLs, names, accent colors |
| `src/components/PlanSelector.jsx` | Tab bar UI with plan-specific accent colors |

**Modified Files:**
| File | Changes |
|------|---------|
| `src/App.jsx` | Plan state, PlanSelector, plan-accent Sync button, plan-scoped export |
| `src/utils/dataFetcher.js` | Plan-aware fetching, plan-scoped cache keys |
| `src/utils/exportCSV.js` | Plan name in filename |

**Plan Accent Colors:**
| Plan | Color | Hex |
|------|-------|-----|
| FIBERX | Indigo (purple) | `#4A1FB8` |
| BIDA | Red | `#D32F2F` |
| SME | Teal | `#00897B` |

---

### ⚡ Performance

- Auto-refresh polling every 5 minutes
- Loading skeleton animations with shimmer effect
- Layout-matching skeleton mirrors exact dashboard structure
- Staggered animation delays for natural cascade

---

### 🔒 PWA & Offline

- Service worker with cache-first strategy for app shell
- Google Sheets CSV cached separately with network-first strategy
- Offline fallback displays last cached data
- PWA install banner for first-time visitors

---

## [1.2.0] — 2026-09-02

### Added
- Executive Overview landing page with KPI cards
- Provincial Breakdown view with sortable table
- Dark/Light theme toggle
- Google Sheets data integration (FIBERX)
- PWA support with service worker
- Deployed to Vercel

---

## [1.1.0] — 2026-09-01

### Added
- Initial project setup with React + Vite + Tailwind CSS
- Basic data fetching from Google Sheets
- Responsive table layout

---

## [1.0.0] — 2026-08-31

### Added
- Project initialization
- Core architecture and design system

---

## Sheet Changes Summary

### FIBERX SLI Tracker DB
| Sheet | Change | Date |
|-------|--------|------|
| FIBERX NEW REPORT | Removed Column J (TOTAL RJO) | 2026-09-03 |
| RAW DATA | No change (15 columns) | — |
| MTD | No change (11 columns) | — |

### BIDA SLI Tracker DB
| Sheet | Change | Date |
|-------|--------|------|
| BIDA NEW REPORT | Removed Column J (TOTAL RJO) | 2026-09-03 |
| RAW DATA | No change (15 columns) | — |
| MTD | No change (11 columns) | — |

### SME SLI Tracker DB
| Sheet | Change | Date |
|-------|--------|------|
| SME NEW REPORT | Removed Column J (TOTAL RJO) | 2026-09-03 |
| RAW DATA | No change (15 columns) | — |
| MTD | No change (11 columns) | — |

---

## Deployment

| Platform | URL | Status |
|----------|-----|--------|
| Vercel | [gvsi-sli-tracker.vercel.app](https://gvsi-sli-tracker.vercel.app) | ✅ Live |

---

## Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18.x | UI Framework |
| Vite | 5.x | Build Tool |
| Tailwind CSS | 3.x | Styling |
| Lucide React | Latest | Icons |
| Google Sheets API | CSV Export | Data Source |
| IndexedDB | Native | Offline Cache |
