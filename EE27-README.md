# Endurance Exchange 2027 — 4-Stage Event System

Four self-contained HTML pages that share one live Supabase database.

**Live site:** https://enduranceexchange2027.com/

| Page | Live URL |
|---|---|
| Participant Dashboard (share this one) | https://enduranceexchange2027.com/ee27-3-participant-dashboard.html |
| Session Intake (admin) | https://enduranceexchange2027.com/ee27-1-session-intake.html |
| Schedule Builder (admin) | https://enduranceexchange2027.com/ee27-2-schedule-builder.html |
| Tracking Dashboard (admin) | https://enduranceexchange2027.com/ee27-4-tracking-dashboard.html |

The site root redirects to the Participant Dashboard, so the short link to give
attendees is simply: **enduranceexchange2027.com**. The old
justintrolle.github.io/EE27-Event-System/ links automatically redirect here.
DNS lives at GoDaddy (A records on @ to GitHub Pages IPs, CNAME on www).

**To publish changes:** edit the HTML files in this folder, then
`git add -A && git commit -m "update" && git push` — GitHub Pages redeploys in ~1 minute.

| Stage | File | Who uses it | Access |
|---|---|---|---|
| 1. Session Intake | `ee27-1-session-intake.html` | You (admin) | Passcode |
| 2. Schedule Builder | `ee27-2-schedule-builder.html` | You + planning team | Passcode |
| 3. Participant Dashboard | `ee27-3-participant-dashboard.html` | Attendees (public) | Open — registers on first visit |
| 4. Tracking Dashboard | `ee27-4-tracking-dashboard.html` | You (admin) | Passcode |

**Admin passcode:** `EE27-CaribeRoyale` — change it any time in Supabase with:
`update ee27_config set admin_pass = 'NewPasscode' where id = 'main';`

## How the data flows

```
Google Sheet (presenter submissions)
        │  Stage 1: download CSV → drop into intake page → import
        ▼
ee27_sessions (Supabase)  ←— Stage 2: assign day + slot in the builder (live-synced)
        │
        ▼
Stage 3: participants see only slotted sessions, register, pick sessions,
         check in on site, and rate content/presenter afterward
        │
        ▼
Stage 4: presentation tracking by time slot (sign-ups, check-ins, ratings, comments),
         popularity and score charts, feedback wall, follow-up lists per presentation,
         attendee list, session rollup, CSV and Word exports (auto-refresh 60s)
```

