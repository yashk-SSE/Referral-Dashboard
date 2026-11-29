# SolarSquare Referral Dashboard — Project Context

> **Read this file in full before touching any code.** It contains business logic that is
> NOT obvious from the codebase and cannot be reverse-engineered from the data alone.
> `README.md` was a stale 1-line stub as of the first session (2026-08-03) and has since
> been rewritten to summarize this project properly. As of 2026-08-03, keeping both this
> file and `README.md` in sync with the actual code is a standing habit (see Section 12)
> — if a future session finds either one stale again, fix it as part of that session's
> work, don't just flag it and move on.

---

## 0. CURRENT STATUS — read this first, before anything else

**This section is a short, living snapshot of what is true right now — keep it
that way.** When you finish a task, update this snapshot, and add a dated entry
at the top of **Section 0a (Status log)** below. Don't let this section turn
back into a log: as of 2026-10-05 it had grown to ~1,200 lines and was carrying
claims that had stopped being true weeks before (see the 2026-10-05 log entry).

### Snapshot, as of 2026-11-29

- **Nothing is pending review or unpushed for the live dashboard** (as of
  2026-11-29). `origin/main` == local `main`; `index.preview.html` does not exist. The only
  work-in-progress file is **`signals.preview.html`** (gitignored by
  `*.preview.html`), which Yash has not reviewed yet.
- **What is live (`index.html`, ~790 KB / ~9,330 lines):**
  - **Referral:** the 17 tabs in `REFERRAL_TABS` (Timeframe mode applies to these)
    **plus 2 MOP-month tabs deliberately outside that list**: `avm` (Actuals vs
    MOP) and `lmp` (Last Month Performance). `aging` (Stage Aging) is still built
    but unreachable (Section 13).
  - **Customer App** (Metabase-sourced, Section 15): `capp` Overview, `capptrend`
    MoM Trend, `cappvel` Login Velocity, `cappdod` Day on Day. All four live.
- **MOP: Nov'26 is loaded and live** (`2730ff4`, 2026-11-17, from
  `MOP_Referral_Nov_26.xlsx`).
  `referral_mop_history.json` holds Jul to Nov '26, so Last Month Performance
  defaults to Oct'26. Next month: put the new workbook in the
  repo root and run `python scripts/build_mop_json.py "<file>.xlsx"`.
- **Cities: 40 across 6 tiers** (Focus 3 · Big 7 · Mid 9 · Small 4 · New 4 ·
  Exp 13). 27 cities + India carry MOP. Guntur and Madurai render all-zero rows
  on purpose (not launched / no volume yet).
- **Pipelines, all running:** Apps Script v5 (BigQuery -> `data/*.json`, one daily
  `runDashboardUpdate` trigger at 9-10 AM IST plus any manual runs, ~3.6 min, now including `scapp_stage`/`scapp_status` dispositions), and
  GitHub Actions `pull_customer_app.yml` (Metabase CSV endpoint, 4x/day, with the
  `check_before_write()` integrity guard). A local clone goes stale within hours:
  **`git pull --rebase origin main` before drawing any conclusion about data.**
- **`data/` is ~57 MB** (referral_leads 29, customer_app 21, referral_effort 6.8
  MB, as of 2026-11-29, after the Digital removal and the leads window) and `init()` still loads it with
  sequential `await`s; the comment there still says "~10 MB". This is why the
  page loads slowly. The fix (parallel + lazy loading) is scoped but not done
  (Section 13).
- **Open, needs Yash:** the Nov'26 workbook's suspect rows (Chennai Sales MS 56 <
  MD 68, Chennai BTL MS 74 < MD 76) and Oct's (Varanasi BTL Order 0 / HOTO 5 still
  scores Oct'26 in LMP) · Signals
  review, and whether New-tier cities belong in its scope · `Inactive`/`Surat`/
  `Ajmer` unmapped values · whether Ahilyanagar needs a hard exclusion · Stage
  Aging nav entry. Full list in Section 13.
- **Apps Script status mail + auto-retry LIVE 2026-11-29.** Yash pasted the code
  and replaced the two old triggers (`runReferralEffort` + `runReferralLeads`)
  with ONE daily trigger on `runDashboardUpdate`, 9-10 AM IST, Head deployment.
  Every run mails yash.k / ashim.g / manas.s @solarsquare.in; a failed step is
  retried once at 11:00 IST (or +2h). See the 0a entry. **Keep the trigger on
  `runDashboardUpdate`** - a trigger on the individual functions bypasses the
  mail and retry. Google's own "Notify me daily" failure alert is also on (Yash
  only), as a backstop for failures before the script can mail. **First live
  run 2026-11-29 14:39 IST (manual, which also granted the new permissions):
  effort 37,684 rows + leads 63,199 rows (28.8 MB) in 3.6 min, "[OK]" mail sent.**
  The retry path has only been exercised against stubs so far - the first real
  "[FAILED]" day is its first live test.
- **Digital channel REMOVED and LIVE 2026-11-25** (Yash: unused). Dashboard is
  Referral + Customer App only; `digital_effort.json`/`digital_leads.json` deleted
  from the repo (~41 MB off every page load). Yash pasted the new `.gs` into the
  live Apps Script. **If the Apps Script logs ever show "runDigitalEffort is not
  defined", a stale trigger was left behind - delete it.**
- **`referral_leads.json` is a rolling ~10-month window (LIVE 2026-11-25)** -
  fixed the GitHub 422 that froze it Nov 22-25. First live run: 62,208 rows,
  28.3 MB, created 2026-02-01 onward. MoM Cohort now starts at Feb'26.
- **BigQuery -> Metabase `samagam_mv` migration: assessed 2026-11-18, NOT ready.**
  See the 0a entry of that date. Two blockers (blank source attribution in the MV,
  missing `Exception` column) and three decisions for Yash before any build.
- **Local runtime:** no `python`/`node` on Claude's shell PATH. Python is at
  `C:\Users\user\AppData\Local\Programs\Python\Python313\python.exe`.
  Verify in the browser via the `referral-local` launch config (port 8744) with a
  `?v=` cache-buster, and check `FELL_BACK` is empty (the trap in Section 12).

---

## 0a. Status log (newest first)

Dated entries, kept for the reasoning and decisions they record. **Older entries
can be stale.** Where a later entry or the snapshot above disagrees, the later
one wins. On 2026-10-05 several entries were corrected in place where they said
something was pending that had since shipped; those corrections are marked
"[Corrected 2026-10-05]".

**2026-11-29 — docs re-checked.** Snapshot date, data sizes (~57 MB), Apps Script
size (~32 KB) and the README's trigger description refreshed. Note: the `.gs`
header comment still says total runtime is ~8-9 min and to run by trigger only;
a full run now takes ~3.6 min (2026-11-29 manual run), so manual runs are fine.
Left in the script because it is a comment only and editing it would make the
repo copy differ from what Yash pasted.

**2026-11-29 — Daily status mail + automatic retry added to the Apps Script**
(Yash: success/fail mail every day to yash.k, ashim.g, manas.s @solarsquare.in;
if the 9 AM run fails, re-run at 11 AM with the same mail).
- `runDashboardUpdate()` now calls `runSteps(['effort','leads'])`, which records
  each step's status / rows / minutes / error, then `sendStatusMail()` (MailApp,
  HTML table, links to the dashboard and the Apps Script executions page).
  Recipients live in `STATUS_RECIPIENTS` at the top of the file.
- On any failure (first run only) `scheduleRetry()` stores the failed step keys in
  Script Property `RETRY_STEPS` and creates a one-off trigger for
  `runDashboardRetry` at **11:00 IST that day, or now + 2h if that is under 15 min
  away**. The retry deletes its own trigger, re-runs **only the failed steps**, and
  mails again ("succeeded on retry" / "failed again"). A retry never schedules
  another retry. Old retry triggers are cleared before a new one is made.
- **Behaviour change:** an empty BigQuery result used to `Logger.log` and return
  silently (looked like success); it now throws, so it is reported as a failure.
  `runEffortData`/`runLeadData` return `{rows}` for the mail.
- **Verified** by syntax-checking the file in the browser and running the new
  functions against stubbed `MailApp`/`ScriptApp`/`PropertiesService`: failure
  mail -> retry trigger for the failed step only -> success-on-retry mail; and a
  failed retry mails "failed again" with no further trigger.
- **Needs Yash:** paste into the live editor, approve the two new permissions
  (send email, manage triggers) on first run, and make sure the daily trigger is
  on `runDashboardUpdate`.

**2026-11-25 — Digital channel removed (Yash: "not being used").** Everything
Digital is gone from the dashboard and the pipeline, done in `index.preview.html`
together with the MoM Cohort fix below:
- **`index.html`:** channel buttons `Digital` / `Ref vs Digital`, the 8 sidebar
  entries, the 6 panels, `bDigitalExec/India/City/Funnel/M0` + `bCompare` (one
  contiguous block), `precomputeDigital()`, the `DED`/`DLD`/`DC` globals, the two
  fetches (loader steps now 1/4..4/4), their entries in `allTabs`, `buildTab`'s map,
  `tabNames` and `setChannel` defaults, the Digital nav CSS, and the "Referral/
  Digital" wording in labels. The page no longer requests either Digital file.
- **Verified in the browser:** only Referral + Customer App in the switcher; all
  19 Referral tabs and all 4 Customer App tabs build non-empty; no console errors;
  the word "Digital" appears nowhere on the page; `FELL_BACK` empty.
- **`Referral Dashboard.gs`:** `runDigitalEffort`/`runDigitalLeads`, their calls in
  `runDashboardUpdate`, and both `else` (Digital) query branches removed (837 ->
  603 lines). One `'%Digital%'` line stays on purpose: it is the Referral query's
  own source classification, which keeps Digital leads OUT of Referral.
- **`cityFix`'s `MERGE_STATS` quirk (2026-09-03 entry) no longer applies** - it
  only ever counted Digital rows on top of Referral ones.

**2026-11-25 — `runReferralLeads` failing: GitHub 422 "input was too large".
Fix: drop leads created before Feb 2026 via a ROLLING window.**
- **Cause:** `referral_leads.json` started at a fixed 2025-04-01 and only grew
  (28.6 MB Jul -> 38.5 MB Oct -> 41.9 MB on Nov 22). `pushToGitHub` sends it as
  one JSON-escaped string, ~47.8 MB per request, and GitHub's blob API started
  refusing it after the 2026-11-22 push. Effort file (6.6 MB) unaffected. Every
  lead-level view (M0 funnels, Velocity, Cohort, Signals worklists) froze at
  Nov 22 until the fix is live.
- **Fix, per Yash ("drop leads from April 2025 to Jan 2026"):** the Referral
  `BQL_BASE` now starts at `DATE_SUB(DATE_TRUNC(CURRENT_DATE(), MONTH), INTERVAL
  9 MONTH)` - current month + the 9 before, = 2026-02-01 today. **Rolling, not a
  fixed date, on purpose:** at ~7k leads/month a fixed Feb'26 cutoff would hit
  the limit again around Mar'27. Upload 47.8 -> 32.4 MB; rows 89,942 -> 60,869.
  The Digital leads query was deliberately left alone.
- **What it costs:** lead-level views lose leads created before the window -
  191 Orders / 164 HOTOs / 482 MDs since Jun'26 belong to older leads, plus 851
  still-open older leads leave the Signals worklists. **The FY27 HOTO tracker and
  every effort-based number are unaffected** (`C.ytdHoto` reads `ED_ALL`).
- **Dashboard fix needed and made (preview only):** MoM Cohort hard-coded its
  first cohort as Jan 2026, so trimmed months would render as zero-volume rows.
  `renderCohort()` now starts at the later of Jan 2026 and the earliest
  `created` month in `LD`. Verified by trimming `LD` in the browser: first row
  moves Jan'26 -> Feb'26; m0funnel/vel/bqlq/citydeep/citymom/dodfunnel/exec all
  build, no console errors. No other lead-level tab looks back more than 6 months.
- **Option 2 if this ever needs more headroom:** columnar JSON (field names once)
  takes the same data from 47.8 to 22.1 MB - needs a loader change in index.html.

**2026-11-18 — Can the Referral dashboard run off Metabase `public.samagam_mv`
instead of BigQuery `leadcsv.Samagam`? Assessed; verdict NOT YET.** Nothing built,
nothing changed in the pipeline. Method: plain Referral extract from the MV
(72,528 rows), the Apps Script's effort and lead logic rebuilt in Python, compared
with the live `referral_effort.json` / `referral_leads.json`.
- **What works:** the whole Referral pipeline reads ONE table, and every column it
  needs exists in the MV except those listed below. Data is fresh (events up to the
  previous night). For leads present in both, **Order, HOTO and MD dates are
  identical lead for lead** (8,608 / 8,608 Jun-Oct'26 orders). BQL reproduces to
  within ~0.1% in most months. `scapp_stage` / `scapp_status` are present.
- **Blocker 1, source attribution:** some leads have blank `source_class`,
  `source_sub_class` and `marketing_channel` in the MV, so they fall to `Others`
  and drop out of Referral. Recent months lose 1-2% of Orders (Oct'26: 17 of
  2,010), with lower-funnel effort 2-5% low and Ops/AMC + Referral_Others hit
  hardest (Oct'26 Order 51->45, 30->24). **History is far worse: Order leads not
  tagged Referral in the MV were 809/1,088 in Dec'25, 988/1,174 in Jan'26,
  425/1,167 in Feb'26** - those months would be largely wrong in every trend tab.
- **Blocker 2, `Exception` column missing** from all three MVs. It is half of both
  BQL definitions. Impact looks small (BQL within 0.1% most months, but Aug'26
  +2.0%, Nov'26 -1.3%), so it may be pre-filtered in the MV - needs confirming.
- **Not blockers, but must be handled in any rebuild:**
  - `created_on` is stored in **UTC**; BigQuery's is IST. Add +5:30 before taking
    the date (Jun/Jul BQL then match exactly). Every other date column is already
    IST - shifting them is wrong (Nov HOTO goes +12%).
  - Dates are text (`YYYY-MM-DD HH:MM:SS.mmm`); blanks are both `''` and NULL.
  - `LRM_Email_Id` / `SC_Email_Id` don't exist; MV has `first_`/`last_lrm_email(_id)`
    and `first_`/`last_sc_email`. Which one matches BigQuery is unconfirmed.
  - DEV/design date columns the BigQuery query references are mostly absent, but
    they only gate row inclusion, never a count.
  - Phone numbers are **plaintext** in the MV (unlike the masked Customer App
    tables). Hash in-query if extracting.
- **Operational findings (Metabase API):** the database is a **read replica** -
  heavier queries were cancelled with "conflict with recovery", so any pipeline
  needs retries. **Cloudflare in front of Metabase blocked several analytical SQL
  queries** (HTTP 403 page) while simple ones passed; Claude did not probe the
  firewall rules. A plain column `SELECT` with aggregation done in Python worked
  fine - that is the shape a migrated pipeline should take (same as
  `pull_customer_app.py`), and the Apps Script would be replaced by a GitHub
  Actions job.
- **Three views exist:** `samagam_mv`, `samagam_mv_v2` (same columns, +112 rows),
  `samagam_mv_v3` (same columns, a day older). Which is canonical is for Yash.
- **Not checked:** Digital channel (slated for removal anyway). Customer App is
  already on Metabase.

**2026-11-17 — docs re-checked against the repo.** No code or pipeline change
since the 2026-10-05 audit beyond the two MOP loads. All three pipelines confirmed
committing fresh data today (Referral/Digital effort and leads, Customer App).
Refreshed data sizes and the Customer App row count (now ~71,400 projects, up from
~60,000 in October); no other claim had gone stale.

**2026-11-17 — NOVEMBER MOP LOADED from `MOP_Referral_Nov_26.xlsx`, pushed as
`2730ff4` on Yash's go** (copied into the repo root from Downloads; gitignored
like every workbook). Built with the
normal command, no code change, layout assertions passed. Same 28 rows (India +
27 cities), all 5 variants, BTL still 16 cities. Jul to Oct history verified
byte-identical.
- India combined Nov vs Oct: **BQL 9,242 (6,819) · MS 4,840 (4,054) · MD 4,072
  (3,532) · Order 2,105 (1,906) · HOTO 1,918 (1,738)**. BTL BQL nearly doubles
  (1,090 → 2,040); Sales Order slightly down (1,284 → 1,260). Biggest city Order
  rises: Nagpur +79, Pune +67; biggest cut Lucknow −21.
- **First workbook where `Total (Sales+Non-Sales)` = `Sales + Non Sales` in every
  cell.** India − sum of cities: BQL +2, MS −3, MD −5, Order −1, HOTO +3
  (preserved verbatim, as usual).
- Oct's Bhopal and Varanasi errors are gone. **New suspect rows, flagged, not
  altered:** Chennai Sales `MS=56, MD=68` and Chennai BTL `MS=74, MD=76` (pulls
  Chennai combined to MS 173 < MD 178); Non-Sales HOTO exceeds Order by 1 in
  Nashik, Jaipur and Bangalore (rounding-sized).
- **The dashboard compared Nov 1–16 actuals against Oct's plan**, because the
  workbook arrived on the 17th and the MOP tabs always read whatever
  `referral_mop.json` holds. Any MOP figure screenshotted in that window used
  October's targets.
- Browser check (8744, `FELL_BACK` empty, no console errors, data through Nov 16):
  India row matches the workbook for all 5 variants; rows 28 / BTL 17; LMP
  defaults to Oct'26.

**2026-10-05 — documentation audit.** CLAUDE.md and README.md checked against the
code and repo. Section 0 split into the snapshot above plus this log. Corrected:
Customer App HOTO/Order Booked `lead`-table sourcing (said unpushed; live as
`1038eff`); the Day on Day tab and the `Customer_App` sub-channel removal (said
sitting in `index.preview.html`; live as `c52ed6b`); the Apps Script
`Customer_App` change (said awaiting redeploy; `referral_effort.json` now carries
zero `Customer_App` rows, so it is deployed); the Customer App workflow (said not
verified end-to-end; it has been running for weeks); Section 1's city count and
file table; Section 9's sub-channel count; Section 10's tab list; Section 13's
superseded items; and Section 15's "not yet merged" phase notes.

**As of 2026-10-05 — OCTOBER MOP LOADED from `Referrals MOP - Oct'26.xlsx`.
Written locally to `data/referral_mop.json` + `data/referral_mop_history.json`
(`2026-10` added; Jul/Aug/Sep verified byte-identical), browser-verified,
committed and PUSHED as `b93e911` on Yash's go.**

- Built with the normal command, no code change, layout assertions passed:
  `python scripts/build_mop_json.py "Referrals MOP - Oct'26.xlsx"`. Same 28 rows
  (India + 27 cities) as Sep; all 5 variants present.
- India combined Oct vs revised Sep: **BQL 6,819 (4,083) · MS 4,054 (2,837) ·
  MD 3,532 (2,637) · Order 1,906 (1,523) · HOTO 1,738 (1,358)**. Non-Sales BQL is
  3.6x Sep (652 → 2,320). BTL now covers 16 cities (Jaipur added).
- Workbook drift as usual, preserved verbatim: Total≠Sales+NonSales in 32 cells
  (±1); India − sum of cities = BQL −5, MS +1, MD −2, Order −2, HOTO −1.
- **⚠️ Flagged to Yash, not altered:** Varanasi BTL `ORDER=0, HOTO=5` again (same
  error as Sep; makes Oct's LMP bridge carry an "Unattributed" remainder for
  Varanasi); **Bhopal Sales `MS=98` but `MD=125`** (looks like a typo, pulls
  Bhopal combined to MS 219 < MD 221); Solapur Sales MS 8 < MD 9.
- Browser check (8744, `FELL_BACK` empty, no console errors): MOP vs MTD India row
  matches the workbook for all 5 variants; rows 28 / BTL 17; LMP now offers
  Sep'26 as the last closed month.

**As of 2026-09-22 — CITY TIER REORGANISATION is LIVE in `index.html`/`origin/main`
(reviewed by Yash, merged and PUSHED). `index.preview.html` deleted; nothing pending
on this.** The matching `TIERS` update in `signals.preview.html` stays local — that
file is gitignored (`*.preview.html`) and Signals is still unreviewed, so it ships
with Signals, not with this.

- **Yash's instruction, implemented verbatim.** `TIERS` goes from 5 tiers / 37
  cities to **6 tiers / 40 cities**:
  - **New tier created** (`'New'`), holding the 4 cities moved out of Expansion:
    **Agra, Coimbatore, Jalgaon, Solapur**.
  - **Expansion is now 13:** Meerut, Bareilly, Vijayawada, Kota, Raipur, Jodhpur,
    Salem, Visakhapatnam, Erode + the newly added **Trichy, Madurai, Prayagraj**
    and **Guntur** (see the Guntur flag below).
  - **`Ahilyanagar` removed entirely** from both `TIERS` and `CITIES`.
  - Verified in the browser that the rendered Exp and New sets match Yash's two
    lists **element for element**.
- **RESOLVED 2026-09-22 — GUNTUR IS NOT LAUNCHED YET. Keep it.** Yash's explicit
  call. It was in his "Current Expansion Cities" list but has **zero rows** in
  `referral_effort.json`, `referral_leads.json` AND `digital_effort.json` (checked
  all three, plus near-variant spellings). It is carried as an Expansion city ahead
  of launch and **renders an all-zero row until data starts flowing — that empty
  row is correct, not a pipeline bug.** Don't "fix" it, and don't remove it for
  having no volume. Madurai is in the same position today (0 BQL, 1 row); Trichy
  (2 BQL) and Prayagraj (25 BQL, 1 order) already carry real volume.
- **⚠️ Removing Ahilyanagar re-creates the invisible-remainder pattern, at
  negligible scale.** Its rows still reach India totals (`precompute()` builds
  India from all rows but city rows only from `CITIES`) while having no city row —
  the exact issue that was treated as a bug on 2026-09-02 and fixed by *adding*
  cities. The scale here is trivial: **15 BQL lifetime, 2 in FY27, 0 orders, 0
  HOTO**. Left as a display-level removal rather than a hard `ED_ALL` filter,
  because a hard filter would change India totals and was not asked for. **Say so
  if Yash wants the harder exclusion** (the `Customer_App` precedent in Section 4
  is how that would be done).
- **Where "New" sorts: between Small and Expansion** (`Focus → Big → Mid → Small →
  New → Exp`). Not stated by Yash; chosen because all 4 New cities carry MOP
  targets and real volume (Agra 459 FY27 BQL) while Expansion mostly does not.
  Trivial to flip if he wants it elsewhere.
- **The tier-order map is duplicated 13× in `index.html`** — all were updated to
  `{Focus:0,Big:1,Mid:2,Small:3,New:4,Exp:5}`, and every unknown-tier fallback
  moved `5 → 6` so it still sorts *below* Expansion rather than colliding with it.
- **⚠️ Two pre-existing sort bugs fixed in passing, because the new tier made them
  live.** Two sites used `||` instead of `??` for the fallback: City Summary's
  `(tierOrd[a.tier]||5)` and Digital City's `(tierOrd[TIERS[a]]||9)`. Since
  `Focus` is `0` and `0` is falsy, **every Focus city was sorting as if it were
  unknown-tier** — i.e. last — on those two tables. With `Exp` now `5` the first
  one would also have collided with its own fallback. Both are now `??`.
- **Action Recommended tab gained a "New Cities" section**, between Mid and
  Expansion, with its own cards + `<60%` HOTO-achievement rule and a `showNew`
  filter flag. Without it the 4 moved cities would have silently vanished from
  that tab (it renders per-tier sections and has no Small section at all).
- **⚠️ Real behaviour change on the Signals page, flagged deliberately.** Its
  scope gate is `hasMopV(city) AND tier !== 'Exp'`, so moving 4 MOP-carrying
  cities out of `Exp` **puts them in scope**: scopes go **24 → 28**, and Explore
  mode now builds **69 signals of which 4 are New-tier** (Jalgaon, Agra). This
  follows from the tier move rather than being chosen — **confirm it is wanted**,
  since the spec's stated intent was "significant cities = Focus+Big+Mid+Small".
- **Verified in the browser before merging** (local server 8744, `?v=` cache-buster;
  the merged `index.html` is byte-identical to the preview that was verified):
  `FELL_BACK` empty on **both** pages, so this read local `data/` and not the live
  site (the Section 12 trap); **all 19 reachable Referral tabs build, plus all
  Digital / Ref-vs-Digital / Customer App tabs — zero console errors on either
  page**; City Summary renders the tier run `Focus > Big > Mid > Small > New >
  Exp`; tier filter set to New returns exactly the 4 cities; `CITIES` and `TIERS`
  are fully in sync both ways. MOP gating behaves exactly as the 2026-09-03
  precedent predicts: **MOP vs MTD and Actuals vs MOP both still show 28 rows**
  with the 4 New cities present and the 4 new Expansion cities absent from the
  rows (they appear only as city-filter *options*, which is correct).
- **Nothing else needed changing:** `Referral Dashboard.gs` and every script in
  `scripts/` carry no city or tier list (checked). `pull_customer_app.py`'s
  `CITY_MERGE_MAP` is a separate list by design (Section 0, 2026-09-03) and was
  deliberately not touched.

**As of 2026-09-21 — September's MOP was REVISED and the dashboard has been
rebuilt against it. Written locally to `data/referral_mop.json` +
`data/referral_mop_history.json`, browser-verified, NOT committed and NOT
pushed — so the live GitHub Pages site is still serving the original Sep plan
until Yash gives the go.**

- **Source: `MOP Referral Sep'26-Final.xlsx`** (new file, 2026-09-21), which
  supersedes `MOP Sep Referral.xlsx` (the 2026-09-02 original). Both are in the
  repo root and gitignored. Rebuilt with the normal command — no code change was
  needed, the workbook layout assertions all passed:
  `python scripts/build_mop_json.py "MOP Referral Sep'26-Final.xlsx"`
- **⚠️ This is a large downward revision, not a tweak — 479 of 700 target cells
  (68%) changed.** India combined: **BQL 5,244 → 4,083 (−22.1%) · MS 3,716 →
  2,837 · MD 3,343 → 2,637 · Order 1,929 → 1,523 (−21.0%) · HOTO 1,721 → 1,358
  (−21.1%)**. Anything quoting a Sep MOP figure from before 2026-09-21 — a
  screenshot, an export, a shared read — is now against a stale plan.
- **The cut is almost entirely Non-Sales, and BTL was left alone.** India Order
  by block: Sales 1,238 → 1,074 (−13%), **Non-Sales 432 → 191 (−56%)**, BTL
  258 → 258 (**unchanged**; only its MS moved, 602 → 597). At city level Pune
  (−151 orders) and Nagpur (−70) carry most of it; 4 cities are untouched
  (Agra, Ghaziabad, Jalgaon, Solapur) and 3 rose by exactly 1 (Coimbatore,
  Jabalpur, Noida).
- **The revised workbook is internally consistent, which the first one was
  not.** `Total (Sales+Non-Sales)` now equals `Sales + Non Sales` in **all 140
  cells** — the original Sep file disagreed in 27. The India-row-vs-sum-of-cities
  drift remains (BQL +3, Order +1, HOTO −1) and is still preserved verbatim per
  Yash's 2026-09-02 call; `SUM_TOTALS=False` was not touched.
- **One behaviour change worth knowing, not a bug: the Non-Sales variant now
  lists 27 cities, not 28.** Coimbatore's Non-Sales block went all-zero (it was
  a lone `BQL=1`), so `hasMopV` drops it from that variant — exactly how
  `applyMopBlock()` is meant to handle an empty block. No city has an all-zero
  *combined* block, so nothing disappears from the dashboard entirely.
- **Verified in the browser** (local server on 8744, `index.html` unmodified):
  all 5 MOP variant tables load the revised figures; the rendered India row
  matches the workbook exactly for **all five** variants; row counts are
  Sales 28 / Non-Sales 27 / BTL 16 / Sales+Non-Sales 28 / All 28;
  `FELL_BACK` is empty (so it read local `data/`, not the live site — the trap
  from Section 12); no console errors. MOP vs MTD reads India full-month
  4,083 / 2,837 / 2,637 / 1,523 / 1,358 against a Day 20/30 prorated
  2,722 / 1,891 / 1,758 / 1,015 / 905.
- **`referral_mop_history.json`'s `2026-09` entry was replaced in step, and
  Jul'26 + Aug'26 were verified byte-identical to before** — so the Last Month
  Performance tab's closed months are unaffected. Sep still carries all 5
  variants. **⚠️ Note the consequence for that tab: when Sep'26 becomes
  selectable in October it will be scored against these revised targets, not
  the ones that were live for most of the month.**

**As of 2026-09-08 — a new "Signals" product is SCOPED, SPECCED AND CALIBRATED.
Step 0 (the engine, no UI) is DONE and validated.** [Corrected 2026-10-05: this
header predates the rest of the entry. Steps 1-4 were since built in
`signals.preview.html`, and the `LD_ALL` change is live on `origin/main` (see
below).]

- **What Signals is:** a 2–3x/week read on what is moving against the current
  month's MOP, ranked by **orders at risk**, routed to exactly one owner, and
  worded for sharing. Not another visibility tab — the deliberate design target
  is that every signal ends in *work* (a clearable list), never a percentage.
  **Full spec, with every decision and its reason:**
  `https://claude.ai/code/artifact/24a21154-a1c9-473b-8de8-019a9b313c36`
  ("Referral Signals"). Read the spec before building any of it.
- **Yash's locked decisions (do NOT re-litigate):** Orders is the operational
  currency, HOTO is scoreboard + handover backlog · **linear proration for V1**
  (pace curve deferred) · reference test is behind-MOP **AND** behind-LMTD, with
  a MOP-only override past a large gap · national floor >15 orders, city floor
  >10% deviation AND ≥`max(3, 5% of city monthly order target)` · Act mode capped
  at 15, Explore mode uncapped · BTL handled by an include/exclude **toggle**
  (not reserved slots) · dispositions are **Phase 2** · Non-Sales MOP stays
  **blended** (no per-sub-channel split) · owner routing is by **sub-channel and
  stage**, not LRM/SC generally (volume → that sub-channel's team; Online volume →
  Branding; BTL volume → BTL; BQL→MS and MS→MD → LRM; MD→Order → Sales).
- **⚠️ It ships as a SEPARATE PAGE (`signals.html`), not a tab.** Decided on
  measurement: **`data/` is now 91.1 MB** and `init()` (~index.html:1737) fetches
  all seven files with **sequential `await`s**, not `Promise.all` — the comment
  above that block still says "total ~10 MB", so the payload has grown **9x**
  unnoticed. That is the 40–50s load, in full; it is NOT the tab count or the
  code size. Signals needs only `referral_effort.json` (5.5 MB) + the MOP files
  (0.05 MB) = **6% of the payload**. A 5th channel-switcher entry would inherit
  all 91 MB, so it is the tab option with extra steps.
  - **Separate, independent, worth doing regardless:** `Promise.all`, plus
    lazy-loading `digital_leads` (31.3 MB) and `customer_app` (16.5 MB) by
    channel and `referral_leads` (30.7 MB) by tab — that is 48 MB / 53% off the
    initial load before touching anything else.
- **Scope gate needs NO new city list.** Yash's "significant cities" map exactly
  onto Focus+Big+Mid+Small in the existing `TIERS`, and cities outside MOP are
  excluded outright. So the gate is two things that already exist:
  **`hasMopV(city)` AND `tier !== 'Exp'`.** `referral_mop.json` has 28 rows —
  India, all 23 non-Exp cities, and only 4 Exp ones (**Jalgaon, Solapur, Agra,
  Coimbatore**), so the MOP gate alone drops 10 of 14 Exp cities.
  `hasMopV` not `hasMop`, because it tracks BTL's narrower 15-city coverage.
  **Accepted consequence: Raipur is invisible** (no MOP, Exp tier) at ~210
  BQL/month and ramping — carried as a footnote, not a signal.
- **Step 0 results (2026-09-08, `scratchpad/step0_calibrate.py`, Python, reads
  only the 5.5 MB effort file + MOP history):**
  - **Validation PASSED exactly.** Reproduced the LMP tab's Aug'26 India 2-stage
    Order bridge: target 2,193 → actual 1,578, effects **−337.2 / −349.9 / +72.1**,
    tying to the gap at 1e-6. Sub-channel layer reproduced too: **Online −292
    (worst), Sales +88 (best)**, and the four effects sum to −260.7 = noBtl actual
    1,334 − expected 1,594.7.
  - **⚠️ The sub-channel metric is NOT the BQL→MD effect** — that gives −228/−16
    and does not reconcile. It is **`actualOrders − (ownBQL × planR1 × planR2)`**,
    i.e. "how well did this sub-channel convert the volume it actually had",
    holding its own BQL constant. Volume is deliberately excluded because volume
    and conversion have *different owners*. This is what yields −292/+88.
  - **⚠️ The 3-stage split materially changes the story, and this is the main
    analytical finding.** Aug'26 India's old "BQL→MD −350" splits into
    **BQL→MS −454 and MS→MD +104** — meeting *scheduling* is the whole problem and
    meeting *completion* beat plan. Jul'26 is the same shape (BQL→MS −532 of a
    −731 gap). Across both closed months the Referral order gap was overwhelmingly
    **top-of-funnel (volume + scheduling), not closing** — MD→Order was the top
    driver in only 2 of 30 signals. The 2-stage `avmCalc` basis hides this.
  - **⚠️ Found and fixed a real gap in the spec: variant de-duplication.** MOP
    variants overlap by construction (`all` ⊃ `noBtl` ⊃ `sales`), so evaluating
    every variant reported the same city 2–3x and made the signal count depend on
    how many target blocks the workbook happened to carry that month — **Jul (1
    block) fired 18, Aug (3 blocks) fired 42** for a comparable gap. Fix: one
    **primary** variant carries the read (the BTL toggle's own choice), and a
    component variant earns its own signal only when it explains ≥40% of that
    city's primary gap — the same `PARENT_EXPLAIN` rule as the grain axis. After
    the fix: **Jul 18, Aug 19**, both landing naturally near the cap of 15.
  - The power floor earns its place: Nagpur BTL (−67 gap on **23 BQL**) and
    Varanasi Jul (−22 on **28 BQL**) clear the order floors with no denominator,
    and correctly render "n too small to call" instead of a claim.
  - Sep'26 in the backtest is meaningless (109 → 47 signals at −97%) **because
    section 4 does not prorate** — a backtest limitation, not a product finding.
- **DONE, committed as `4150f6e` (NOT pushed) — `LD_ALL` now carries `leadId`,
  `lrmEmail`, `scEmail`** (~index.html:1856). `data/referral_leads.json` had
  `lead_id`, `lrm_email_id` and `sc_email_id` all along; the mapping never
  forwarded them. This is what turns an aged-lead *count* into a named,
  downloadable worklist. Field is `scEmail`, **not `sc`** — `sc` is already the
  sub-channel on that row. **CORRECTED 2026-09-22: this is LIVE on `origin/main`,
  not pending.** This file previously said `4150f6e` and `c86fbb1` were 2 unpushed
  commits waiting on Yash. Both hashes still exist locally but are absent from
  `origin/main`'s history — they were rebased to new hashes during the reflog
  recovery noted at the end of this block. Their *content* is in `origin/main`'s
  `index.html` (verified: `scEmail` appears 3x there). Nothing was waiting. **Check
  `git log origin/main..HEAD` before believing a stale "unpushed" note in this
  file** — a rebase makes the recorded hash useless.
- **DONE in the tracked `.gs`, NOT YET LIVE — dispositions now selected.**
  Yash confirmed the column names 2026-09-08: **`SCApp_Stage` and
  `SCApp_Status`** in `leadcsv.Samagam`. Three additions in `runLeadData`'s
  Referral branch, because its `MASTER_DATA` CTE uses an **explicit column list,
  not `B.*`**: (1) `B.SCApp_Stage, B.SCApp_Status` in the CTE, (2) the two
  columns **appended LAST** in the final `SELECT`, (3) `scapp_stage: row[19]`,
  `scapp_status: row[20]` in the `jsonData` map. Appended last on purpose — that
  map reads by **position**, so row[0]..row[18] stay untouched. Carried through
  raw and unbucketed; the dashboard decides what counts as stuck vs lost.
  **⚠️ Yash must paste this into the live Apps Script editor and redeploy** —
  editing the tracked copy does nothing on its own. Still needed from him: the
  distinct `SCApp_Stage` × `SCApp_Status` values with counts, so the stuck/lost
  buckets come from the real vocabulary rather than a guess.
- **Step 1 (Act mode, thin) is BUILT and browser-verified, in
  `signals.preview.html` — gitignored by `*.preview.html`, NOT reviewed by Yash
  yet.** Single file, no libraries, house style (grey/black, green/red only).
  Loads only `referral_effort.json` + the two MOP files via a local-first
  `fetchJSON` with cache-busting and a visible fallback banner (that trap has
  cost three review cycles). All of `CFG` sits in one object at the top.
  - Anchors on the **latest date present in the data**, not `today` — a local
    clone goes stale in hours, so this avoids inventing empty days. Verified
    against a stale clone: renders Sep 2, day 2/30, and the maturity banner fires.
  - **Verified in the browser:** no console errors; bridge ties exactly in both
    BTL modes (`129 −31 −38 −4 +2 = 58` and `111 −22 −34 −3 −5 = 47`); BTL toggle
    re-points the target block *and* the actuals; direction toggle works and the
    empty state is handled ("Working well" is correctly 0 on day 2).
  - **⚠️ Two real bugs found by that verification, both fixed:** (1) the
    "MOP-only override" chip showed whenever the 25% threshold happened to be
    crossed, which **mislabelled every signal** early in the month — it now shows
    only when LMTD did *not* agree, i.e. when the override actually did the work;
    (2) under-powered scopes were being *flagged* but still ranked, so a day-2
    read was topped by cities holding 1–17 BQL. Per the spec, a floor decides
    what may make a **claim** — they are now held back from Act mode entirely
    (counted openly as "N held back as too small to call", never silently
    dropped) and belong to Explore in Step 3. That single fix took the day-2 read
    from 8 noisy signals to 2 real ones (denominators 264 and 108).
  - **Serving it locally:** `.claude/launch.json` (gitignored) defines a
    `referral-local` static server on **port 8744** using Python's full path.
    `preview-local.bat` calls a bare `python`, which is not on Claude's shell
    PATH — and it opens `index.preview.html`, so for this page navigate to
    `/signals.preview.html` explicitly.
- **Step 2 (credibility layer) is BUILT and browser-verified**, same file. Two
  new analytics plus two artefact guards:
  - **Mix-shift decomposition (`mixDecompose`)** — symmetric/Shapley shift-share,
    `within = SUM (r1-r0)*(w0+w1)/2`, `mix = SUM (w1-w0)*(r0+r1)/2`, which sum to
    `R1-R0` **exactly with no residual term**. Verified live: India BQL→MS moved
    −16.0pp vs LMTD = execution −16.4pp + mix +0.4pp, and the per-sub-channel
    columns each sum to their total. **Measured against LMTD, not plan, on
    purpose** — below the Sales/Non-Sales/BTL group level the MOP carries no
    sub-channel mix at all, so "what changed since last month" is the only
    decomposition available honestly at this grain.
    - When mix dominates (`MIX_DOMINANT` 0.60) **and points the wrong way**, the
      verdict flips to "composition, not execution" and **`ownerOf()` re-routes
      to the volume owner of the sub-channel that shifted** — not the LRM team.
      Mix that is *helping* while execution hurts stays an execution story.
  - **Normalcy baseline (`normalcy`)** — recomputes the same day-of-month gap
    against each prior month's *own* plan, plus where that month finished.
    **This immediately paid for itself:** India's day-2 gap of −54.9% looks
    catastrophic alone, but the line reads *"Jul'26 −75.2%, finished −30.8% ·
    Aug'26 −44.9%, finished −28.0% · now −54.9%"* → verdict **"typical for this
    point"**. Both prior months recovered to about −29% from far worse day-2
    positions. Without this the read cries wolf every month-start.
    - `target()` now takes an optional month key, and a **prior** month resolves
      from history only — `referral_mop.json` is *this* month's plan and would
      silently score an old month against today's targets.
    - Component variants (Sales / Non-Sales) have **no** baseline yet and
      correctly render none: those target blocks only start in Sep'26, so there
      is no closed month to compare against until Oct.
  - **⚠️ Two artefact guards added, both about not getting disproved in a room:**
    (1) an own-rate over 100% is real on the effort basis (MS/MD count actions in
    the month whatever month the lead came from — India Ops/AMC showed
    **109.1%**) and is now marked `*` with an inline explanation rather than
    printed naked; (2) the sub-channel **named as the mover must clear
    `MIN_DENOM_RATE`** — Referral_Others posted the largest mix term (+2.2pp)
    purely because its share moved from 1.6% to 6.1% on tiny volume, and naming
    it as the cause would have been indefensible. If no sub-channel clears the
    floor the verdict falls back to "execution".
  - Also fixed while verifying: the India strip had `minmax(168px,1fr)`, which
    stranded the 5th (HOTO) tile alone on a second row beside dead space —
    now 132px so all five sit on one row and still collapse on narrow windows.
- **Step 3 (Explore mode) is BUILT and browser-verified**, same file. An
  **Act / Explore** toggle in the top bar; both modes read the *same* signal
  objects, which is the whole point — separate engines would disagree and the
  first owner to spot that would end adoption.
  - **Explore is uncapped and does NOT de-duplicate, deliberately** — in an
    investigation you *want* a city at every variant to see where a gap sits.
    Under-powered scopes are kept and visible but render **"too small to call"**
    in place of an impact number, a deviation and a rank.
  - **New grain: city × sub-channel** (India included). No month carries
    per-sub-channel MOP, so a sub-channel is held to its **own group's** plan
    rates via `SC_GROUP` + `scPlanRates()` (which falls back group → noBtl/btl →
    all). Two separate signals per sub-channel, because they have **different
    owners**: *conversion*, computed by synthesising a target at the
    sub-channel's own BQL so `bridge()`'s volume effect is exactly zero — which
    is precisely the Step 0-validated `actualOrders − ownBQL × pr1 × pr2 × pr3`;
    and *volume*, measured **against LMTD only** and labelled "no plan, LMTD
    only", since a sub-channel has no volume target.
  - **Order→HOTO is in, as context.** `bridge()` now takes a stage list
    (`STAGES3` / `STAGES4`); `mixDecompose` indexes `STAGES4`, a same-order
    superset, so a stage index from either bridge resolves. **A 4-stage run only
    yields a signal when Order→HOTO is the dominant driver** — for any other
    driver it would restate the Order signal in a second currency, which is
    duplication, not insight. HOTO signals carry `currency:'HOTO'`,
    `isContext:true`, sort after every order signal, and are labelled
    "context, not an ask".
  - **Facets are Yash's categories, as filters over the one set:** Category
    (All / BQL / Funnel / Closing / Handover), Grain, Owner, Scope. They
    compose. Rows expand in place, reusing `renderSignal()`.
  - **Verified in the browser:** 30 signals at day 2 (4 national, 13 city,
    13 sub-channel); facets compose exactly (30 → 13 on `sc` grain → 4 adding
    `funnel`); Act/Explore buttons both switch; row expansion renders the full
    card; the wide table scrolls inside its own `overflow-x:auto` box with a
    sticky header and **zero body overflow**.
  - **⚠️ Verification gotcha that cost a debugging cycle — worth remembering:**
    running `var target = ...` through the browser tool's `javascript_exec`
    declares it in **page global scope**, which clobbered this page's own
    `target()` MOP accessor and made `render()` throw `"target is not a
    function"` — silently leaving the previous DOM, so facets *looked* broken
    while `facetMatch()` was provably correct. Wrap probe code in an IIFE, or
    avoid names the page already uses. Also note the console-message tool
    aggregates across a tab's history, so an error from an earlier `?v=` load
    keeps reappearing after a reload — check the URL in the stack before
    believing it.
- **Also relevant and already built but UNREACHABLE: `C.aging`
  (index.html:1214) + `bAging()` (index.html:4712)** already compute exactly the
  "x leads sitting at stage for y days" figures Signals needs (`bms` = created
  this month, no MS · `mmd` = MS, no MD · `mo` = MD, no Order), city-wise, in age
  buckets, with owner labels. Still no nav entry (Section 13). Signals is its home.
  Preserve the existing asymmetry — `bms` is current-month-scoped, `mmd`/`mo` are
  not, deliberately.
- **⚠️ Local runtime gotcha for future sessions: there is NO `python`, `python3`,
  `py` or `node` on the shell PATH.** Python 3.13 does exist, at
  `C:\Users\user\AppData\Local\Programs\Python\Python313\python.exe` — call it by
  full path. Node is not installed at all. Note `preview-local.bat` invokes a bare
  `python -m http.server`, so it works from Yash's own shell but not from this
  one. Also: the Browser pane's page tools **cannot act on a `file://` URL** — a
  local HTML file has to be served over the local server before it can be read or
  screenshotted.
- **Step 4 (worklists) is BUILT and browser-verified**, same file. This is the
  step that makes a signal end in assignable work rather than a percentage.
  - **`referral_leads.json` (30.7 MB) is lazy-loaded**, never at page open —
    a "Load worklists" button in the top bar, or per-card. That lazy load is
    the whole reason this page still opens in seconds.
  - **Each lead lands in exactly ONE pool**, the furthest stage it is stuck at,
    via a cascade: `ohoto` (order, no HOTO) → `mo` (MD, no order) → `mmd` (MS,
    no MD) → `bms` (created this month, no MS). So no lead is ever counted in
    two worklists. Live pool sizes at day 7 Sep'26: **bms 980, mmd 4,180,
    mo 17,167, ohoto 1,067**.
  - **⚠️ The disposition filter turns out to matter enormously — it is not a
    nicety.** Of 23,394 raw stuck leads, **12,913 (55%) are already closed**
    (`Closed - Lost` / `Closed - Cold` / `Closed - Won`) leaving 10,481 live.
    Nagpur MD→Order alone: **1,479 raw → 778 excluded → 701 live**. Every
    backlog figure would have been more than 2x overstated without it, which is
    exactly the failure mode that gets a tool disproved in a room.
  - **Workable window is 7–30 days**, valued in orders by carrying the pool
    forward through the remaining *plan* rates (`poolWorth()`). Nagpur MD→Order:
    82 workable, worth ~66 orders. Each card also shows the age distribution,
    the top `SCApp_Stage` reasons, and who holds it — **owner field follows the
    ownership split**: `lrm` for bms/mmd, `scOwner` for mo/ohoto.
  - **CSV download** per worklist: lead_id, city, sub_channel, stuck_at,
    days_stuck, scapp_stage, scapp_status, lrm_email_id, sc_email_id, sorted
    oldest first. Plain blob download — works here because this is a served
    page, not an Artifact.
  - **⚠️ Display fix worth keeping:** "0 leads worth working now" is often
    *correct* early in the month (the `bms` pool only covers leads created this
    month, so on day 7 none can be past a 7-day window) but reads as "nothing
    here" and would cost trust. The card now leads with the live count and says
    why nothing is workable yet.
  - **RESOLVED 2026-09-08 — "open" is a STATUS WHITELIST, and no pool is
    date-scoped.** Yash's explicit definition: a lead is workable only at
    `SCApp_Status` in **`Open` / `Connected` / `Meeting` / `Prequalification`**
    (`OPEN_STATUS`), and a workable lead may come from an earlier month, so the
    `bms` current-month scope was **removed**. This diverges from
    `index.html`'s `C.aging`, deliberately.
    - **The numbers prove the whitelist is the right gate, not a date window.**
      Widening `bms` took it from 980 to **28,954 raw**, and the whitelist cuts
      that to **2,556** — 82% of the widening was closed or abandoned. Full
      picture: raw 51,368 → open 12,262 → workable (7–30d) **1,988**
      (bms 746 · mmd 183 · mo 912 · ohoto 147).
    - **⚠️ ONE DELIBERATE EXCEPTION, flagged to Yash, in `OPEN_STATUS_EXTRA`:**
      those four statuses leave the handover pool **completely empty** — all
      1,065 orders awaiting handover carry status **`Booked`**, which for that
      pool *is* the open state. So `ohoto` additionally accepts `Booked`. Set
      `OPEN_STATUS_EXTRA = {}` to apply the four statuses with no exception.
    - **The null-status leads are correctly excluded, and this was checked, not
      assumed:** 2,723 leads have no status at all, and they are **not fresh
      records** — median age **406 days**, 2,648 of them 30+ days old, only 72
      under a week. They are abandoned, not new.
    - **Stage married to status, for the four open statuses** (Yash asked for
      this): `Open` (2,223) = Call Later 1,069 · Call Not Connected 882 ·
      Meeting Scheduled (BD) 139 · Assigned 133. `Connected` (805) = Meeting
      Postponed 366 · Meeting Confirmed - Customer Home 247 · Design Created
      124. `Meeting` (7,960) = **Meeting Done - Moderate 3,911 · Meeting Done -
      Hot 1,355** · Followup On Call 1,352 · Customer Not Reachable 593 ·
      On-Hold 393. `Prequalification` (249) = Qualification Remaining 137 ·
      Lost In Qualification 74 (a "lost" stage inside an open status — source
      quirk, tiny, left alone).
  - **Data observation, not a bug:** 125 of the India `bms` live pool have **no
    LRM email at all** (`(unassigned)`), the single largest "holder". Worth
    raising with Yash separately — unassigned leads cannot be chased.
  - **The day-7 Sep'26 read is a textbook case and worth carrying forward:**
    BQL is **+25.6% vs MOP** and +32.6% vs LMTD, yet Order is −41.1%. The bridge
    reads `450 → +115 volume → −235 BQL→MS → −13 MS→MD → −52 MD→Order → 265`.
    BQL→MS is **41.4% against a 70.9% plan**. The composition check says
    execution, not mix (mix only 13.8%) — and the sub-channel table shows why:
    **Online grew 32.2% → 39.9% of the mix while its own rate fell 43.2% →
    23.8%**, carrying −7.0pp of the −6.9pp total execution effect. Online is
    essentially the entire problem, again, exactly as in Aug'26.
- **UI redesign, 2026-09-08 — Yash's feedback was "very pale and boring".**
  This is a deliberate departure from Section 11's grey/black minimalism, which
  governs `index.html`; Signals now has its own visual system. What changed:
  - **Type:** Archivo (display/headings, tight tracking) + Public Sans (body) +
    DM Mono (all numerals, matching the dashboard's numeric face). Inter was
    dropped — it is the generic default and read as such.
  - **Full token-based palette with dark mode** via `prefers-color-scheme`.
    Every colour is declared on bare `:root` FIRST and only redefined in the
    media query — a colour defined solely inside the query renders one theme's
    text on the other theme's ground. Verified in both: light body `#eef1f6`
    with white cards, dark `#0c1017` with `#151b25` cards.
  - **A "the read" hero band** stating the conclusion in one generated sentence
    ("Order is 36.7% behind the day-7 plan. BQL→MS is the biggest drag at −226
    orders, while BQL Volume is holding up at +116"), plus the orders-vs-plan
    figure and — **now finally present, it was missing** — the **FY27 40k HOTO
    tracker** required by Section 8 rule 3.
  - **The Order bridge is now a real SVG waterfall** (floating bars, dashed
    connectors, "BIGGEST DRAG" annotation) instead of a flat row of boxes.
  - KPI tiles gained an attainment bar vs the prorated target; signal cards
    gained a severity rail, a rank badge and a magnitude bar relative to the
    largest signal in the current list.
  - **⚠️ The SVG scale lesson now cuts BOTH ways.** CLAUDE.md already recorded
    that a viewBox much NARROWER than the render width gets scaled up and
    magnifies labels (the LMP bug). The first waterfall attempt hit the inverse:
    a 1060-wide viewBox in a ~690px panel scaled to **0.65**, shrinking a 10.5px
    label to 6.8px. Fixed by pinning the viewBox near the real render width
    (780) with a matching `max-width:780px` and a `min-width` that makes it
    scroll rather than shrink — verified at **exactly 1.00** at 1280px.
- **Hosting question, answered 2026-09-08: GitHub Pages allows only ONE site
  per repository, and that is not a problem.** A Pages site serves every file
  in the published branch, so `signals.html` at the repo root is automatically
  live at `https://yashk-sse.github.io/Referral-Dashboard/signals.html` — the
  same site, a second page, no second Pages needed and no config change.
- **⚠️ NEXT, and Yash's own idea — loss-rate signals (Step 6).** Use the
  dispositions to detect leads from a given city/sub-channel closing
  `Closed - Lost`/`Closed - Cold` **early**, and whether that share is rising.
  Groundwork already done:
  - **"Early" has no timestamp to work from** — there is no close date in the
    data. The workable proxy is **stage-based**: a lost lead that never reached
    MS died before a meeting was even scheduled. That is better than a time
    proxy anyway.
  - **⚠️ Raw loss rate by creation month is NOT comparable across months** and
    would be read wrong. Measured 2026-09-08: Online loses 68.6% of May-created
    leads but only 21.2% of September's — because September's leads have not had
    time to close. **Loss rate must be compared at equal cohort age** (e.g.
    "of leads created 30–60 days ago, what share is already lost with no MS"),
    which is the same maturity discipline as the read-maturity gate.
  - The signal is real: at equal maturity **Online is far the worst** (68.6% of
    May cohort lost vs Sales 45.0%), and **~83% of Online's losses happen before
    any MS** (57.4pp of its 68.6% is early loss). Same story as every other
    analysis this session.
- **Next up, in order (from the spec's build sequence):** ~~Step 1 Act mode
  thin~~ → ~~Step 2 credibility layer~~ → ~~Step 3 Explore mode~~ → ~~Step 4
  worklists~~ (revive the dead `C.aging`, use the new `leadId`/`lrmEmail`/
  `scEmail`, aged-lead counts split 7–30 workable vs 30+ status-unconfirmed,
  Order→HOTO handover backlog, CSV download — this is the step that makes a
  signal end in *work*, and the first one that needs `referral_leads.json`
  lazy-loaded) → Step 5 lifecycle, suppression and sharing. The loader fix runs
  in parallel and blocks nothing. **Shadow-run 2–3 weeks with Yash only before
  any owner sees a read.**
- **RESOLVED 2026-09-08 — dispositions are LIVE in `data/referral_leads.json`.**
  Columns are **`SCApp_Stage`** and **`SCApp_Status`** (Yash confirmed the names;
  the Apps Script now selects them). 68,999 lead rows, **96.1% carry a stage**.
  - **⚠️ The OOM this caused, and its two-part fix — read before touching the
    push path again.** Adding two columns tipped `runReferralLeads` over the
    Apps Script memory ceiling. The cause was **not** the query: `pushToGitHub`
    base64-encoded the whole ~31 MB file (+33%) and then let `ghPost`
    `JSON.stringify` a body *containing* that string, so **four** large strings
    were live at once (original, base64, body, payload) — roughly 150 MB. Fixed
    by using GitHub's `encoding:"utf-8"` blob form (no base64 at all), building
    the payload string directly, and releasing the original once escaped. Also
    fixed: `runBigQuery` accumulated pages with `allRows.concat()`, allocating a
    fresh full-size array on each of ~14 pages; and `Opportunity_Id` + `Pincode`
    were dropped from the lead query (both read **zero** times in `index.html`,
    and `Opportunity_Id` survives as the `COALESCE` fallback for `lead_id`).
    - **Follow-on bug, also fixed:** the log line after the push read
      `jsonData.length` *after* `jsonData` had been nulled to free memory, so it
      threw `Cannot read properties of null` — **the push had already
      succeeded**, making a working run look failed. The count is now captured
      before the release. If a future run shows a `TypeError` right after a
      `GitHub push OK` line, the data is fine; look at the logging, not the push.
  - **The disposition vocabulary, from the live data (2026-09-08).**
    `SCApp_Status` is the clean 9-value axis and is what should drive bucketing;
    `SCApp_Stage` (42 values) is the granular "why".
    - **Status:** `Closed - Lost` 22,997 · `Closed - Won` 17,587 ·
      `Closed - Cold` 13,349 · `Meeting` 7,960 · null 2,723 · `Open` 2,223 ·
      `Booked` 1,106 · `Connected` 805 · `Prequalification` 249.
      **Closed = 53,933 (78%); genuinely live = 12,343.** `Closed - Won` matches
      the `Order Confirmed` stage count exactly (17,587), a useful consistency check.
    - **Biggest stages:** `Lead - Not Interested` 18,990 · `Order Confirmed`
      17,587 · `Lead - Not Qualified` 6,546 · `Inactive Lead` 5,492 ·
      `Meeting Done - Moderate` 3,911 · `Meeting - Not Interested` 1,909 ·
      `Meeting - Not Qualified` 1,614 · `Meeting Done - Hot` 1,355 ·
      `Call Not Connected` 882 · `Lost to Competitor` 721 · `Meeting Postponed` 366.
    - **⚠️ This removes the biggest stated limitation of Step 4.** CLAUDE.md
      previously recorded that an aged-lead backlog would be *overstated* because
      a genuinely open lead could not be told apart from a dead one. It can now:
      exclude `Closed - Lost` / `Closed - Cold` / `Closed - Won` from the
      workable backlog and keep `Open` / `Connected` / `Meeting` /
      `Prequalification` / `Booked`. **`Meeting Done - Hot` (1,355) and
      `Meeting Done - Moderate` (3,911) are exactly the live MD→Order worklist** —
      meetings done, no order, still warm. The 7–30 / 30+ age split is still
      worth keeping, but it is no longer the only defence.
- **Git identity was unset in this repo and broke two commits plus left a
  half-finished rebase** (recovered from reflog, nothing lost). `user.name` /
  `user.email` are now set **repo-locally** to `Yash Khandelwal` /
  `yash.k@solarsquare.in`, matching every existing commit.

**As of 2026-09-03 (5 Expansion cities + Vadodara merge — reviewed, merged and
PUSHED as `515f95f`. Next up: a "Last Month Performance" tab, SCOPED AND AGREED
but NOT STARTED — see the plan below before building anything):**

- **`CITIES` is now 37 (was 32), Expansion is 14 (was 9).** Added `Raipur`,
  `Jodhpur`, `Salem`, `Visakhapatnam`, `Erode` — all `Exp` tier. (`Vijayawada`
  was already there; Yash's list named it but it needed nothing.) These were in
  the BigQuery data but not in `CITIES`, so their volume counted into every India
  and tier total with no city row — ~1.9% of FY27 BQL invisible, Aug'26 India BQL
  5,322 vs 5,145 summed across city rows.
  - **Per Yash: visible in City Summary and the funnels, absent from the MOP
    tabs.** That needs no special-casing — none has a `referral_mop.json` entry,
    so `hasMop()`/`hasMopV()` already exclude them. Both behaviours verified.
  - **`Raipur` is the one that matters going forward** — 0–1 BQL/month through
    July, then 57 in Aug and 7 on Sep 1 alone (~210/month pace), ramping almost
    entirely through `Referral_Others`. `Jodhpur` is small but converts unusually
    well (Aug: 11 BQL → 10 MS → 10 MD → 5 Order → 5 HOTO).
- **`cityFix()` is now a named `CITY_MERGE` map** — `Bengaluru→Bangalore` (as
  before) plus **`Vadodara→Ahmedabad`** (new, Yash 2026-09-03). Applied to
  Referral AND Digital, effort AND leads, since `cityFix` is shared.
  **⚠️ This map is deliberately NOT the same list as the Customer App pipeline's
  `CITY_MERGE_MAP` in `scripts/pull_customer_app.py`** — that one also folds
  `Salem→Bangalore` and `Ajmer→Jaipur`, whereas here Salem is its own Expansion
  city. Don't sync them blindly.
- **Yash's standing ask: tell him if Vadodara ever becomes a big chunk of
  Ahmedabad, so the merge can be revisited. This is enforced in code, not
  memory** — `checkMergeVolumes()` fires a banner when a merged-away city reaches
  **10% of its destination's BQL over a trailing 3 months, or 150 BQL of its
  own** (`MERGE_ALERT_SHARE` / `MERGE_ALERT_ABS`). A new `rawCity` field on
  `ED_ALL` rows carries the pre-merge name so the source city can be measured
  after the merge. Correctly silent today: Vadodara is 3 BQL across all Referral
  history, and its 792 Digital rows are all zero-valued.
  - **Known quirk, harmless, left as-is:** `MERGE_STATS[city].rows` counts
    `cityFix()` calls across all four datasets (Referral effort + leads, Digital
    effort + leads), so Vadodara reads 810 rows while Referral effort alone has
    15. It is not displayed anywhere and the alert itself measures BQL off
    `ED_ALL.rawCity` (Referral effort only), so the threshold logic is correctly
    scoped — but don't read that `rows` number as Referral volume.
- **⚠️ Still unaddressed, needs a decision from Yash** (the remaining unmapped
  values, all confirmed against fresh data 2026-09-03): **`Inactive`** (1,421 BQL
  lifetime, 430 in FY27 — not a city, looks like a deactivated-pincode
  placeholder; its lower funnel went to zero after July while BQL kept flowing,
  which is worth a separate look. Probably belongs filtered in
  `Referral Dashboard.gs` at the BigQuery level, not client-side), **`Surat`**
  (discontinued: 81 orders / 76 HOTOs lifetime but only 1 order in FY27 —
  near-dead, low priority), and **`Ajmer`** (zero volume anywhere, ever).

**As of 2026-09-03, later — "Last Month Performance" tab is LIVE in
`index.html`/`origin/main` (commit `49558b9`, reviewed and pushed after two rounds
of Yash's feedback). `index.preview.html` deleted; nothing pending. The MOP-history
prerequisite went in separately as `0b7a1e8`.**

- **New tab `lmp`, sidebar "Last Month Performance"**, directly under Actuals vs MOP.
  Deliberately **not** in `REFERRAL_TABS`, so Timeframe mode skips it (same
  precedent as `avm`). Code lives just above the `REFERRAL_TABS` declaration:
  `bLMP()` / `lmpRender()` plus `lmpBridge()`, `lmpWaterfall()`, `lmpBars()`,
  `lmpCards()`, `lmpSubTable()`, and the `LMP` state object.
- **Controls: Month . MOP split . Metric (Order/HOTO) . City.** The month picker
  lists only months in `referral_mop_history.json`, and **excludes the current
  month on purpose** — its MOP is a full-month figure, so comparing it to a few
  days of actuals reads as a catastrophic miss (Sep 1–2 alone: 58 orders against
  a 1,929 plan). MOP vs MTD and Actuals vs MOP already cover the running month
  with the target prorated. Defaults to last closed month.
- **The split buttons come from each month's own `variants` list** — Jul'26 offers
  1 (All), Aug'26 offers 3, Sep'26 offers 5. `lmpFixSplit()` re-points the split
  when the month changes, and the city falls back to India if it has no plan in
  the newly-picked month/split.
- **Order/HOTO switcher, per Yash 2026-09-03.** `LMP_MODES` drives an **N-stage**
  generalisation of `avmCalc()`'s sequential substitution: Order decomposes over
  2 rate stages (BQL→MD, MD→Order), HOTO over 3 (adding **Order→HOTO**). The
  Order→HOTO plan rate is **MOP's own implied HOTO/ORDER per city, not a flat 95%
  assumption** — Yash offered either; the implied rate was chosen for consistency
  with how every other stage rate is derived, and because it is per-city.
  India Aug is 88.8%, Sep 89.2%. **Order and HOTO headline tiles are always both
  visible** regardless of which one is being decomposed.
- **⚠️ The bridge can have an irreducible remainder, and it is surfaced, not
  hidden.** The effects telescope to
  `aBQL*prod(actualRates) - tBQL*prod(targetRates)`, which equals
  `actual - target` only while every intermediate stage is nonzero. **Both sides
  can break it:**
  - *actuals* — Effort basis counts actions in the month they happen whatever
    month the lead came from, so a scope can book an Order in a month it recorded
    no MD at all (Agra Sep'26 Sales: BQL 0, MD 0, Order 1);
  - *targets* — Varanasi's Sep'26 BTL row is `ORDER=0` with `HOTO=5`, so its plan
    implies HOTOs with no orders to come from.
  Where a rate does not exist the multiplicative split is genuinely undefined, so
  an explicit **"Unattributed"** effect (its own amber bar + a banner) carries the
  remainder. **Compute it as `deficit − sum(effects)`** — deriving it from the
  actual side alone silently missed the target-side case, which is exactly the bug
  that showed up as Varanasi failing the tie-out sweep.
  **All 10 affected cases are Sep'26 (a part-month) or that Varanasi row; Jul'26
  and Aug'26 — real closed months, which is all this tab will ever show — are
  completely clean.** A `lmpCoverage()` check also banners any month whose effort
  data covers fewer days than the month has.
- **Comparison cards are month-aware, which is subtler than it looks.** Whether
  `noBtl` is a real channel group or a roll-up **depends on the month**: from
  Sep'26 it rolls up sales+nonSales (so exclude it, showing Sales / Non-Sales /
  BTL), but for Aug'26 no such split existed and `noBtl` IS the base group (so
  show Non-BTL / BTL). `all` is always a roll-up. Getting this wrong silently
  dropped a card — August rendered only BTL until it was made month-aware.
  Verified the base groups sum to the combined total (Aug: 1,334 + 244 = 1,578).
- **Sub-channel table** measures each sub-channel against the **active split's
  own** plan rate, since no month has per-sub-channel MOP. Reproduces the Aug'26
  finding at India/All: Online −292 orders, Sales +88.
- **Reuses existing machinery** — `MOP_VARIANTS` for labels and sub-channel sets,
  `TIERS` for city sort, `autoSort`, and the same largest-remainder allocation so
  displayed effects always tie to the displayed gap.
- **`LMP_ACT_CACHE` is cleared in `precompute()`** so the Old/New BQL and
  First/Total MS/MD toggles re-aggregate past months too (verified: India Aug BQL
  752 → 728 → 752 across a toggle round-trip).
- **Verified in the browser:** 456 month × split × metric × city combinations all
  tie exactly (raw floats to 1e-6 AND after integer allocation); 200 combinations
  across the *selectable* months have zero unattributed remainder; the Varanasi
  guard still fires when Sep is forced; all 23 tabs build; no console errors; no
  horizontal body overflow. Aug Order reads 2,193 → −337 → −350 → +72 → 1,578 and
  Aug HOTO reads 1,948 → −299 → −311 → +64 → +29 → 1,431.
- **⚠️ Note on a 1-unit drift vs the published artifact:** the standalone Aug'26
  artifact says Order actual 1,579 / gap −614; the tab says 1,578 / −615. **The
  tab is right** — the Apps Script rewrites full history on every run, so a closed
  month can still shift by a unit as source data is corrected. Expect a static
  report and this live tab to diverge slightly over time; that is the pipeline
  working, not a bug.
- **Cosmetic, not fixed:** for Aug the two cards render BTL before Sales+Non-Sales
  (they follow `MOP_VARIANT_ORDER`, where `btl` precedes `noBtl`). Sep's order is
  natural (Sales / Non-Sales / BTL).
- **Round 2 of Yash's review, 2026-09-03 (all in the same preview):**
  - **⚠️ The charts were rendering ~2x too large, and the cause is worth
    remembering:** an inline SVG at `width:100%` on an 820-unit viewBox gets
    *scaled up* by the browser on a wide panel, magnifying every label — an 11px
    label rendered at ~22px. Fixed by widening the viewBox to 1120 and adding a
    matching `max-width:1120px`, so it renders at exactly 1:1 (verified: scale
    factor 1.00) and still scales down on a narrow window. **Any future SVG chart
    here needs that max-width or it will look enlarged the same way.**
  - **Ranked-bar value labels now sit INSIDE the bar** (white) once it is at least
    46px wide, outside otherwise. The longest bar reaches the axis, so an outside
    label landed on top of the city name (Nagpur). Verified zero label collisions
    across every city in both metric modes.
  - **LMP tables use a `.lmp-tbl` class that centres headers AND cells** (first
    column stays left). The base stylesheet has `th{text-align:left}` with no rule
    for `td`, so a header with an inline `text-align:right` never lined up with
    its own numbers — that mismatch is what Yash saw.
  - **Excel export on both `lmp` and `avm`** (`exportLMP()` / `exportAVM()` in the
    injected code). **ExcelJS is lazy-loaded from cdnjs on the first click**, not
    at page load — it is ~900KB and export is occasional, so the dashboard's load
    time is unchanged (verified: only Chart.js is in `document.scripts` until the
    button is used). cdnjs is not a new host; Chart.js already comes from there.
    - LMP writes 4 sheets (Bridge / Cities / Channel groups / Sub-channels) and
      **embeds both charts as PNGs**. `svgToPng()` inlines the computed styles
      onto a clone first, because document CSS does not travel with a serialized
      SVG, and paints an opaque white backing so the image is readable on a sheet.
      Fonts fall back to a generic mono stack inside the isolated image — the
      Google faces will not resolve there, and that is accepted.
    - AVM reads the **rendered** table rather than recomputing, so the file always
      matches what is on screen including the active tier/city filter and MOP
      variant. Numbers are stripped of `,` `+` `%` `pp` and the unicode minus so
      Excel gets real numbers it can sort and chart.
    - **Native (editable) Excel charts are NOT produced** — SheetJS community
      cannot make them and ExcelJS has no chart API, so the charts go in as
      images. Raw OOXML chart XML would be the only route; not attempted.
    - Verified end-to-end: a real 140KB buffer with a `PK` zip signature, 4
      sheets, 2 embedded images, and the button returning to its idle label.
  - **Self-expiring "New" badge on the nav item** — `LMP_RELEASE` +
    `LMP_NEW_DAYS` (7), applied by `markLmpNew()` after `init()` so a channel
    switch cannot lose it. 8px, 0.55 opacity. It removes itself; nobody has to
    remember. Bump `LMP_RELEASE` to re-flag the tab after a future change.
  - **Resolved: the nav item sits LAST in the Overview group** (Yash confirmed
    2026-09-03 he meant it as an instruction, not a description). The `rep('nav')`
    anchor in the injector is `BQL Quality`, not `Actuals vs MOP`.
  - **No tier column in either export** (Yash, 2026-09-03). The LMP Cities sheet
    dropped its `Tier` column, and the Actuals vs MOP export reads the City cell
    with the `.ctag` badge removed — that cell's `textContent` is otherwise
    `"NagpurFocus"`, the same markup quirk that once broke City Summary's
    India-row pin check.

**Original plan for the tab, as scoped and agreed before building (2026-09-03) —
kept because it records the decisions and their reasons:**

A new Referral tab reproducing the Aug'26 Actuals-vs-MOP analysis Claude built as
a standalone artifact this session, but native to the dashboard and auto-rolling
each month. **All four decisions below are Yash's explicit answers — don't
re-litigate them.**

- **⚠️ BLOCKER, must be solved first: there is no MOP history.**
  `data/referral_mop.json` holds ONE unlabelled month and is overwritten every
  time. Building the Aug'26 report required recovering August's targets from
  commit `94fb5c3`/`331920a`. The dashboard cannot read git at runtime, so the
  tab has nothing to compare against once October's workbook lands.
  **Agreed fix: a NEW `data/referral_mop_history.json`**, keyed by month, written
  by `build_mop_json.py` *alongside* the existing flat current-month file (which
  stays exactly as-is, so the 4 live MOP tabs carry zero risk). Shape:
  `{months:{"2026-09":{label,variants:[...],cities:[...]}}}` — the per-month
  `variants` array is load-bearing: it tells the tab which split buttons to
  render, so Aug shows 3 and Sep shows 5 with no guessing. Re-running the script
  for a month already present replaces just that entry and reports the diff.
  ~17KB/month, trivial.
- **Backfill reality, checked commit-by-commit 2026-09-03:** only **Jul, Aug and
  Sep '26** are usable. `Sep'26` (`ca3f513`) has all 5 variant blocks; `Aug'26`
  (`94fb5c3`) has 3 (noBtl/btl/combined); `Jul'26` (`db6a526`) is a flat schema
  with no BTL split but *does* carry `ORDER`, so it supports the combined view
  only — and its "All" isn't composition-comparable to Sep's. **Jun'26 and
  earlier (`ed2f908`, `df00fa6`, `4405191`, `b9fe8a2`) have NO `ORDER` field at
  all**, so the Order-deficit bridge is impossible for them — don't try.
- **Month picker, defaulting to last month** (Yash's choice over a fixed
  last-month view). Lists exactly the months present in the history file, so
  picking `Aug'26` in October works.
- **Scope = the analytical core:** the Order-deficit bridge waterfall with split
  + city selectors, the ranked city chart, the BTL-vs-Non-BTL comparison cards
  (city-aware), and the Non-Sales sub-channel breakdown. **Deliberately dropped:**
  the "checking the volume effect yourself" rate-verification section, which
  existed to answer a one-off question.
- **HOTO is in scope** (Yash, 2026-09-03): add a HOTO row/tile alongside Order in
  the KPI area. The bridge itself stays Order-only — it decomposes Orders — but
  the team reads performance in HOTO terms because the FY27 40K target is
  HOTO-denominated.
- **Reuse, don't reimplement:** `avmCalc()` (~line 2144) is already exactly this
  bridge, and `MOP_VARIANTS`/`mvT`/`mvA`/`hasMopV` already handle the 5-way split.
  The tab should call them so the methodology has one source of truth.
- **Exclude from `REFERRAL_TABS`** so Timeframe mode skips it — same precedent as
  `avm`, since a named past month is inherently a fixed period.
- **Guard the missing-MOP case:** if a month has no MOP loaded, say so explicitly
  rather than rendering zeros/-100%.
- **Per-sub-channel MOP still won't exist.** From Sep, Sales and Non-Sales have
  their own targets, so those compare against their own plans. But Online /
  Ops-AMC / Referral_Others have no individual targets (the workbook gives one
  "Non Sales" column), so "which sub-channel is dragging" still has to measure
  against the blended Non-Sales rate. Flagged to Yash; a workbook change if he
  ever wants it properly.
- **Reference for what the tab should contain:** the published artifact
  `https://claude.ai/code/artifact/73f085e1-33e4-4264-84d8-260881a8e81a`
  ("August MOP Shortfall"), and the two generator scripts left in this session's
  scratchpad (`aug_report.py` computes the bridge + sub-channel layer,
  `gen_report.py` renders it). **The scratchpad is session-local and will be
  gone** — the scripts are not in the repo, so treat the artifact as the spec.
- **Analytical findings worth carrying in** (Aug'26, verified, bridge reconciles
  to 6dp): India Order gap −614 splits ~50/50 between BQL volume (−337) and
  BQL→MD conversion (−350), with MD→Order actually *beating* plan (+73). BTL
  decayed ~2x faster than Non-BTL (BQL −26.2% vs −13.3%; BQL→MD −20.4pp vs
  −10.8pp) but converted MD→Order far better (60.0% vs a 46.6% plan) — BTL's
  problem is reaching a completed meeting, not closing one. Within Non-BTL,
  **Online is essentially the entire conversion problem**: 32% of BQL, BQL→MD
  35.6% against a 63.9% plan (−28.3pp), costing −291 orders, while **Sales beat
  the plan rate by +88**.
- **⚠️ Rounding lesson from the artifact, worth repeating in the tab:** the three
  bridge effects are floats summing to the Order gap; rounding each independently
  leaves the displayed effects a unit off the displayed gap (Nagpur showed
  −135/+3/−6 against a −139 gap). Use largest-remainder allocation so displayed
  figures always tie — a report whose numbers don't add up invites exactly the
  kind of (correct) challenge Yash raised about the rate multiplication.
- **⚠️ Rate-multiplication gotcha Yash hit, and the fix applied:** each split
  converts at its own rate, and `(MD/BQL) × (Order/MD)` telescopes to that
  split's own `Order/BQL`. Non-BTL is 63.91% × **54.60%** = 34.90% (not the
  Combined 53.14%, which gives a misleading 33.96%). The artifact originally
  showed only BQL→MD, which made this impossible to check — **the tab must show
  MD→Order actual vs plan too**, not just BQL→MD.

**As of 2026-09-02 (September MOP + a new 5-way MOP variant selector — reviewed,
merged, and PUSHED as commit `ca3f513`; `index.preview.html` deleted, nothing
pending):**

- **September MOP is loaded into `data/referral_mop.json`** from Yash's new
  `MOP Sep Referral.xlsx`. **The file's schema changed** — it now carries **5**
  target blocks per city instead of 3:
  `sales` / `nonSales` / `btl` / `noBtl` / `combined`, each `{BQL,MS,MD,ORDER,HOTO}`.
  `noBtl` and `combined` keep their exact pre-Sep names and meanings, so **an
  unmodified `index.html` consumes the new file with zero code changes** — the
  variant selector below is purely additive.
  - `noBtl` = the workbook's own "Total (Sales+Non-Sales)" column, **taken as
    given** (Yash's explicit call 2026-09-02 — see the rounding note below).
    `combined` = `noBtl + btl`, computed.
  - **Non-Sales = `Online` + `Ops / AMC` + `Referral_Others`** (confirmed against
    the actual `sc` values present in `ED_ALL`). Sales = `Sales`, BTL = `BTL`.
- **New `scripts/build_mop_json.py`** converts the monthly workbook to the JSON —
  the 3-way split is too many numbers to retype safely each month. Run
  `python scripts/build_mop_json.py "MOP Sep Referral.xlsx"` (`--dry-run` to
  inspect). It **asserts the workbook's column layout** before trusting its
  hardcoded column offsets, so a shifted/renamed column fails loudly instead of
  silently producing wrong targets. `SUM_TOTALS=False` at the top of the file is
  the rounding decision below — flip it if that call ever changes.
- **⚠️ The source workbook is internally inconsistent by ±1 in places, and this is
  inherent to it, not a transcription error.** Every column is rounded
  independently, so:
  - `Total (Sales+Non-Sales)` ≠ `Sales + Non Sales` in **27 of 140 cells**, always
    by exactly ±1.
  - The **India row ≠ the sum of its city rows** in 14 of 20 metric/block
    combinations, by 1–3 units.
  **Resolved 2026-09-02, Yash's explicit call: use the workbook's figures verbatim**
  (the plan as signed off) and accept that the parts don't always tie. Don't
  "fix" this by recomputing without a fresh ask — the script reports the deltas
  on every run so the drift stays visible.
- **⚠️ Two genuine-looking data errors in the Sep BTL block, flagged to Yash, not
  altered:** **Varanasi BTL has `ORDER=0` but `HOTO=5`** (HOTO can't exceed Order)
  and **`MS=11` but `MD=13`** (MD can't exceed MS). Both are new in Sep — Aug's
  Varanasi BTL row was `ORDER=0, HOTO=0`. Separately, BTL `MS > BQL` shows up for
  Ahmedabad and Aurangabad, but that pattern is **pre-existing and accepted** (Aug
  had 9 such cases, Sep only 2) — don't re-flag it.
- **The 5-way MOP variant selector is LIVE in `index.html`/`origin/main`**
  (commit `ca3f513`, merged and pushed 2026-09-02 after Yash's explicit go-ahead).
  What it does:
  - A **tab-local** 5-option selector (`Sales` / `Non-Sales` / `BTL` /
    `Sales + Non-Sales` / `All`) in the `.fbar` of the **4 MOP-target tabs only**:
    `mop` (MOP vs MTD), `avm` (Actuals vs MOP), `india` (India Summary), `city`
    (City Summary). **Per Yash's explicit choice 2026-09-02** over the two
    alternatives offered (replacing the global BTL toggle with a 5-way switch, or
    adding a second global control) — so **the global top-bar BTL toggle is
    deliberately untouched** and still scopes every other tab exactly as before.
  - The selector scopes **both the target and the actuals** it's compared against,
    so the two always describe the same population. Globals: `MOP_VARIANTS` (label
    + target table + the `scs` sub-channel list per variant), `MOP_VARIANT_ORDER`,
    `MOP_VARIANT` (defaults `'all'`), and 3 new target tables `MOP_SALES` /
    `MOP_NONSALES` / `MOP_BTL` alongside the existing `MOP_NOBTL` / `MOP_COMBINED`.
  - **`setBtlSwitch()` now also sets `MOP_VARIANT` (`'all'`/`'noBtl'`)**, so the
    pre-Sep behaviour ("exclude BTL" ⇒ MOP tabs compare against the W/O-BTL
    target) still holds by default. Picking a variant afterwards is a deliberate
    local override, left alone until the global toggle moves again.
  - **Actuals come from a new `C.cscAll` / `C.cscAllL`** (city × sub-channel, MTD
    and LMTD) built in `precompute()` **from `ED_ALL`, not `ED`** — deliberately,
    so picking the BTL variant still shows BTL actuals even while the top bar has
    BTL excluded. Accessors: `mvT` (target block), `mvMTD` (prorated target,
    variant-aware twin of `C.mopMTD`), `mvA`/`mvAL` (actuals), `hasMopV`
    (variant-aware twin of `hasMop`), `mvScs` (variant's sub-channels, optionally
    intersected with a tab's own sub-channel filter). **`C.india`/`C.cMTD`/
    `C.mopMTD`/`hasMop` are all left untouched** and still serve the ~14
    out-of-scope tabs on the global BTL toggle.
  - `hasMopV` means **the BTL variant lists only the 15 cities with a BTL plan**
    (MOP vs MTD and Actuals vs MOP drop from 28 rows to 16 incl. India) with no
    separate city list to maintain — `applyMopBlock()` already skips all-zero
    blocks, so a BTL-less city never gets a `MOP_BTL` entry at all.
  - On India/City Summary the existing sub-channel filter now lists **only the
    active variant's** sub-channels and narrows *within* it. `setMopVariant()`
    clears `_msState`/`_msPending` for `i-sc` and `city-sc-f`, because
    `getMSVal()` infers "all selected" from the option count and would otherwise
    misread a selection made under the previous variant.
  - **Verified in the browser** (local server, `index.preview.html`): all 5 target
    tables load with values matching the workbook exactly; the rendered India row
    matches the workbook for all 5 variants; variant actuals cross-check against an
    independent `ED_ALL` aggregation at India **and** city level; `sales+nonSales
    = noBtl` and `noBtl+btl = all` both reconcile exactly; the BTL toggle still
    syncs the variant; all 14 out-of-scope tabs still build and none shows the
    selector; stale sub-channel selections are discarded on variant switch. No
    console errors.
- **⚠️ The silent production-fallback trap bit again 2026-09-02 — now made
  visible (in the preview file, same review batch).** Yash reviewed the preview
  and reported "the numbers look old, Aug only" — screenshot showed India
  combined BQL 6,289 / Order 2,193 (August) instead of 5,244 / 1,929
  (September). **The data was never stale**: `data/referral_mop.json` on disk had
  the correct Sep figures the whole time, and the same page served over
  `http://localhost:8743` rendered 5,244 correctly. The cause was `fetchJSON()`'s
  fallback — opening `index.preview.html` directly (`file://`) makes the local
  `data/` fetch throw, so it silently loads from the live GitHub Pages copy, which
  still had August because nothing had been pushed. **This is the third time this
  exact trap has cost a review cycle** (Section 12 documents the first, 2026-08-03,
  with the identical "MOP looks wrong locally" symptom). Fixes applied:
  1. **A `.srcwarn` banner** (`#src-warn`, rendered by `renderSourceWarning()`
     at the end of `init()`, anchored just before `#p-exec` so it sits at the top
     of the content area on every tab). Shows only when something actually fell
     back, lists which files, and — when `location.protocol==='file:'` — says
     explicitly to close the tab and run `preview-local.bat` instead. New
     `FELL_BACK[]` global records the fallbacks.
  2. **Cache-busting on the local fetch** (`?_=<Date.now()>` + `cache:'no-store'`),
     because a browser-cached data file produces the identical
     "my update didn't apply" symptom by a different route.
  **Note for future sessions: the browser also caches `index.preview.html` itself.**
  Hitting the page after editing it can silently serve the old HTML — this bit
  Claude once during this very session's verification (a newly-added global read
  as `undefined` until a `?v=N` cache-buster was appended). Always load the
  preview with a changing query param when verifying an edit.
- **⚠️ Lesson: a stale LOCAL clone made September's data look missing entirely.**
  Mid-session Claude reported "there is NO September actuals data" because the
  local `data/referral_effort.json` had last been pulled 2026-08-25 and ended
  2026-08-24, so every MTD figure rendered as 0 / -100% vs MOP. **That was wrong** —
  `origin/main` had 59 newer automated commits including
  `📊 Referral effort: 02 Sep 2026 11:24 AM IST`. After `git pull --rebase` the Sep
  data was there (52 rows, all Sep 1: 93 BQL / 8 Order / 6 HOTO). **The Apps Script
  and Customer App workflows push to `main` many times a day, so a local clone goes
  stale within hours.** `git fetch` before drawing ANY conclusion about data
  freshness or completeness — an "empty" current month is far more likely to be a
  stale clone than a broken pipeline.
- **Day-1 MOP percentages look alarming and are not.** With `C.yd` = Sep 1 the MOP
  tab shows India Actual 93 vs MOP MTD 175 (-47% BQL) but **-87% Order / -89% HOTO**.
  That asymmetry is the structural month-end skew already documented in Section 3
  (Order and HOTO both trend very high at month-end) plus the Order→HOTO lag —
  not a data or logic problem. Don't treat early-month lower-funnel deficits as
  signal.
- **⚠️ Pre-existing gap found while verifying (NOT introduced here, not fixed):**
  8 cities appear in the Aug'26 effort data but are absent from `index.html`'s
  `CITIES` list — **`Raipur` (38 BQL), `Jodhpur` (10 BQL / 4 Order / 3 HOTO),
  `Inactive` (76 BQL), `Ajmer`, `Erode`, `Salem`, `Surat`, `Visakhapatnam`**.
  Because `precompute()` builds the India aggregate from *all* rows but city rows
  only from `CITIES`, these **count into every India total while having no visible
  city row** — India Aug'26 BQL is 4,091 vs 3,958 summed across city rows, a
  133-BQL invisible remainder. `Raipur` is the one CLAUDE.md already anticipated
  ("expected to be added to the tier list next month"); `Jodhpur` and the
  `Inactive` bucket were not. Needs a decision from Yash (add to `TIERS`/`CITIES`,
  fold via a merge map, or exclude) — don't guess.

**As of 2026-08-25 (updated — found + fixed a real Customer App data-pipeline
regression that had been silently live for about a week, pushed):**

- **⚠️ The Customer App pipeline had been silently pulling only 2,000 of
  ~60,244 projects since around 2026-08-18 13:24 UTC — roughly a week of
  every Customer App number being wrong** before Yash caught it by noticing
  the Login Velocity tab showing ~226 lifetime installs pan-India (expected
  ~7,296 for a 2-month cohort). Root cause: Metabase stopped honoring the
  `"constraints": {"max-results": ...}` override in the `/api/dataset` JSON
  endpoint payload (confirmed 2026-08-25 via a live diagnostic query — the
  response's own `json_query.constraints` came back `None` even though we
  sent it, i.e. Metabase/the API gateway now drops the field rather than just
  ignoring its value) — so every pull since 08-18 13:24 UTC silently reverted
  to the ~2,000-row display cap, with **no error, timeout, or other signal**
  that anything was wrong. Nothing in this repo changed to cause it —
  confirmed via `git log` on `scripts/pull_customer_app.py`/
  `customer_app_query.sql` (no edits since 2026-08-05) and by diffing row
  counts across the auto-pull commit history (59,367 rows on the 08-18 09:59
  UTC pull → exactly 2,000 on every pull since, for a full week). This is a
  **Metabase-side behavior change**, not a query/schema change — a live
  `COUNT(*)` against `project WHERE project_state IN ('active','completed')`
  confirmed the true population is 60,244.
- **Fix (in `scripts/pull_customer_app.py`, `run_metabase_query()`): switched
  from the JSON `/api/dataset` endpoint to the CSV export endpoint
  (`/api/dataset/csv`)** — confirmed this returns the full, uncapped result
  set with no constraints override needed (this is the same endpoint
  Metabase's own UI "Download results" button uses, so it's an
  intentionally-uncapped path, not a workaround likely to get patched away).
  Two small follow-on normalizations were needed since CSV round-trips values
  differently than the old JSON response did: `date_anomaly` comes back as
  the string `"true"`/`"false"` (normalized to a real bool), and NULL
  timestamp fields come back as `""` rather than absent/`null` (normalized to
  `None` for the 5 date fields before writing JSON) — both purely
  representational, no logic changes. **If this ever regresses again**, the
  script's own comment on `run_metabase_query()` has the exact 4-query
  diagnostic to re-run (bare `COUNT(*)`, bare `SELECT` via `/api/dataset`,
  bare `SELECT` via `/api/dataset/csv`) before assuming anything else changed.
- **Re-pulled with the fix, verified, committed and pushed**
  (`data/customer_app.json` now 60,234 rows / 34 cities after the null-city
  drop + merge map — up from the broken 2,000). Re-checked the exact cohort
  Yash flagged (Installation reached in Jun 1–Jul 31 2026): **7,282 in the
  fixed data vs Yash's own reported ~7,296** — matches closely, confirms the
  fix. The GitHub Actions scheduled pull (`pull_customer_app.yml`) needed no
  changes itself — it just runs this script, so it picks up the fix
  automatically on its next scheduled run.
- **Every Customer App number pulled between 2026-08-18 13:24 UTC and this fix
  landing (2026-08-25) was silently wrong (undercounted, ~97% of projects
  missing)** — if Yash pulled any figures from the Customer App tabs during
  that ~week-long window for reporting, they should be re-checked against the
  now-fixed data.

**As of 2026-08-19 (updated — new "Actuals vs MOP" tab + City Summary/sort/freeze
polish, LIVE and pushed):**

- **New `avm` "Actuals vs MOP" tab is LIVE in `index.html`/`origin/main`**
  (commit `7fd723b`, reviewed and pushed same session). Sits right under "MOP vs
  MTD" in the sidebar. India row + all 27 cities with an Aug'26 MOP target,
  tier-sorted, grouped columns: **MOP Targets** / Actuals / Deficit / **Order
  Loss Attribution** / Projections (group header labels exactly as named —
  Yash asked for these specific wordings over the tab's original draft
  "Target"/"Loss Attribution"). Decomposes the MTD Order deficit into 3
  effects using a sequential-substitution bridge, built off **MOP's own
  BQL→MD and MD→Order implied rates — deliberately NOT the dashboard's usual
  3-stage BQL→MS→MD→Order funnel**, per Yash's explicit spec:
  1. **BQL Volume effect** — `(actualBQL - mtdTargetBQL) * targetR1 * targetR2`
  2. **BQL→MD Conversion effect** — `actualBQL * (actualR1 - targetR1) * targetR2`
  3. **MD→Order Conversion effect** — `actualBQL * actualR1 * (actualR2 - targetR2)`

  where R1 = MD/BQL rate, R2 = Order/MD rate, target = full-month MOP figures
  (ratio-invariant to prorating), actual = MTD. Sum of the 3 effects reconciles
  exactly to the MTD Order deficit (verified). The tab reads off the *existing*
  `ED`/`MOP` globals, so **no new BTL switch was built** — flipping the
  top-bar BTL include/exclude toggle already recomputes this tab live, same as
  every other Referral tab. `avm` is intentionally **not** in `REFERRAL_TABS`
  (so it's skipped by Timeframe/6-month mode entirely, same precedent as the
  unreached `aging` tab) — MOP tracking is inherently a current-month concept.
- **City Summary changes, same commit:** added a **BQL→MD%** column; both
  **BQL→MD%** and **MD→Ord%** now show Actual / MOP Target / LMTD together
  (colored green/red vs the MOP target rate specifically) — the other funnel
  columns (BQL→MS%, MS→MD%, MD→HOTO%, BQL→Ord%) deliberately stay LMTD-only,
  per Yash's explicit instruction that MOP-rate comparison is only meaningful
  for BQL→MD and MD→Order. **BQL→HOTO% column removed** entirely (5 render
  sites updated: `bCity()`'s India + city rows, `filterCityTable()`'s filtered
  aggregate + plain-India + per-city rows).
- **Frozen header row(s) + City column**, same commit, on all 3 wide tables —
  City Summary, MOP vs MTD, and the new Actuals vs MOP — via a new `.tw.freeze`
  CSS class (own internal `max-height`/`overflow:auto` scroll box, independent
  of the page's own sticky top bar, so no offset math against that bar was
  needed). Two-row grouped headers get per-row `top` offsets tuned against
  actual measured render heights (28px generically, 27px override for City
  Summary's slightly shorter row — see `#city-perf-tw` CSS rule); re-measure
  and adjust if header font-size/padding ever changes.
- **⚠️ Found and fixed a real pre-existing bug in the shared `makeSortable()`
  sort utility** (used by ~15+ tables dashboard-wide via `autoSort()`), while
  wiring up column-sort for the 3 tables above: it indexed columns via a flat
  count across *every* `<thead th>` (all header rows concatenated), which only
  happens to line up with tbody `<td>` indices for a single-row header. Any
  table with a grouped 2-row header (rowspan corner/spacer cells + colspan
  group titles — exactly City Summary/MOP vs MTD/Actuals vs MOP's own layout)
  was **silently sorting the wrong column** — e.g. clicking "MTD Order
  Deficit" was actually sorting by "Loss by MD→Order Deficit". Rewrote it to
  simulate the real header grid (`computeHeaderGrid()`, rowspan/colspan-aware)
  so only the last header row's cells are clickable and each maps to its true
  table-column index. Verified this didn't regress any pre-existing
  single-row-header table elsewhere (BQL Quality, Sub-Channel, etc. all
  re-tested after the change). India/aggregate rows stay pinned at the top of
  every sort (fixed a related edge case: City Summary's India row wasn't
  matching the old exact-match `'India'` pin check because its markup
  concatenates a tier-badge span's text into the same cell — pin check is now
  `startsWith('India')`).
- A one-off Excel report (`Referral_MOP_Report_Aug26_v2.xlsx`, not tracked in
  the repo) was also built this session with the same India+City MOP-vs-MTD
  and Order-loss-bridge analysis, both with and without BTL, for Yash's own
  offline use — mentioned here only for context, nothing in the repo depends
  on it.

**As of 2026-08-05, end of session (updated — 4th Customer App tab built, pending review):**

- **Customer App is fully LIVE in `index.html`/`origin/main`** through: Phase 2
  (`capp` Overview, `capptrend` MoM Trend — commit `7d1b610`), Phase 3 (`cappvel`
  Login Velocity — commit `e651ef4`), the HOTO/Installation field fix (commit
  `da50a1f`, see below), and a top-bar polish round — "last updated" timestamps
  (`#data-updated-lbl`/`#capp-updated-lbl`, mutually exclusive by channel, "IST"
  suffix dropped), a dashboard-wide table row-hover highlight, and the 8-button
  metric-switcher group collapsed into a single "⚙ Metrics" dropdown (channel
  switcher deliberately left as tabs — only 4 options, switched often) — commit
  `410899b`. Yash reviewed and explicitly approved every round before it was
  merged/pushed. Full detail in Section 15.
- **Customer App HOTO/Order Booked field sourcing — reversed AGAIN 2026-08-05.**
  [Corrected 2026-10-05: committed and live as `1038eff`.] History,
  in order (don't re-litigate earlier steps without new evidence):
  1. Originally: HOTO = `project.cx_approval_timestamp`, Order Booked =
     `project.order_closure_datetime`, Installation = `project.installation_date`.
  2. 2026-08-04: HOTO → `project.sales_handover_datetime`, Installation → a
     `usertasks` task-`039A` completion timestamp — per Yash's instruction to
     match his own Metabase question 1466. Installation and Commissioning
     reconciled exactly against his manually-read July'26 numbers (3,581, 4,129).
     HOTO did not (3,949 vs his ~4,476) — accepted as a working figure at the time.
  3. **2026-08-05 (current): HOTO → `lead.cx_approval_timestamp`, Order Booked →
     `lead.order_closure_datetime`** — per Yash's explicit instruction, backed by
     his own `COUNT(*)` reference queries against `public.lead` (226 HOTO, 442
     Order Booked, both for `>= '2026-08-01' AND < '2026-08-06'`). Note this is
     the SAME field name for HOTO as step 1 (`cx_approval_timestamp`) but now off
     the **`lead`** table, not `project` — genuinely different data, not a revert.
     Installation stays the task-`039A` timestamp from step 2; Commissioning
     (`project.commissioning_date`) has never changed. Joined via
     `project.lead_id = lead.lead_id` (LEFT JOIN — not every project resolves to
     a lead row).
  - **Reconciliation after re-pulling `data/customer_app.json` (2026-08-05),
    checked against Yash's exact reference window (Aug 1–5'26):**
    - **HOTO now reconciles closely: 222 (this pipeline, `project_state IN
      ('active','completed')`-scoped) vs his 226 (unfiltered `lead` table)** — a
      4-row gap, plausibly just the state filter. Much closer than step 2's HOTO
      figure.
    - **Order Booked does NOT reconcile: 44 (this pipeline) vs his 442 (unfiltered)
      — off by 10x.** Investigated and have a strong explanation, not yet
      confirmed with Yash: Order Booked is the *earliest* funnel milestone, and
      the monthly trend of `order_booked_at` in this pipeline's own data climbs
      steadily every month (July'26: 3,828) then falls off a cliff in Aug'26 (44)
      — because it's only 5 days into the month and most freshly-booked orders
      haven't yet matured into a `project` row with `project_state IN
      ('active','completed')` (some may have no project row yet at all). This is
      a **structural consequence of applying the same project_state filter to
      Order Booked as to the later-funnel milestones**, not a wrong field/table.
    - **Resolved 2026-08-05: Yash's explicit call — keep `project_state`
      filtering applied to Order Booked too, accept the 44 vs 442 gap for now.**
      Don't revisit without new information from him. (Since pushed, `1038eff`.)
- **Scheduled Customer App auto-pull is LIVE (2026-08-05):** `.github/workflows/
  pull_customer_app.yml` runs `scripts/pull_customer_app.py` at 9am/3pm/6pm/9pm IST
  daily, commits `data/customer_app.json` if changed. Confirmed working via a real
  run 2026-08-05 (after Yash fixed an initially-missing/misnamed repo secret —
  the script's CI error message was also made self-diagnosing for next time). If a
  local session's "CApp Data:" timestamp looks stale, that's normally just a
  `git pull` away from being current (local `Last-Modified` = on-disk mtime, not
  the original GitHub commit time) — not a sign the pipeline didn't run.
- **`Customer_App` REFERRAL sub-channel removed entirely 2026-08-05 (NOT the
  separate Metabase-sourced Customer App tabs above — different, unrelated
  thing, don't confuse the two).** Per Yash's explicit instruction, superseding
  an earlier reclassification plan (see Section 4). Applied locally to
  `Referral Dashboard.gs` (3 places: both `LEAD_DATA` CASE blocks, the lead
  query's `BQL_BASE` filter) and `index.html`/`index.preview.html`.
  **Two-step fix on the `index.html` side — the first step alone was
  incomplete, caught by Yash asking "does India Total still include
  Customer_App?":** (1) removed `'Customer_App'` from `SCS_ALL` (now 5
  entries) — but this only controls the filter dropdown/breakdown tables, NOT
  the underlying totals; (2) `ED_ALL`/`LD_ALL` themselves now exclude
  `sc==='Customer_App'` rows at ingestion (right where they're built from the
  raw JSON), which is what actually keeps them out of every India/city total,
  regardless of the BTL toggle or any other filter. Confirmed via console:
  `ED_ALL` 31,566 → 28,669 rows (exactly the prior `Customer_App` row count),
  zero remain in either array. Browser-tested across 7 tabs (incl. Digital,
  unaffected) — no lingering mentions, no console errors. [Corrected 2026-10-05:
  both follow-ups are done. The `index.html` side shipped with the Day on Day tab
  (`c52ed6b`), and the Apps Script was redeployed: `referral_effort.json` now
  carries zero `Customer_App` rows.]
  Historical `data/referral_effort.json`/`referral_leads.json` rows may still
  carry the old `Customer_App` tag until Yash redeploys the Apps Script — this
  is now harmless either way, since `ED_ALL`/`LD_ALL`'s own filter excludes
  them unconditionally regardless of what's still in the JSON.
- **4th Customer App tab, Day on Day.** [Corrected 2026-10-05: reviewed and live
  as `c52ed6b`; `index.preview.html` no longer exists.]
  - **`cappdod` → `bCAppDoD()` — "Day on Day."** One row per day of a **selected
    month** (`setCAppDoDMonth()`, trailing-12-months dropdown via `capGetMonths()`,
    defaults to the current month), with a **4-option stage picker** (Order
    Booked/HOTO/Installation/Commissioning, `setCAppDoDStage()`, defaults to
    Installation) — same 4 stages as Login Velocity's `CAPPVEL_STAGE_CFG` (widened
    2026-08-05 from an initial 3-way HOTO/Install/Comm picker after Yash asked for
    Order Booked too). Shows **both Ever Logged In and Logged In (At/After)** side
    by side (added after Yash's review — same pair as Login Velocity, for the same
    reason: "ever" alone hides pre-milestone logins). Own city multi-select filter
    (`cappdod-city`, defaults to unfiltered = India-wide, "All Cities" label per
    this dashboard's convention). Days beyond "today" in the *current* month show
    0 / "-" (no data exists yet for future dates) — a fully-elapsed past month just
    shows real data for every day. Full detail in Section 15.
  - **Verified against Yash's own reference numbers (screenshot, 2026-08-05) for
    Installation/Ever, current month:** Aug 1–4 daily figures matched exactly
    (83/42/50.6%, 83/52/62.7%, 44/25/56.8%, 102/46/45.1%). The small total-installs
    difference (315 vs his 312) is just newer data — 3 more installs landed on
    Aug 5 after his screenshot was taken, not a discrepancy. At/After, Order
    Booked/HOTO/Commissioning, and non-current months have no external reference
    yet.
  - Browser-tested: all 4 stages, month switching (confirmed a fully-elapsed past
    month like Jul'26 shows real data on every day, not zeros), city filter, and
    that month/stage selections persist independently of each other — no console
    errors.
- **Automated commits are routine.** The Apps
  Script pushes automated `data/*.json` refresh commits throughout the day (commit
  messages like "📊 Referral leads: ..."), and the Customer App auto-pull workflow
  does too ("Auto-refresh Customer App data from Metabase") — both routine, don't
  touch `index.html`/`CLAUDE.md`; a local push rejected because of either just
  needs `git pull --rebase origin main` before retrying, not a conflict investigation.
- **Two credential/data files exist locally, both gitignored, never committed:**
  - `.metabase_key/metabase_key.txt` — the Metabase API key. Read it only by having a
    script load it at runtime (see `scripts/pull_customer_app.py`) — never `Read` this
    file directly yourself, never print/echo its contents, never put it in a chat reply.
  - The monthly MOP workbooks (`*.xlsx`, gitignored): Aug'26, Sep'26 (original and
    revised `-Final`), and Oct'26 so far. Each is consumed by
    `scripts/build_mop_json.py`; nothing further to do with an old one.
- **Quick orientation for a fresh session:** read the Section 0 snapshot, then
  `git log --oneline -40 --no-merges` and skip the automated "Referral/Digital ..."
  and "Auto-refresh" commits to get the recent narrative, then check whether any
  `*.preview.html` exists before touching `index.html`. Section 15 covers the
  Customer App/Metabase branch; Sections 1-14 cover the Referral/Digital dashboard.

---

## 1. What this project is

A single-file HTML/JavaScript dashboard tracking the **Referral sales channel** funnel
performance for SolarSquare, a B2C solar company, across **40 Indian cities in 6 tiers** (as of
2026-09-22; see Section 6. `TIERS` in `index.html` is the source of truth).

- Deployed via **GitHub Pages** at `https://yashk-sse.github.io/Referral-Dashboard/`
  (not Netlify — corrected 2026-08-03; Netlify's free-tier monthly production-deploy
  limit was the reason for switching), sourced from this GitHub repo:
  `yashk-SSE/Referral-Dashboard`. No custom domain (no `CNAME` file) — default
  `github.io` URL.
- Data flow (confirmed from code, 2026-08-03): **BigQuery → Google Apps Script
  (`Referral Dashboard.gs`, v5) → JSON files pushed directly to this repo's `main` branch
  via the GitHub Git Data API** (uses a PAT stored in Apps Script Properties). This is the
  **sole authoritative pipeline.** There is no Google Sheets CSV anywhere in the current
  flow — `index.html` fetches `data/*.json` directly, nothing else.
- A second, independent pipeline (`scripts/fetch_data.py` run via
  `.github/workflows/update_data.yml` on a daily cron) used to write the *same* JSON files
  with an incompatible, simpler schema, racing the Apps Script. **Killed 2026-08-03** per
  Yash — both files deleted. Do not recreate without an explicit decision to migrate (see
  "Possible future direction" below).
- BigQuery source table: `presales-442917.leadcsv.Samagam` — confirmed, used by
  `Referral Dashboard.gs`.
- **Possible future direction for THIS (Referral) pipeline specifically (not scheduled,
  no timeline):** Yash may eventually move it back to Python/GitHub Actions. Still not
  happening — don't build toward this speculatively.
- **Metabase IS now connected (2026-08-03) — but for a separate, independent branch,
  not this pipeline.** See Section 15: a brand new "Customer App" branch sources from
  Metabase entirely independently of BigQuery/Apps Script. Don't confuse the two — the
  Referral pipeline above is untouched by this.
- **Digital channel removed 2026-11-25** (Yash: unused) - tabs, data files and
  Apps Script functions all gone. The dashboard is Referral + Customer App only.
- **Repo bloat from daily full-JSON commits — suggested long-term fix (not urgent,
  not implemented):** the Apps Script pushes full rewrites of `data/*.json` (tens of MB)
  to git on every run, so repo history grows every day forever. The Digital JSONs
  are gone (2026-11-25) and `referral_leads.json` is now a rolling ~10-month window,
  but every push still adds a full copy of each file to history.
  Git LFS doesn't really solve this — the files change daily so there's no dedup benefit.
  The clean long-term fix is to **stop storing this data in git at all**: have the Apps
  Script (or its Python/Actions successor) write the JSON to a small storage layer
  outside git — a Cloud Storage bucket, a lightweight API, or eventually just point
  Metabase straight at BigQuery — and have `index.html` fetch from that URL at runtime
  instead of from a git-tracked file. This is also the natural convergence point with
  the Metabase idea above: a real BI/serving layer removes the need for static
  JSON-in-git entirely. Flagging for whenever this becomes a real problem, not now.

### Known local files — re-checked 2026-10-05

| Name | Type | Confirmed role |
|---|---|---|
| `.github/workflows/test.yml` | workflow | Trivial — `echo` on manual dispatch only. Not a real test/CI gate. |
| `.github/workflows/pull_customer_app.yml` | workflow | Customer App auto-pull from Metabase, 4x/day IST (Section 15). |
| `.github/workflows/update_data.yml` | — | **Deleted** (was the killed Python pipeline's trigger). |
| `data/` | folder, ~57 MB | 5 JSON files. **Apps Script (BigQuery):** `referral_effort.json`, `referral_leads.json` (rolling ~10-month window). **`build_mop_json.py`:** `referral_mop.json` (current month) + `referral_mop_history.json` (every month since Jul'26). **`pull_customer_app.py`:** `customer_app.json`. |
| `scripts/` | folder | `build_mop_json.py` (monthly MOP workbook to JSON), `backfill_mop_history.py` (one-off seed of the history file from git), `pull_customer_app.py` + `customer_app_query.sql` (Customer App pipeline). `hoto_lead_list.sql` is an untracked ad-hoc query. The old `fetch_data.py` was deleted with the killed pipeline. |
| `index.html` | ~790 KB | The dashboard. ~9,330 lines, single file, everything inline. Referral and Customer App channels (Digital removed 2026-11-25). |
| `signals.preview.html` | ~90 KB, gitignored | The Signals page, work in progress (Section 0a, 2026-09-08). Becomes `signals.html` once Yash approves it. |
| `preview-local.bat` | script | Local server on 8743, opening `index.preview.html` (or `index.html`). Calls a bare `python`, which works from Yash's shell but not from Claude's. |
| `README.md` | — | Was outdated 1-line stub; now kept in sync with this file (see Section 12). |
| `Referral Dashboard.gs` | ~32 KB | Apps Script v5. Queries BigQuery for the Referral channel (effort + lead-level; Digital removed 2026-11-25), mails a daily status summary and retries failed steps once (2026-11-29), pushes each JSON straight to `main` via GitHub's API. This is the live, authoritative pipeline. **Was never committed to git before 2026-08-03** (existed only in the Apps Script editor / this local copy) — now tracked in the repo so the pipeline source has version history. |
| `referral-dashboard` | 1 byte, no extension | Confirmed: a single newline, no content, no function. Not a config or script. Yash's call (2026-08-03): leave it as-is, no action needed. |

**Note on Section 7 below:** the "Raw_Data_Effort" / "Raw_Lead_Data_updated" Google Sheets
tabs described there are **not used anywhere in the current pipeline** — no Google Sheets
fetch exists in `index.html` or either script. That section likely describes an earlier
architecture (or the original design behind the BigQuery query logic) that's since been
superseded by direct BigQuery → JSON. Column-level definitions in Section 7 still roughly
map to what the JSON files carry, but treat the "two Sheets tabs are the source of truth"
framing as stale until confirmed otherwise.

---

## 2. Business context — SolarSquare's sales channels

SolarSquare sells rooftop solar via six lead-generation channels:

1. **Digital**
2. **Referral** ← this dashboard's entire scope
3. **Solarpro** — channel partners, commission-based model
4. **BTL Activity**
5. **IVR**
6. **Others**

**Why Referral is prioritized:** most effective and economic channel, highest-intent
leads, highest conversion, and the channel that builds the most brand trust. It is meant
to be the top priority channel for every LRM and SC.

**FY27 target:** Referral channel is targeting **40,000 HOTOs** for FY27 (Apr 2026 –
Mar 2027). Every relevant view should show a running counter of YTD HOTOs achieved
against this 40,000 target, not just monthly MOP attainment.

---

## 3. The sales funnel

```
Lead → BQL → MS → MD → Order Booked → HOTO
```

| Stage | Meaning |
|---|---|
| **BQL** (Bill Qualified Lead) | Lead whose electricity bill has been qualified against threshold — ready to move forward |
| **MS** (Meeting Scheduled) | BQL for whom a physical meeting has been scheduled |
| **MD** (Meeting Done) | Scheduled meeting that has actually taken place at the customer's home |
| **Order Booked** | Customer has paid an advance amount after the meeting |
| **HOTO** (Handover-Takeover) | Final stage — Sales hands the customer over to Ops |

At each stage there are two outcomes (progress / no-progress), with the no-progress
side carrying various dispositions (Lost, Not Interested, Not Qualified, Not Connected,
Meeting Postponed, Meeting Rescheduled, Future Interest, Future Followup, Later
Interest, etc.). Orders can also be **cancelled after booking**.

**Known seasonality/lag:** there is always a gap between Order Booked and HOTO within
a given month, and both Order and HOTO trend very high in volume at month-end — treat
Order→HOTO timing as a structural lag, not an anomaly, when doing month-end analysis.

### Ownership handoff

- **LRM (Lead Relationship Manager)** owns the lead from BQL through **MD**. LRM does
  the first customer interaction and sets up the physical meeting (BQL→MS transition).
- **SC (Solar Consultant)** owns the lead from **MD onward** through Order and HOTO. SC
  conducts the physical home meeting.
- Reporting/ownership attribution for stage metrics: **LRM = BQL→MD, SC = MD→HOTO.**

---

## 4. Referral sub-channels (now 5 — `Customer_App` removed entirely 2026-08-05)

| Sub-channel | Source |
|---|---|
| **Sales** | Leads generated by the Sales team |
| **Online** | Leads generated organically via WhatsApp / online channels |
| **BTL** | Leads generated by BTL teams via on-ground activities |
| **Ops / AMC** | Leads generated by Ops/AMC ground staff |
| **Referral_Others** | Other sources — HO team, self-employees, etc. |

**⚠️ History — read this before touching sub-channel logic again, the plan changed
mid-stream:** On 2026-08-03 a reclassification was planned (see old text, preserved
below) — remove the *current*, wrong `Customer_App` attribution but add back a
*correctly*-attributed `Customer_App`, carved out of `Online`. **That plan was
superseded 2026-08-05 by Yash's explicit, different instruction: remove
`Customer_App` entirely, don't pick it up from BigQuery at all, no mention of it
anywhere in the Referral flow.** This is a real removal now, not a reclassification
— don't reintroduce a `Customer_App` sub-channel without a fresh, explicit ask from
Yash, since the plan has already flipped once. Implemented 2026-08-05:
- **`Referral Dashboard.gs`** (local tracked copy in this repo) — removed
  `Source_Class LIKE '%Customer App%'` from all three places it appeared: the
  `Source_Class_final` CASE (both the effort-query and lead-query `LEAD_DATA` CTEs,
  ~2 occurrences each) which used to fold these rows into `'Referral'`; the
  `Source_Sub_Class_final` CASE which used to tag them `'Customer_App'`; and the
  lead-query's `BQL_BASE` CTE `WHERE` filter which used to pull these rows into the
  Referral base query at all. Now `Source_Class LIKE '%Customer App%'` rows fall to
  `Source_Class_final = 'Others'` and are excluded from the Referral pipeline
  entirely (not reclassified into any other Referral sub-channel).
  **⚠️ Editing this tracked `.gs` file does NOT change the live running Apps
  Script** — Yash still needs to copy the updated code into the actual Google Apps
  Script editor and save/redeploy it himself before this takes effect on real data.
  Until he does, live pulls will keep tagging Customer App-sourced leads as before.
- **`index.html`/`index.preview.html`** — removed `'Customer_App'` from `SCS_ALL`
  (now `['Sales','Online','BTL','Ops / AMC','Referral_Others']`, 5 entries).
  **This alone was NOT sufficient** — `SCS_ALL` only drives the sub-channel
  *filter dropdown* and breakdown-table iteration; it does not gate what counts
  toward India/city totals. `ED`/`LD` (used by every aggregate, including
  Executive Summary and India Summary's totals) are derived from `ED_ALL`/`LD_ALL`
  filtered *only* by the BTL toggle — so `Customer_App` rows already sitting in
  `data/referral_effort.json`/`referral_leads.json` were still silently flowing
  into every India/city total even after the dropdown fix, with no visible
  "Customer_App" row anywhere to reveal it. **Caught by Yash asking "does India
  Total still include Customer_App?" (2026-08-05) — confirmed yes, then fixed
  properly:** `ED_ALL`/`LD_ALL` themselves now drop `sc==='Customer_App'` rows at
  the point they're built from the raw JSON (`.filter(r=>...&&r.sc!=='Customer_App')`
  on both), so these rows can never enter any in-memory dataset the dashboard
  computes from, regardless of the BTL toggle or any other filter state — a hard,
  unconditional exclusion, not just a hidden-from-the-dropdown one. Confirmed via
  console: `ED_ALL` dropped from 31,566 to 28,669 rows (exactly the 2,897
  `Customer_App` rows previously in the data), zero `Customer_App` rows remain in
  either array, and all of Executive Summary/India Summary/Sub-Channel/Funnel/BQL
  Quality/Insights render with no lingering text and no console errors.
  **Lesson for next time a sub-channel (or similar dimension) needs removing:**
  filtering the constant array that drives dropdowns/breakdowns is not enough —
  check whether totals are computed from the *filtered* variable (`ED`/`LD`) or
  the *raw* one (`ED_ALL`/`LD_ALL`), and exclude at the raw-ingestion point if the
  goal is a true, complete removal.
- **Historical data note:** existing rows already in `data/referral_effort.json`/
  `referral_leads.json` may still carry the old `Customer_App` sub-channel tag
  until Yash redeploys the Apps Script — per the script's own changelog comment,
  every run does a full-history rewrite of these files (not an incremental
  append), so the next live run after redeployment will naturally regenerate
  fully-correct data. The `index.html` side's `ED_ALL`/`LD_ALL` filter above makes
  this a non-issue either way — even if stale `Customer_App` rows linger in the
  JSON files, the dashboard now excludes them unconditionally on load.
- `referral_mop.json` was never touched — no Sub-Channel MOP targets exist yet
  (Section 13), so there was nothing there to update.

**Original 2026-08-03 reclassification plan (superseded, kept for history only —
do not act on this without a fresh explicit ask):** the idea was to keep a
`Customer_App` sub-channel but carve it correctly out of `Online` (bifurcating
`Online` into two pieces), rather than removing it. Never implemented — the
2026-08-05 instruction above replaced this plan before any of it was built.

---

## 5. Terminology glossary (precision matters — these drive the calc logic)

| Term | Definition |
|---|---|
| **MOP** | Monthly Operating Plan — target set at month start, tracked vs actual MTD. Targets exist for BQL, MS, MD, Order, HOTO — at both **India** and **city** level. |
| **AOP** | Annual Operating Plan, broken down as a MoM plan. |
| **MoM** | Month-on-Month performance. |
| **WoW** | Week-on-Week performance. |
| **DoD** | Day-on-Day performance. |
| **M0 / Cohort view** | Same-month cohort: BQL generated in month X, and only the MS/MD/Order/HOTO that happened to **that same cohort of leads**, counted within month X. |
| **Effort** | BQL of month X, but MS/MD/Order/HOTO counts include **all actions taken in month X regardless of which month the underlying lead was created**. |
| **MTD view** | A day-X cutoff comparison across the last 5–6 months (i.e., performance of every month "as of the Xth"). Applies to both M0 and Effort views. |

### The four funnel-attribution variants (all four must exist as separate views)

1. **Effort Funnel** — BQL = current month. MS/MD/Order = **whole month**, any lead
   creation date. Compared over last 6 months (full-month vs full-month).
2. **Effort MTD Funnel** — same as above but MS/MD/Order truncated to **yesterday's
   date** of the current month; compared against the same day-cutoff in each of the
   last 6 months.
3. **M0 Funnel** — BQL = current month. MS/MD/Order = **whole month**, but **only for
   leads created in that same month** (cohort). Compared over last 6 months.
4. **M0 MTD Funnel** — same as M0 but truncated to **yesterday's date**; compared
   against the same day-cutoff in each of the last 6 months.

**Precision rule (from prior sessions — please reconfirm still accurate):** "Full
Month" = leads created 1st–last day with actions completing in that same full month;
for the *current, incomplete* month, Full Month collapses to MTD. MS→MD and MD→Order
cohort tables should only include leads whose *prior* stage also completed in the same
calendar month as creation.

**⚠️ Open ambiguity to confirm with Yash, not silently resolve:** the M0 MTD
description in this handoff also mentions comparing a day-X cut of the current month
against *both* a day-X cut **and** a full-month (through 30th/31st) figure for prior
months. It's unclear whether that's intentional (showing prior months' trajectory
alongside the same-day comparison) or a wording slip. Confirm before building/changing
any M0 MTD logic.

---

## 6. Cities & tiers

**Code is the source of truth.** The `TIERS` constant in `index.html` is the real,
current list — **40 cities across 6 tiers** as of the 2026-09-22 reorganisation
(was 37 across 5; the earlier "32-city" note in this section was itself stale for
three weeks, having missed the 2026-09-03 additions — re-check the constant, don't
trust a remembered count):

- **Focus (3):** Nagpur, Lucknow, Pune
- **Big (7):** Indore, Jabalpur, Chennai, Bhopal, Delhi, Nashik, Kanpur
- **Mid (9):** Gwalior, Aurangabad, Hyderabad, Bangalore, Amravati, Jaipur, Ahmedabad, Kolhapur, Varanasi
- **Small (4):** Gurgaon, Noida, Ghaziabad, Faridabad
- **New (4):** Agra, Coimbatore, Jalgaon, Solapur ← **new tier, created 2026-09-22**
- **Expansion (13):** Meerut, Bareilly, Vijayawada, Kota, Raipur, Jodhpur, Salem,
  Visakhapatnam, Erode, Guntur, Trichy, Madurai, Prayagraj

**⚠️ `Guntur` is carried ahead of launch and has NO data in any dataset** (Yash
confirmed 2026-09-22 it is not launched yet). It renders an all-zero city row, and
**that is correct — not a pipeline bug, and not a reason to remove it.** `Madurai`
is effectively in the same position today (0 BQL). Expect both to start carrying
volume without any code change; `CITIES`/`TIERS` already have them.

**`Ahilyanagar` was removed entirely 2026-09-22** (Yash). See Section 0 for the
consequence — its rows still reach India totals, they just have no city row.

**Known, expected gap — not a bug:** `referral_mop.json` does not carry every city
above; it has 28 rows (India + 27 cities). Per Yash this is expected — MOP is not
created for every Expansion city every month. `hasMop(city)`/`hasMopV(city)` already
gate these out of MOP-target tables (a city appears only once `referral_mop.json` has
a nonzero entry for it), so a missing MOP row is not a data bug. **All 4 New-tier
cities have MOP; none of the 13 Expansion cities does.**

**Known naming fix:** "Bengaluru" is remapped to "Bangalore" in `index.html` to match
MOP sheet keys — confirmed present and working (`cityFix()` / inline check on load).

**Sort convention:** Tier order first — Focus → Big → Mid → Small → **New** →
Expansion — then worst metric drop within tier. **⚠️ The tier-order map
`{Focus:0,Big:1,Mid:2,Small:3,New:4,Exp:5}` is duplicated in 13 places in
`index.html`** (plus `lmpCities()`'s spaced variant) rather than declared once —
if a tier is ever added again, grep `Focus:0` and change every hit, and remember the
unknown-tier fallback (`??6`) has to stay above the largest tier index.

---

## 7. Data sources — two Google Sheets tabs, used for different things

### `Raw_Data_Effort` (18 columns, date-wise action rows)
Source of truth for **MOP-vs-actual tracking** and the **Effort funnel** / MoM.

| Col | Field |
|---|---|
| A | Action date |
| B | Day |
| C | Month |
| D | Year |
| E | City (aka "Cluster") |
| F | Sub-Channel |
| K | BQL count on that date/city/sub-channel |
| O | MS count |
| P | MD count |
| Q | Order Booked count |
| R | HOTO count |

### `Raw_Lead_Data_updated` (lead-level, one row per lead)
Source of truth for **M0 cohort analysis, Stage Aging, and Velocity analysis**.

| Col | Field |
|---|---|
| A | Lead ID |
| B | City |
| D | Sub-Channel |
| I | SC App Stage (disposition) |
| L | Creation date |
| T | Meeting Scheduled timestamp |
| U | Meeting Done timestamp |
| V | Order Booked timestamp |
| W | HOTO Done timestamp |

### MOP numbers
Delivered as a **separate table** — targets for BQL, MS, MD, Order/HOTO at India and
city level. (Format to be confirmed on inspection — do not assume prior session's MOP
JSON schema still applies without checking.)

---

## 8. Critical calculation rules — do not deviate without asking

1. **Order now has its own explicit MOP target — do not proxy it off HOTO.**
   `referral_mop.json` carries a real `ORDER` field per city, and `index.html` compares
   actual Order MTD directly against `mFull.ORDER` (its own comment: *"Order — now uses
   its own explicit MOP target instead of the HOTO MOP as a proxy"*). HOTO MTD is
   compared against its own HOTO target, separately. **This supersedes the old
   HOTO-as-Order-proxy rule** — confirmed by Yash 2026-08-03, match what the code does.
2. **MD→Order% is the primary/standard lower-funnel metric.** MD→HOTO% is still shown
   throughout as a secondary reference figure (explicitly labeled "(ref)" in the Funnel
   Impact Analysis section) — it hasn't been removed, just demoted. Lead with MD→Order%
   in any new analysis; MD→HOTO% can appear alongside for context.
3. **Always show a running counter against the 40,000 HOTO FY27 target**, alongside
   whatever MOP/MTD view is on screen. Confirmed implemented (`FY_T = 40000`,
   `C.ytdHoto`, the `fy-mini`/`FY27 HOTO Tracker` UI).
4. Section 7's Google Sheets tabs are not part of the live pipeline (see Section 1) —
   in practice this rule now means: `data/referral_effort.json` → MOP comparisons +
   Effort funnel; `data/referral_leads.json` → M0, Stage Aging, Velocity. Same
   separation of concerns as before, just via JSON files instead of Sheets tabs.

---

## 9. Required report structure

- **Executive Summary** — 4–5 top-level callouts only, India-wide.
- **India Summary** — MOP vs MTD Actuals for BQL/MS/MD/Order/HOTO at India level, plus
  the FY27 40K-HOTO counter.
- **City Summary** — per-city MOP vs MTD actual, and vs LMTD (last month till date);
  tier-sorted per Section 6's convention; surplus/deficit flagged **red (>20% deficit)
  / green (surplus) only, no amber** (existing convention, confirm still wanted).
- **Sub-Channel Summary** — composition and performance by the 5 sub-channels (Section 4), with
  city × sub-channel cross-tab.
- **Funnel Movement** — all 4 variants from Section 5 (Effort, Effort MTD, M0, M0 MTD),
  each covering BQL→MS, MS→MD, MD→Order, trended over last 6 months, city + sub-channel
  drill-down, with call-outs on which sub-channel/city is driving any drop.
- **Velocity** — P90/P75 days taken for BQL→MS, MS→MD, MD→Order, per city and
  sub-channel, trended over last 6 months.
- **Composition** — BQL/MS/MD/Order/HOTO composition by sub-channel, India and city
  level, trend direction, and a specific flag pattern: *sub-channel has high BQL
  composition but disproportionately low Order contribution* → indicates weak funnel
  movement for that sub-channel in that city.
- **Action Recommended** tab.
- **Insights** tab.
- **Filters** — at minimum: tier, city, sub-channel, month/date range, and (per
  existing dashboard) an Old/New BQL metric toggle.

### The analysis "story" this dashboard should tell

1. Start from current-month BQL/MS/MD/Order/HOTO vs MOP and vs LMTD.
2. Identify which cities are hitting target vs lagging target vs lagging even LMTD.
3. For lagging cities/metrics, drill to L2: which sub-channel is driving the gap, and
   is it an Effort-level or M0-level funnel movement problem?
4. If BQL is elevated somewhere — which city, which sub-channel?
5. If MD dropped — which city, which sub-channel, and is it a funnel-conversion issue
   or a volume issue?
6. If Orders are de-growing — which city is contributing the largest order loss, and
   which sub-channel within that city?
7. Every insight should be broken out at India → City → Sub-channel level.

---

## 10. Implementation details — CONFIRMED against code, 2026-08-03

Code is the final source of truth (Yash's standing instruction). Everything below has
been verified directly in `index.html` / `Referral Dashboard.gs`, not just recalled:

- `REFERRAL_TABS` in `index.html` lists 17 tabs: `exec, mop, india, city, sc, funnel,
  m0funnel, bqlq, vel, wow, ins, act, dod, dodfunnel, cohort, citymom, citydeep`.
  **Two more Referral tabs are reachable from the sidebar but deliberately left out
  of that list** so Timeframe mode skips them: `avm` (Actuals vs MOP, 2026-08-19) and
  `lmp` (Last Month Performance, 2026-09-03). The channel switcher (`Referral /
  Customer App`; Digital and Ref vs Digital removed 2026-11-25) isn't itself a
  tab. (Re-checked 2026-11-25.) `aging` (Stage Aging) exists in the code's internal `allTabs`
  list but is **not** in `REFERRAL_TABS` — see Section 13, it's built but unreachable.
- Helper functions `pN`, `f`, `getBQL()`, `getMS()`, `getMD()`, `METRIC_SEL` — **confirmed
  present and working exactly as described**: `METRIC_SEL = {bql, ms, md}` routes the
  Old/New BQL and First/Total MS/MD definitions everywhere via those three getters.
- `setMetricDef()` — **confirmed**: calls `precompute()` then clears `rendered = {}`
  then `sw(curTab)`, in that exact order.
- "Funnel Impact Analysis" with a "Cascade using" current/compared-month switcher —
  **confirmed present**, quantifies Order-unit impact of rate changes per stage.
- BQL Quality 6-segment cohort (Core/BQL_Old + 5 incremental groups) — **confirmed**,
  `BQL_SEGMENTS` constant matches exactly.
- Apps Script rolling-window/OOM-fix details (6-month window, `rows = null` after
  mapping) — not re-verified line-by-line this session; the `.gs` file's own v5
  changelog comment describes a different, more recent change (BQL_BASE widened to
  BQL_New definition, full-history backfill on every run since `pushToGitHub` overwrites
  wholesale) — treat that changelog comment at the top of `Referral Dashboard.gs` as the
  current authority on what the script does, not this bullet.
- **MOP Planner** and **Referral Lead Scoring** (`Campaign Cleaned × 0.423 + Pincode
  Density × 0.577`) — confirmed **not present in this repo** (no matches in
  `index.html`). Consistent with these being separate standalone tools, as previously
  understood. Still nothing to reconcile here.

---

## 11. Styling & formatting conventions (confirm still wanted, don't silently change)

- Minimal, professional grey/black styling — no colorful section headers.
- Surplus/deficit shown as simple **green/red only** — no amber.
- **1-decimal precision** on all percentages.
- Explicit "LMTD" comparison labels everywhere a comparison is shown.
- **pp (percentage point) deltas** shown inline, not as separate columns.
- **ASCII only** inside `<script>` blocks — non-ASCII characters (emoji, smart quotes,
  etc.) have previously caused silent JS syntax errors. Use string concatenation
  instead of deeply nested template literals if unsure.

---

## 12. How Yash wants to collaborate

- Direct, high-urgency communication style; all-caps sometimes used for emphasis or
  escalation — not a sign of frustration with you, just his style.
- **Strong preference: do not assume — ask when something is unclear.** Flag issues
  explicitly rather than silently resolving them. This file already models that
  (see the flagged discrepancy in Section 6, and the open ambiguity in Section 5).
- Prefers fast, working file output over long explanations.
- Will typically upload files directly rather than describing issues verbally, and
  share screenshots for visual bugs.
- **Standing instruction (2026-08-03): keep `README.md` and `CLAUDE.md` updated as a
  regular habit, proactively, whenever project context changes** — new decisions,
  resolved discrepancies, pipeline changes, schema changes, etc. Don't wait to be asked.
  Update these two files as part of finishing any task that changes what they describe,
  not just when explicitly told to.
- **Code is the final source of truth** for how the dashboard actually behaves — when
  code and docs disagree, fix the docs to match the code, don't silently trust either
  without checking, and say so when you make the correction.
- **Local-preview-before-push workflow (standing habit, 2026-08-03):** when making
  changes to `index.html` (or any other dashboard file), don't edit it in place. Instead
  edit a gitignored copy (`index.preview.html` — see `.gitignore`), leave the real,
  committed `index.html` untouched, and tell Yash to open the preview copy locally to
  review. Only after he approves: copy the preview over the real file, then
  `git add`/commit, and hold off on `git push` until he separately says go (per Section
  14/first-push precedent — pushing is still a distinct confirmation, reviewing the
  preview isn't the same as approving the push).
  **Important:** opening the file directly (double-click, `file://`) makes
  `fetchJSON()` fall back to fetching data from the live GitHub Pages site instead of
  local files — confirmed 2026-08-03 after this caused a real, confusing bug (stale
  MOP data with a missing field showing as 0 in a local review). `fetchJSON` now tries
  the local `data/` folder first and only falls back to production if that fetch
  throws, but Yash still needs to open the file through a local server for that local-first
  path to actually run — use `preview-local.bat` (double-click) for this, which starts
  a server on `http://localhost:8743` and opens `index.preview.html` (falling back to
  `index.html` if no preview copy exists).
  **As of 2026-09-02 this fallback is no longer silent** — it renders a prominent
  amber banner naming the files that fell back and, on `file://`, telling you to use
  `preview-local.bat` instead (see Section 0). It had already cost a review cycle
  twice by then, both times presenting as "the MOP numbers look like last month's".
  **If a reviewer ever reports stale numbers in a local preview, check for that
  banner first** — and check whether they opened the file by double-clicking —
  before re-investigating the data pipeline.

---

## 13. Open / pending items

- ~~MOP data structure expansion: explicit Order stage~~ — **done.** `referral_mop.json`
  has an explicit `ORDER` field per city, consumed directly (Section 8, rule 1).
  **Sub-Channel MOP — now largely DONE as of 2026-09-02**, at the *group* level
  (Sales / Non-Sales / BTL) rather than per individual sub-channel: the Sep'26
  workbook supplies all 5 metrics for each group at India **and** city level, and
  the tab-local MOP variant selector consumes them on the 4 MOP-target tabs (see
  Section 0). Still **not** available per individual sub-channel (no separate
  `Online` vs `Ops / AMC` vs `Referral_Others` targets — the workbook only splits
  them as one "Non Sales" column), and still not on the ~14 out-of-scope tabs.
  **Still pending:** Funnel MOP (% targets) as an independent input — though note
  the `avm` tab and City Summary's BQL→MD% / MD→Ord% columns already *derive*
  implied target rates from the MOP volumes, which may make an explicit % target
  input unnecessary; worth re-asking before building it.
- Open question (still unresolved): should Funnel MOP target percentages be
  independently entered, or derived by formula from City MOP volumes? Ask before
  implementing either.
- **Stage Aging — precise current state confirmed 2026-08-03:** fully built, not
  reachable. `bAging()`, the `C.aging` computation (BQL→MS / MS→MD / MD→Order stuck-lead
  buckets), and a `<div id="p-aging">` panel all exist and render correctly. But no nav
  button anywhere calls `sw('aging', ...)` — `'aging'` is in the internal `allTabs` list
  but missing from `REFERRAL_TABS` (the list that actually drives the sidebar). **Pending
  decision from Yash:** add a nav entry to surface it, or is it deliberately hidden for
  now? Not touched yet.
- Lead scoring implementation format (how it plugs into the main dashboard) —
  undecided, and the tool itself isn't in this repo (see Section 10).
- ~~Reclassify `Customer_App` sub-channel~~ — **superseded 2026-08-05**: removed
  entirely instead, and live (Section 4).
- Possible future pipeline migration to Python/GitHub Actions + Metabase — see
  Section 1. Not scheduled, no timeline, don't build toward it yet.
- **Nov'26 MOP workbook: suspect rows, loaded verbatim, flagged 2026-11-17.**
  Chennai Sales `MS=56` vs `MD=68` and Chennai BTL `MS=74` vs `MD=76`; Non-Sales
  HOTO exceeds Order by 1 in Nashik, Jaipur and Bangalore. Rebuild if Yash sends a
  corrected file.
- **Oct'26 MOP (now a closed month in LMP)** still carries Bhopal Sales `MS=98` vs
  `MD=125` and Varanasi BTL `ORDER=0` vs `HOTO=5` (the latter shows as an
  "Unattributed" remainder in Oct's bridge). Only fixable by re-running the script
  on a corrected Oct workbook with `--month 2026-10`.
- **Signals page** (`signals.preview.html`): Steps 0-4 built, awaiting Yash's
  review. Step 5 (lifecycle, suppression, sharing) and Step 6 (loss-rate signals)
  not started. Open question: New-tier cities now fall inside its scope gate.
- **Page load:** much smaller since 2026-11-25 (~55 MB, Digital gone), but
  `init()` still fetches files with sequential `await`s. Remaining fix:
  `Promise.all`, plus lazy-loading `customer_app` by channel and `referral_leads`
  by tab. Scoped 2026-09-08, not done.
- **Unmapped city values:** `Inactive`, `Surat`, `Ajmer` need a decision from Yash
  (Section 0a, 2026-09-03). **`Ahilyanagar`** is a display-only removal; a hard
  exclusion from India totals only if Yash asks (Section 0a, 2026-09-22).
- **Unassigned leads:** 125 India `bms` leads with no LRM email (Section 0a,
  2026-09-08). Raise with Yash.
- **BigQuery -> `samagam_mv` migration** (Section 0a, 2026-11-18): blocked on blank
  source attribution in the MV (Dec'25-Feb'26 mostly lost) and the missing
  `Exception` column - both need the MV's owner. Then decide: which view, which
  LRM/SC email column, and the pipeline home (GitHub Actions).

---

## 14. First-session checklist for Claude Code

Do this **before** making any code changes:

1. Confirm this folder is a real `git` clone of `yashk-SSE/Referral-Dashboard` (not a
   manual copy) — run `git status` / `git remote -v`.
2. Open and actually read: `index` (likely `index.html`), `Referral Dashboard.gs`,
   everything in `scripts/` and `data/`, and whatever `referral-dashboard` (no
   extension) turns out to be. Report what each one actually does.
3. Explicitly disregard `README.md` as a source of truth — but flag anything in it
   that's worth salvaging or that contradicts this file.
4. Cross-check Section 6 (city/tier list), Section 10 (implementation details), and
   Section 13 (open items) against what you actually find in the code. Report
   discrepancies — don't silently trust either source.
5. Do not make changes yet. Summarize current state first and wait for direction.

---

## 15. Customer App branch (started 2026-08-03, all 4 tabs live)

A separate branch of this dashboard, tracking Customer App logins against 5
lifecycle milestones. Not a Referral-channel feature: it has its own entry in the
channel switcher alongside Referral. [Corrected
2026-10-05: the phase notes below say "built in `index.preview.html`, not yet
merged". All of it has since shipped: Overview + MoM Trend `7d1b610`, Login
Velocity `e651ef4`, Day on Day `c52ed6b`.] Sourced from **Metabase**, not BigQuery — an entirely
independent pipeline from everything else in this file.

### Data source
- Metabase instance: `https://metabase-lighthouse.solarsquare.in/`, database id `2`
  ("SolarSquare", Postgres). Read-only API key access — **no write/create permission
  in Metabase**; any new saved Question must be guided for Yash to create himself,
  never created by Claude directly.
- API key lives in `.metabase_key/metabase_key.txt` (gitignored, never committed,
  never printed/read directly into a chat transcript — scripts read it from disk at
  runtime only).
- **Metabase's `/api/dataset` silently caps results at ~2,000 rows** even for a plain
  unaggregated `SELECT` — confirmed 2026-08. **Two different fixes across two
  incidents, don't confuse them:**
  1. Originally (2026-08-03), passing `"constraints": {"max-results": 1000000,
     "max-results-bare-rows": 1000000}` in the query payload worked around it.
  2. **Metabase silently stopped honoring that override sometime around
     2026-08-18** — the cap came back with no error/warning, undercounting the
     Customer App pipeline by ~97% for ~1 day before Yash caught it via an
     obviously-wrong Login Velocity number. **Current fix (2026-08-19,
     confirmed working): use the CSV export endpoint (`/api/dataset/csv`)
     instead of the JSON one — it returns the full, uncapped result set with no
     constraints override needed at all**, and is what Metabase's own "Download
     results" button hits. Baked into `scripts/pull_customer_app.py`'s
     `run_metabase_query()` — if row counts ever look wrong again, re-run the
     diagnostic in that function's own comment before assuming anything else
     changed (don't just re-add the old constraints-override fix, it's proven
     not to be durable).

### Phone masking — broke the pipeline for 6.5 days (2026-08-27 → 2026-09-03)

Metabase rolled out PII masking on phone columns in **two stages**, and the gap
between them silently zeroed out every Customer App number:

1. **2026-08-27, 19:55–22:30 UTC** — `otps.mobile` (and `loginotps.mobile`)
   started returning 64-char lowercase hex (SHA-256-shaped) for **every** row,
   including all history back to 2025-03-26 (these are VIEWs, so it's applied at
   read time). `customer.phone` was left plaintext, so `o.mobile = c.phone`
   matched nothing, `first_login_at` came back NULL for all ~61k projects, and
   all four Customer App tabs showed zero logins. **No error was raised** — the
   query kept returning HTTP 200 and a valid JSON file kept getting committed.
2. **2026-09-03, 08:11–13:47 UTC** — `customer.phone` was masked too, with the
   **same salt**, which restored the join with no code change. Verified against
   an independent `customer._id = otps."userId"` join: 0 SSEID disagreements,
   0 rows resolved by userId but not by phone, no row fan-out.

Notes for the next time this moves:
- The hash is deterministic and consistent across masked objects, but **salted** —
  plain `sha256(phone)` and the `91`/`+91`/`0`-prefixed variants all give 0
  matches, so it can't be recomputed from any plaintext phone.
- **Fallback join if a phone join ever breaks again:** `customer._id =
  otps."userId"`. Resolves ~78% of login rows (87–92% in recent months) and is a
  strict subset of the phone join — 649 fewer projects, so it's the fallback,
  not the default.
- Only 3 saved cards touch `otps`/`loginotps` — 1182 (CApp Login Report), 2688
  (Order Booke CApp Logins), 4551 (CAPP LOGIN TIMESTAMPS) — plus this repo's
  `scripts/customer_app_query.sql`. All four use `o.mobile = c.phone`.
- **Diagnostic:** check the masking state of *both* sides before touching any
  SQL — `phone ~ '^[0-9a-f]{64}$'` on `customer.phone` and `otps.mobile`. If only
  one side is hashed, that's the bug; the fix belongs with whoever owns the
  masking policy, not in this query.

### The integrity guard in `pull_customer_app.py` (added 2026-09-04)

Both failures this pipeline has hit — the 2026-08-18 2,000-row cap and the
masking break above — were **silent**, and both were caught only by Yash
eyeballing an obviously-wrong number days later. `check_before_write()` now runs
immediately before the file write and **aborts without overwriting**
`data/customer_app.json` if the pull returns zero rows, zero logins, or a >20%
drop in either project count or login count versus the previous file. The step
exits non-zero, so the workflow's commit step never runs and the dashboard keeps
serving the last known-good pull instead of zeros.

Set `ALLOW_DATA_DROP=1` to push a drop through when it's genuinely expected
(e.g. a deliberate change to the `project_state` filter). **Don't just re-run and
hope** when it fires — diagnose first, that's the whole point of it.

### Business logic (confirmed with Yash, 2026-08)
- **Login definition:** `otps` table, `"isVerified" = 'True'` AND `source IN
  ('CONSUMER', 'CUSTOMER_JOURNEY_TRACKER')`. **Not** `consumer_analytics` /
  `capp_login_successful` (an earlier, wrong guess — that table tracks Customer App
  UI events generally, but Yash's own established query uses `otps`).
- **Attribution chain:** `otps.mobile → customer.phone → customer.projects →
  customer_projects (index_=0) → projects_sseid → project.sseid`.
- **Milestone dates + city (current, as of the 2026-08-05 field correction —
  full history in Section 0 and the SQL file's own comments, don't re-litigate
  without new evidence from Yash):**
  - Order Booked = `lead.order_closure_datetime` (changed 2026-08-05, was
    `project.order_closure_datetime`)
  - HOTO = `lead.cx_approval_timestamp` (changed 2026-08-05, was
    `project.sales_handover_datetime`, which itself had replaced
    `project.cx_approval_timestamp` on 2026-08-04 — three different sourcings
    across two changes, see Section 0 for the full blow-by-blow)
  - Installation = `usertasks` task-`039A` completion timestamp (changed
    2026-08-04, was `project.installation_date`)
  - Commissioning = `project.commissioning_date` (never changed)
  - City = `project.site_address_cluster`
  - Lead ID = `project.lead_id`; **as of 2026-08-05 a `lead` join IS needed**
    (`LEFT JOIN lead l ON l.lead_id = p.lead_id`) for HOTO/Order Booked — this
    reverses the earlier "no lead join needed" note, which was accurate through
    2026-08-04 but is now stale.
- **2026-08-04 correction (superseded 2026-08-05 for HOTO, see below):** HOTO and
  Installation were switched to match Yash's Metabase question 1466 ("OMS Plants")
  after a numbers-don't-match-up check found card 1466 used different columns than
  this pipeline did. Installation → `usertasks` task-`039A` (kept, still current) —
  reconciled exactly against Yash's July'26 figure (3,581). HOTO →
  `p.sales_handover_datetime` — did NOT reconcile (3,949 vs his ~4,476), accepted
  as a working figure at the time, then superseded the next day (see below).
- **2026-08-05 correction (current):** Yash gave a further, explicit instruction —
  backed by his own `COUNT(*)` reference queries against `public.lead` — to source
  **HOTO from `lead.cx_approval_timestamp`** (same field name as the pre-08-04
  choice, but off `lead` not `project` — genuinely different data) and **Order
  Booked from `lead.order_closure_datetime`** (same field name as before, also
  now off `lead` not `project`). Reconciled against his reference window
  (Aug 1–5'26, `>= '2026-08-01' AND < '2026-08-06'`):
  - **HOTO: 222 (this pipeline) vs his 226 (unfiltered)** — close, a 4-row gap
    plausibly just the `project_state` filter. A big improvement over the
    08-04 HOTO figure.
  - **Order Booked: 44 (this pipeline) vs his 442 (unfiltered) — off by 10x.**
    Investigated: this pipeline's own `order_booked_at` trend climbs every month
    (Jul'26: 3,828) then falls off a cliff in Aug'26 (44, only 5 days into the
    month at analysis time) — because Order Booked is the *earliest* funnel
    milestone, and most freshly-booked orders haven't yet matured into a
    `project` row with `project_state IN ('active','completed')`. This looks
    like a structural consequence of applying the same state filter to an
    early-funnel milestone, not a wrong field. [Corrected 2026-10-05: Yash
    resolved this 2026-08-05 (keep the `project_state` filter, accept the gap)
    and the change is live as `1038eff`.] The question that was open: is `project_state` filtering even meaningful for
    Order Booked, or should it be reported unfiltered (a bigger query change,
    not just a field swap)?
  - Login source stays `IN ('CONSUMER', 'CUSTOMER_JOURNEY_TRACKER')` — unchanged
    by this round of correction.
- **Only the FIRST login per project is tracked, not every login — corrected
  2026-08-03.** The initial build tracked every login event; Yash confirmed only the
  first one matters for this feature. This also surfaced a bigger issue: the original
  query started from `otps` (INNER JOIN to `project`), which silently excluded every
  project with **zero** logins entirely. That's wrong for the "% of base logged in"
  stats below, which need the full project universe as the denominator. The query is
  now anchored on `project` (`LEFT JOIN` to a `MIN(created_at)`-per-sseid login CTE),
  so every project appears, with `first_login_at = NULL` for those with no login yet.
- **5 milestone windows** (per the original request): Before Order Booked · Order
  Booked→HOTO · HOTO→Installation · Installation→Commissioning · After Commissioning.
  Bucketing a project's *first* login into a window, and (eventually, Phase 3)
  computing days-elapsed-since-window-start, is done **client-side in the dashboard's
  JavaScript** — deliberately not pre-aggregated in SQL — because "custom date range
  cohort" filtering (per the original ask) needs raw per-project data to re-slice on
  the fly, the same reason the existing Velocity tab computes P75/P90 client-side
  rather than in a query. Projects with no login at all don't get a milestone bucket
  at all — they're tracked separately via the "% of base logged in" stats, not forced
  into one of the 5 windows.
- **`date_anomaly` flag:** `TRUE` when `commissioning_date < installation_date` for a
  project — confirmed by Yash as a rare, genuine data anomaly (not normal sequencing).
  Rows are **not dropped**. They're excluded from the City × Milestone bucketing table
  specifically (their install/commission sequence can't be trusted to place a login in
  the right window) but **are still counted** in the "% of base logged in" stats — the
  anomaly is about stage *ordering*, not about whether the project/login is real.
  Observed rate: ~2.0% of projects (1,160 / 58,313 after the `project_state` filter
  below) — if this rate ever climbs much higher, that's worth a second look, not just
  filtering. **UI note (2026-08-03):** don't surface this anomaly count at the top of
  the tab — a prominent red banner up front reads as "the data is wrong." It's now a
  small muted note near the bottom instead, alongside the Phase-2-scope note.
- **`project_state` filter, added 2026-08-03:** only `'active'` and `'completed'`
  projects are included (lowercase, confirmed against the actual data) — excludes
  `'cancelled'`, `'on-hold'`, `'seeking-cancellation'`, and null-state rows. Per Yash.
  Dropped the total base from ~73,600 to ~58,300 projects.
- **No red/green coloring on the "% of base logged in" cards, added 2026-08-03:** per
  Yash, 50% isn't a meaningful benchmark for this yet. Don't reintroduce a color
  threshold here without asking first — unlike the rest of the dashboard (95% vs MOP,
  etc.) this metric doesn't have an established target.
- **`capp_logged_in` boolean** (directly on `project`) can be used as a sanity-check
  cross-reference (e.g. does its count roughly match distinct logged-in SSEIDs) but
  **cannot** drive milestone bucketing — it has no timestamp.
- **City merge map** (confirmed 2026-08, applied in the puller script's
  `CITY_MERGE_MAP`): `Bengaluru→Bangalore` (same rename already used for Referral
  data), `Ajmer→Jaipur`, `Baroda→Ahmedabad`, `Mysuru→Bangalore`, `Salem→Bangalore`.
  **Not merged, kept as their own distinct cities:** `Raipur` (new city, expected to
  be added to the Referral dashboard's own tier list next month) and `Surat`
  (discontinued city, kept separate/inactive rather than folded elsewhere).
  Rows with no real city (true SQL NULL, or the literal 4-character string `"None"`
  found in at least one source row — a genuine source-data quirk, not a NULL) are
  **dropped entirely**, not shown as a fake blank-city bucket.
- **`Ghaziabad`/`Faridabad`/`Ahilyanagar` — resolved 2026-08:** none of the three
  appear anywhere in `project` under those exact names or any close variant checked
  (`%ahmed%`, `%ahilya%`, `%ghaz%`, `%farid%`, `%delhi%`, `%ncr%` all came back empty).
  Per Yash: `Ghaziabad→Noida` and `Faridabad→Gurgaon` are added to `CITY_MERGE_MAP` as
  forward-looking/defensive mappings in case either ever shows up in a future pull
  (neither does as of the 2026-08-03 data). `Ahilyanagar` gets no mapping at all —
  intentionally left out for now, not a bug if it stays absent.

### Pipeline status
- `scripts/customer_app_query.sql` — the finalized query, **rewritten 2026-08-03**:
  one row per **project** (anchored on `project`, not `otps`), with `first_login_at`
  (via a `MIN(created_at)` CTE, `NULL` if no login) + that project's milestone dates +
  city + `date_anomaly`. This is the **single source of truth**, also meant to be
  pasted into a standalone Metabase SQL question for Yash's own independent use —
  keep both in sync if this ever changes.
- `scripts/pull_customer_app.py` — the puller script. Reads the API key from
  `.metabase_key/` for local/manual runs, or from a `METABASE_API_KEY` env var when
  running in CI (added 2026-08-04 — see the scheduled workflow below), runs the query
  above via Metabase's API (with the row-cap fix), applies the city merge +
  null-city drop, writes `data/customer_app.json`.
- **Scheduled auto-pull — LIVE as of 2026-08-05, per Yash's request.**
  `.github/workflows/pull_customer_app.yml` runs the puller script 4x/day at 9:00 AM,
  3:00 PM, 6:00 PM, 9:00 PM **IST** (cron times are in UTC: `30 3 * * *`, `30 9 * * *`,
  `30 12 * * *`, `30 15 * * *` — IST is UTC+5:30) and commits `data/customer_app.json`
  if it changed, rebasing onto `main` first to avoid racing the Referral Apps
  Script's own automated pushes (same race this session already hit manually once —
  see the note on that above). Also has a `workflow_dispatch` trigger for a manual
  run from the Actions tab.
  - Yash added the required `METABASE_API_KEY` repo secret himself (Settings →
    Secrets and variables → Actions) — Claude has no access to repo secrets and
    never read/printed the actual key value at any point.
  - Committed and pushed 2026-08-05 (commit `41bf777`), after Yash's explicit
    go-ahead — treated as a standing/persistent automation requiring that
    confirmation before going live, same discipline as `index.html` changes.
  - **Verified end-to-end:** real scheduled runs since 2026-08-05 (commits titled
    "Auto-refresh Customer App data from Metabase"). If Customer App data ever looks stale, check the workflow's run
    history in the repo's Actions tab (or trigger a manual `workflow_dispatch` run)
    before assuming the pipeline is broken — don't just re-diagnose from scratch.
- `data/customer_app.json` — ~71,400 rows / ~20 MB as of 2026-11-17 (~60,000 in
  2026-10, ~58,300 on 2026-08-03). One row per active/completed project, not per
  login; the count grows as projects are added. Contains real customer-level data (`sseid`, `lead_id`, login
  timestamp) — consistent with the existing `referral_leads.json` already doing the
  same in this public repo, not a new category of exposure.
- **Phase 2 (2026-08-03, first round of Yash's review feedback addressed —
  built in `index.preview.html`, not yet merged to `index.html`, not yet
  re-reviewed/approved):** a 4th channel switcher button ("Customer App",
  `ACTIVE_CH='capp'`) alongside Referral/Digital/Ref vs Digital, its own sidebar
  section (`data-ch="capp"`, same show/hide mechanism as Digital's `data-ch="digital"`
  items), and **two tabs**:

  **`capp` → `bCApp()` — Overview:**
  - A city multi-select filter (`capp-city` widget, `CAPP_ALL_CITIES` as the option
    list so non-`TIERS` cities like Raipur/Surat are selectable too) scopes
    everything below it — stat cards and the City × Milestone table (including its
    India row, which becomes the sum over just the selected cities). Same
    `insertMSWidget`/`buildMultiSelect` widget already used elsewhere in the
    dashboard (e.g. India Summary's tier/city/sub-channel filters).
  - Three top-line cards (no color coding, see above): % of Commissioned/Installed/
    HOTO base that has ever logged in (each base counted independently — a
    commissioned project is also installed and HOTO'd, not mutually exclusive groups).
    **HOTO base bug fix (2026-08-03, per Yash's review):** some projects have no
    `hoto_at` recorded but DO have a real `installation_date`/`commissioning_date` —
    since Installation/Commissioning can't happen without HOTO already having
    occurred, these now count as HOTO'ed via a new `hotoEffAt` fallback field
    (`hotoAt || instAt || commAt`), used everywhere HOTO base/bucketing logic runs.
    This also fixed a real bucketing bug: ~1,284 first-logins nationally were being
    dumped into "Order Booked→HOTO" purely because `hoto_at` was blank, when in
    reality they'd logged in much later (mostly "After Commissioning") — confirmed
    by the before/after city-level numbers matching exactly on reconciliation.
  - ~~A standalone "Logins on Base" dropdown card~~ was added then **removed
    2026-08-04** — Yash flagged it as redundant with the 3 fixed cards above (picking
    HOTO/Installed/Commissioning in its dropdown just reproduced one of those 3
    exactly). The underlying 4-stage concept (Order Booked/HOTO/Installation/
    Commissioning) wasn't wasted — it's now `CAPPVEL_STAGE_CFG`, load-bearing in the
    new `cappvel` Login Velocity tab below, where it isn't redundant with anything.
  - A City × Milestone table classifying each project's *first* login into one of the
    5 windows, tier-sorted, India total row, PLUS 3 more columns per city/India:
    % of that city's own Total HOTOs/Installations/Commissionings that have logged in
    (same stat as the top cards, just computed per-city instead of India-wide —
    `CAC.cityBaseStats[city]`). Only projects with a login and without `date_anomaly`
    appear in the 5 milestone columns (see the `date_anomaly` note above) — the 3
    %-of-total columns are independent of that, always lifetime (unaffected by the
    month selector below), and use the full per-city base.
    - Column headers shortened to fit on one line (e.g. "Order→HOTO",
      "HOTO→Install") with the full milestone name as a hover tooltip
      (`CAPP_MILESTONE_SHORT`) — fixes header/sort-icon wrap clutter Yash flagged.
    - **Absolute/% toggle** (`setCAppTableMode`) — "%" mode shows each of the 5
      milestone cells as row-composition %, i.e. % of that row's (city's or India's)
      own total, not a share of any city/column total. Lets you read the
      distribution shape per city at a glance.
    - **Login-month selector** (`setCAppTableMonth`, trailing 12 months via
      `capGetMonths()`) — restricts the 5 milestone columns + Total to first-logins
      that happened in the selected month only, so flipping through months shows
      whether a given stage (e.g. "HOTO→Install") is trending up or down. The 3
      "% of Total X" columns intentionally do NOT respond to this — they're a
      lifetime cohort stat (% of a city's full HOTO/Install/Comm base that has ever
      logged in), a different question from "logins that happened in month X," so
      mixing the two would be misleading.
    - Both controls recompute from `CAC.bucketable`/`CAC.cities` (stored on `CAC` by
      `precomputeCApp()`) via `capMilestoneTable(monthFilter)` — they don't re-run
      `precomputeCApp()`, so the always-lifetime stat cards above are never affected
      by them, only by the city filter.
  - The anomaly-count note near the bottom, deliberately not at the top (per Yash).

  **`capptrend` → `bCAppTrend()` — MoM Trend:**
  - Same city multi-select filter as the Overview tab (separate widget instance,
    `capptrend-city`, its own independent selection state).
  - A base selector (HOTO / Installed / Commissioned) driving a trailing-12-month line
    chart + data table: cumulative base size reaching that milestone by each month,
    and the login rate against that cumulative base shown **two ways** (per Yash,
    2026-08 — build both rather than pick one, resolving the earlier open question):
    - **% by month end** — of everyone reaching this milestone by month M, how many
      had logged in by M's own close (a freshness/decay view).
    - **% by now** — of that same cumulative base, how many have logged in as of
      today (the data-pull time).
    In practice these visibly converge for older cohorts (they've had more time to
    log in since their month closed) and stay close together for recent cohorts —
    confirmed this shows clearly in the first real chart, 2026-08-03. The HOTO series
    here uses the same `hotoEffAt` fallback as the Overview tab.
    `precomputeCApp()`'s `momTrend()` computes this per base into `CAC.momTrend`.

  `precomputeCApp(cityFilter)` / `capMilestone()` do the actual bucketing — a
  project's first login falls into the first milestone window it hadn't passed yet
  as of that login (checked against `hotoEffAt` for the HOTO boundary, not raw
  `hotoAt`); a missing (null) milestone date is treated as "not reached yet," not
  skipped over. Cities not in the Referral dashboard's own `TIERS` list (`Raipur`,
  `Surat`) render with no tier tag, sorted after all known tiers (`capTierSort()`).
  `CAPP`/`CAC`/`CAPP_ALL_CITIES` are the new global arrays (raw rows / precomputed
  aggregates / master city list for the filter widgets), following the same `ED`/`C`
  and `DED`/`DC` naming convention already used for Referral and Digital.

- **Phase 3 (2026-08-04, started per Yash's request — built in `index.preview.html`,
  not yet merged to `index.html`, not yet reviewed):** a 3rd tab.

  **`cappvel` → `bCAppVel()` — Login Velocity:**
  - Answers the original Phase 3 ask: P50/P90/P95/Avg days between a project
    reaching a milestone and its first login, for a **custom date-range cohort** —
    not just the fixed trailing-12-month windows the other two tabs use.
  - Own city multi-select filter (`cappvel-city`, same widget/pattern as the other
    two tabs, independent selection state) plus a stage picker
    (`CAPPVEL_STAGE_CFG`: Order Booked/HOTO/Installation/Commissioning — the same
    4-stage concept that used to be the removed "Logins on Base" card) and two
    `<input type="date">` From/To fields (`setCAppVelFrom`/`setCAppVelTo`, a "Reset
    (lifetime)" button clears both). Blank = unbounded on that side.
  - **Cohort definition:** projects whose *chosen stage's own date* falls in
    [From, To] (inclusive; blank side = no bound). This is deliberately about *when
    the project reached the stage*, not when it logged in — lets you ask "of
    everyone who hit HOTO in Q2, how fast did they log in?" rather than slicing by
    login date.
  - **Days-since calc:** only logins at/after the chosen stage's date count toward
    the P50/P90/P95/Avg (`capVelocityStats()`, using the shared `dD()`/`perc()`
    helpers already used by the main Referral dashboard's own Velocity tab). A login
    that happened *before* the chosen stage is excluded here, not treated as a data
    error — it belongs to an earlier milestone window (consistent with the
    half-open-interval boundary rule confirmed with Yash: the stage's own instant
    counts as the start of the window *after* it, never the one before).
  - **Two login-rate stats shown side by side, added 2026-08-04 per Yash's review**
    (both stat cards and both table columns): **% Ever Logged In** (total login
    rate for the cohort regardless of timing — includes logins that happened
    *before* the chosen stage) alongside **% Logged In (at/after)** (the subset
    whose login happened at/after the stage, which is the only subset feeding the
    days-since percentiles). Showing only the at/after figure understated the
    cohort's real login rate, since some projects log in earlier than the stage
    being measured — both numbers are needed for clarity, not a replacement of
    one by the other.
  - India + per-city breakdown table, tier-sorted, same structure as the Overview
    tab's City × Milestone table. Percentiles are computed from each row's own
    pooled day-array (not averaged from other rows), same as the main dashboard's
    Velocity tab convention.
  - **"Active/Completed projects only" caveat added to all 3 Customer App tab
    subtitles, 2026-08-04 per Yash's review** — not just documented in CLAUDE.md,
    now visible in the dashboard itself (`capp`, `capptrend`, and `cappvel` psub
    lines all state it) since every Customer App figure is scoped to
    `project_state IN ('active','completed')`, and that scope wasn't previously
    visible to anyone just looking at the tab.
  - Local-date input round-trip fix: the From/To `<input type="date">` values are
    formatted back for display using local `getFullYear/getMonth/getDate`, not
    `toISOString()` — the latter (used elsewhere in the codebase for similar date
    inputs, e.g. City Deep Dive) shifts the displayed date back a day in +IST for
    an input constructed at local midnight. Worth revisiting those other call sites
    if this ever surfaces as a real bug there, but out of scope to touch unprompted.
  - Browser-tested: city filter, stage switch, custom date-range (cohort correctly
    narrows, e.g. full-lifetime Commissioned base 51,212 → 16,060 for a Jan–Jun 2026
    window), Reset button, round-trip date-input display — no console errors.
- **Not yet built (as of Phase 3):** nothing else was explicitly flagged as in-scope
  for Phase 3 — confirm with Yash before assuming it's fully "done" rather than just
  "the two things he asked for are built."

- **4th tab: `cappdod` → `bCAppDoD()` — "Day on Day" (2026-08-05, per Yash's
  request — built in `index.preview.html`, not yet merged/re-reviewed).** Daily
  (not cumulative) milestone-cohort counts vs Customer App login counts, one row
  per calendar day of a **selected month**.
  - **Stage picker, 4 options** (`CAPPDOD_STAGE_CFG`: Order Booked/HOTO/
    Installation/Commissioning, `setCAppDoDStage()`) — same 4 stages as Login
    Velocity's `CAPPVEL_STAGE_CFG`. Started as a 3-way HOTO/Install/Comm picker
    (matching the MoM Trend tab's own selector) but widened to include Order
    Booked after Yash asked for it explicitly. Defaults to Installation (the
    original ask). Cohort for day D under a given stage = projects whose that
    stage's date field falls on that calendar day.
  - **Month selector, added 2026-08-05** (`setCAppDoDMonth()`, trailing 12 months
    via the shared `capGetMonths()` helper, defaults to the current month). Days
    beyond "today" in the *current* month show 0/"-" (no data exists yet for
    future dates, nothing special-cased) — a fully-elapsed past month just shows
    real data for every day, confirmed by testing Jul'26 (every day non-zero,
    including the 31st). Month and stage selections are independent state and
    persist across each other's changes.
  - **Both login-rate definitions shown side by side, added 2026-08-05 per Yash's
    review** (top summary cards AND both table column-pairs) — **Ever Logged In**
    (any time, including before reaching the stage) and **Logged In (At/After)**
    (only counting logins on/after the stage's date, the stricter subset). Same
    pair, same reasoning, as the Login Velocity tab. For Installation specifically
    the gap between the two is large (e.g. Aug 1'26: 83 installs, 42 ever logged in
    but only 3 at/after) — most Customer App logins happen well before installation
    (e.g. right after Order Booked/HOTO), so this split matters a lot here.
  - Own city multi-select filter (`cappdod-city`, `CAPP_ALL_CITIES` options,
    `CAPP_CITY_CFG` — same widget/pattern as the other 3 tabs). Default
    (unfiltered) shows India-wide totals, labeled "All Cities" per this dashboard's
    own convention — Yash's own reference spreadsheet for this feature literally
    labeled its equivalent dropdown "India," but consistency with the other 3
    Customer App tabs' wording was judged more valuable than matching that exact
    label.
  - Top summary cards (Total <stage> / Ever Logged In % / Logged In At/After % for
    the selected month) above the daily table, computed by summing the same
    per-day figures — not a separate calculation.
  - **Verified against Yash's own reference numbers (a screenshot of his working
    spreadsheet, 2026-08-05) for the Installation stage's "Ever" column, current
    month:** Aug 1–4 daily figures matched exactly — 83/42/50.6%, 83/52/62.7%,
    44/25/56.8%, 102/46/45.1%. Total installs differed slightly (this pipeline:
    315, his screenshot: 312) — accounted for by 3 more installs landing on Aug 5
    after his screenshot was taken (his screenshot's own Aug 5 row showed 0), not
    a data or logic discrepancy. The "At/After" column, Order Booked/HOTO/
    Commissioning, and non-current months have no external reference yet.
  - Browser-tested: all 4 stages produce distinct correct numbers, city filter
    narrows correctly (e.g. Pune-only, Installation stage, Aug 1: 14/9/64.3%
    ever), month switching (Jul'26 shows real non-zero data through the 31st) —
    no console errors.