## Stage 1 — Session Intake
- Source sheet: [EE27 presenter submissions](https://docs.google.com/spreadsheets/d/1gFTyB-rV0xvlsaoJ_6WKOGuEXrmEArtinOt9_KXpriw/edit)
- The sheet is private, so the flow is **File → Download → CSV**, then drop the file on
  the intake page (or paste the CSV text).
- The Current Database table shows every session with editable Track and Format
  dropdowns, a presenter-folder column (add/edit/open links in place), and click-to-expand
  summaries and key takeaways.
- Re-importing is always safe: rows are matched to existing sessions (by a stored sheet
  signature, then title, then speaker+title similarity). Matched rows only update
  contact info/bio; your curated titles, summaries, day themes, and slot assignments are
  never overwritten. Unmatched rows are added to the "Needs a deliberate home" pool.
- The database was seeded on 2026-08-25 with all 77 sheet submissions merged with the
  curated session content and the 30 slot assignments from the previous builder.

## Stage 2 — Schedule Builder
- Same planning grid as before (3 days, 14 numbered slots × rooms a–e, K1–K5 keynotes),
  but sessions now live in the database instead of being hard-coded.
- Each card has a **DAY** selector (move sessions between day pools, incl. TBD) and the
  **SLOT** number/letter selectors. Changes save instantly and sync to everyone.
- Print (landscape letter) and per-session PDF downloads still work.
- Presenter names still link to their Google Drive folders where available.

## Stage 3 — Participant Dashboard
- Attendee registers once (name, email, roles) — no password.
- **Same schedule on a second device:** the sign-in screen has "Already registered on
  another device?" Enter the registered email and that device uses the same profile
  (`ee27_find_attendee`). Registering with an email that is already on file links to the
  existing profile instead of creating a duplicate (it asks first if the name differs).
  Picks and check-ins refresh every 60 seconds; Fun Run interest, which sessions already
  have feedback, and whether the event survey is done come from `ee27_my_state`. Ratings,
  comments and survey answers are never sent back to a device. Email stays optional, and
  a profile without one cannot be opened on a second device.
- Day tabs show only sessions that have a slot; open slots and unscheduled sessions are
  hidden from participants automatically.
- Per session: **Add to my schedule** (interest signal), **Check in** (attendance),
  **Give feedback** (1–5 stars for content and presenter, comments, follow-up request).
- **How to use this dashboard** drop-down sits above the venue map (hidden on the survey tab
  and in print). It plays the Vimeo video set in `HOWTO_SRC`; to swap the video, change that
  link and keep the `?h=` code. The 60-second refresh leaves an open video playing.
- **Venue map** strip sits between the day buttons and the TrainingPeaks banner (hidden on the
  survey tab and in print). It shows `ee27-venue-map-1.png` and `ee27-venue-map-2.png` and
  downloads `EE27-Venue-Map-Caribe-Royale.pdf`. If the map changes, replace all three files.
- "My Schedule" tab shows their picks in chronological order.
- Sunday 7:00 AM **Fun Run** row has an **I'm interested in joining** button so staff
  can plan for numbers. It is stored in `ee27_activity_interest` (one row per attendee),
  written through `ee27_set_activity` and read back through `ee27_my_activities`. The
  count, a coach / RD / other split and a downloadable list (name, email) are at the top
  of Day 3 on the Tracking Dashboard's Presentation Tracking view, and the Attendees tab
  and its CSV carry a Fun Run column. To add the button to another non-session row, give
  that row an activity id in `DAY_META` and allow the id in the table's check constraint.

### Conference-wide post-event survey
- The participant dashboard has an **EVENT SURVEY** tab that stays locked 🔒 until
  **Sunday, January 10, 2027 at 3:30 PM ET** (right after the final sessions end), then
  opens automatically. Change the open time with:
  `update ee27_config set survey_opens_at = '2027-01-10T15:30:00-05:00' where id = 'main';`
- Questions mirror the 2026 post-event survey (roles, value, experience, recommend,
  reasons, satisfaction matrix, open feedback, format/feature/month preferences, future
  attendance), updated for the EE27 program (Sunday Fun Run, Morning Group Workouts).
- To preview the form before it opens, add `?preview=1` to the participant dashboard URL.
- Attendees can revise and resubmit; each attendee holds one response.
- Results appear on the tracking dashboard's **EVENT SURVEY** tab: response counts with
  bar charts per question, a satisfaction matrix with 1–5 averages (Did Not Attend and
  N/A excluded), all written comments, and a full CSV export.

## Stage 4 — Tracking Dashboard
- KPI tiles: attendees, selections, check-ins, feedback responses, follow-up requests.
- **Presentation Tracking** (first button, opens by default): every time slot with its
  five rooms across the page (one card for a general session). Each card shows room,
  title, presenter, sign-ups ("Add to my schedule") and check-ins with a CSV list of
  names and emails for each, 5-star content and presenter ratings with the average out
  of 5, a comments drop-down, and a Word report for that session. Below the grid: ranked
  bar charts for most popular topics (by check-ins, or sign-ups) and for combined score
  (average of the content and presenter ratings), then an all-sessions Word report and
  an all-data CSV (one row per attendee per session).
- Feedback wall and attendee roster, each with CSV export.
- Follow-up list: one outreach list per presentation in programme order, a single Word
  document holding every presentation's list, and the flat outreach CSV.
- Session rollup (button beside Sign Out): planned (by role split) vs checked-in vs
  average scores. Listed in programme order; topics without a slot sit at the bottom,
  not-selected topics last. Column headers re-sort the scheduled sessions; click a row
  to jump to that session's feedback.
- Word reports are built in the browser by the page itself (no library, no server).

## Backend (Supabase project `vzwpdsnxstazpfukdbak`)
- Tables: `ee27_sessions`, `ee27_contacts` (presenter email/phone — admin-only),
  `ee27_attendees`, `ee27_selections`, `ee27_attendance`, `ee27_feedback`, `ee27_config`.
- Attendee emails, presenter contacts, and feedback comments are **not** publicly
  readable — they only leave the database through passcode-checked functions
  (`ee27_admin_data`, `ee27_import_sessions`, `ee27_save_session`, `ee27_submit_feedback`).
- The old `ee2027_schedule` table (used by the previous single-file builder) is left in
  place but is no longer read or written by these pages.

## Session logos

- The logo library lives on the Session Intake page (SESSION LOGOS panel): add a logo once
  with a name, an image file and the link it opens. Images are trimmed and scaled in the
  browser and stored in the `ee27_logos` table (publicly readable, writable only through the
  passcode-checked functions `ee27_save_logo` / `ee27_delete_logo`).
- Attach a logo to a session with the LOGO dropdown in the intake table or under Details on a
  Schedule Builder card (`ee27_sessions.logo_id`). Deleting a logo removes it from its sessions.
- The Participant Dashboard shows the logo in the bottom right corner of the session card,
  sized so every logo takes up about the same area, and opens the link in a new tab.
