# Xgo Threat Intel Dashboard — Demo — v100.0

An original dark threat-intelligence dashboard web app, inspired by the
layout Joel shared (a Cisco Talos screenshot) — **not** a copy of it.
No Cisco or Talos branding, logos, assets, or text are used. The name,
colours, map and copy are original.

Open `index.html` in a browser. Single file, no accounts, no keys, no
network calls.

## What's new in v100.0

### Milestone v2.0 — Search & data depth
- Dataset expanded 8 → 16 demo indicators. All 8 new entries use
  TEST-NET IPs only (192.0.2.x, 198.51.100.x, 203.0.113.x) or `.test`
  domains: `203.0.113.88` (High, phishing), `203.0.113.51` (Medium,
  spam), `198.51.100.40` (Medium, spam), `192.0.2.14` (Low, clean),
  `demo-malware.test` (High, malware), `192.0.2.55` (Medium, phishing),
  `198.51.100.77` (Low, clean-ish), `203.0.113.200` (Medium, phishing).
  The 8 original entries are unchanged, including the retained
  `45.33.32.156` Fremont demo entry — no new non-TEST-NET IP was added.
- Every entry now carries first seen / last seen (demo dates),
  confidence (Low/Medium/High, invented), tags, a 7-day reputation
  history, risk factors and related indicators.
- Live search suggestions (up to 5 matches as you type, by indicator,
  type or tag), recent searches as clickable chips (in-memory only,
  this session, max 5, never saved), and Copy indicator / Copy demo
  summary buttons in search results and detail view.

### Milestone v5.0 — Detail view & reputation
- Detail view gains Timeline & Confidence, a 7-day reputation-history
  sparkline (inline SVG, invented numbers), Risk Factors, Related Demo
  Indicators (clickable chips that open that entry), and tags.
- Stat cards are now computed live from the dataset (16 total, with
  High/Medium/Low counts) instead of hard-coded numbers.

### Milestone v10.0 — Filters, sorting & export
- Severity filter, type filter, table text filter and sort control
  (Severity High-first, Reputation low/high-first, Indicator A–Z).
  Table column headers are sortable buttons; the summary line now
  reads "Showing X of 16 demo indicators" and an empty-filter message
  appears when no rows match.
- Export filtered table as `.csv` (client-side Blob download, demo
  data only) and export the demo log as `.txt`.

### Milestone v20.0 — Trends & map
- Trends tab gains a 7-day demo spam bar chart (Mon–Sun, invented
  counts totalling 1,240) and a lure breakdown (fake delivery 34%,
  fake invoice 28%, password reset 18%, fake attachment 12%, other 8%).
- All 8 map pins are now keyboard-accessible buttons (click, Enter or
  Space opens that entry's detail), with a region list below the map
  that does the same. Pin numbers are still demo counts, not live
  detections.

### Milestone v50.0 — Usability, accessibility & learning
- Light/dark theme toggle in the header (dark default, light theme
  via CSS variables; button label and `aria-pressed` update).
- Keyboard: `/` focuses search, `Esc` closes detail, Space as well as
  Enter opens a table row. Skip link to search, `tablist`/`tab`/
  `tabpanel` roles with `aria-selected`, `aria-expanded` on search,
  focus-visible outlines throughout.
- Demo log gains a category filter (All/Search/Detail/Tab/Ticket/
  System), an entry count, and a 50-entry cap (8 shown).
- New Learn section: three "spotting demo threats" cards, a glossary
  (`<details>`, 5 terms including TEST-NET IP), "What to do if you
  clicked something suspicious" general guidance, and a "Run demo
  checks" button that runs 6 in-page checks and reports pass/fail
  with no network calls.

### Milestone v100.0 — Polish, phone layout & integrity
- Live Google Maps background for the Threat Data Overview (13 Dec 2026, still v100.0): the abstract drawn world map is now the offline fallback underneath an actual Google Maps embed (world view, zoom 2, no API key: `https://maps.google.com/maps?q=World&t=&z=2&ie=UTF8&iwloc=&output=embed`). The 8 demo pins/counts sit in a transparent overlay on top and still open demo detail by click, Enter or Space. If Google Maps really can't load (offline), the app falls back to the drawn map only after 15 s and only when a tile-reachability probe also fails (up to 45 s total while Google is reachable but slow), with a visible "Loading Google Maps…" state and a "Retry Google Maps" button; the "Use Google Maps" toggle re-loads the embed. Map tiles are the one network exception — everything else in the app is local, no location is sent to Google, and pins are demo counts per region, not live detections.
- 375px phone layout verified by design: header wraps, nav wraps,
  filters stack full-width, detail definition lists narrow to
  110px/1fr, glossary stacks to one column, table scrolls inside a
  horizontal-scroll wrapper (`min-width: 560px` inside
  `overflow-x: auto`) instead of overflowing the page, and the search
  button never pushes the input off-screen.
- Reduced-motion support, sticky header, `content-visibility` on
  below-fold cards/panels retained from v1.3.
- Version bumped to v100.0 everywhere: `<title>`, header version
  line, and footer. "Last updated" stays 13 December 2026, 9:45am
  AEST (demo snapshot, not live).
- No features removed. No price change. Demo data only, no live
  threat feed, no real-time detection, no real blocking, reporting
  or acting. All ticket buttons still show a demo-only note and
  submit nothing.

## Earlier milestones (for reference)

### v1.3 — Peak Performance upgrade
- Faster search: a lowercase index of the 8 demo indicators is built once at load (was toLowerCase() + indexOf scans on every entry, every search).
- Faster table: all 8 rows are built in one innerHTML write with a single delegated click/keydown listener on the table body (was 8 rows x createElement + 2 listeners each + an indexOf per row).
- Tabs and detail view use cached refs (was querySelectorAll / getElementById on every click); detail sections are filled from cached `<dl>` refs.
- Demo log now builds entries with textContent instead of parsing innerHTML; `touch-action: manipulation` on buttons, below-fold cards/panels use `content-visibility: auto`.
- No features removed, no prices changed. All features, demo labelling and honest limits unchanged.

### v1.2
- 2027-spec polish: glassy cards, panels, map and result areas with soft shadows and rounded corners, tighter header, tabular numbers on stat cards, larger touch targets (44px buttons/tabs), focus-visible outlines, responsive phone + desktop layout, and a small on-screen demo log ("Demo log · simulated entries only", timestamped, capped at 8, with Clear) for searches, detail views, tab switches and ticket notes.
- Privacy note added on screen: demo data only, stored in this file — no network calls, no tracking, no account.
- No price change. Demo data only, no live threat feed, no real-time detection.

### v1.1
- Summary count above the sample-threats table ("Showing 8 demo
  indicators · 2 High · 3 Medium · 3 Low"), computed live from the
  demo dataset.
- Note: no link to the Abuse IP Checker was added at first — that project
  did not exist yet as a file (its folder was empty). It was created
  separately while this upgrade was in progress, so the link was then
  added under the search box: "Related demo: Xgo Abuse IP Checker"
  (relative link to `../xgo-abuse-ip-checker/index.html`).

## What it does

- **Intelligence Search** — search by IP, URL, domain, network owner, or
  file SHA256 against a built-in demo dataset (16 sample entries).
  Try: `203.0.113.45`, `example-bad.test`, `198.51.100.23`, `45.33.32.156`,
  `203.0.113.88`, `demo-malware.test`, or
  `9f86d081884c7d659a2feaa0c55ad015`. Live suggestions and recent
  searches (session only) help you find an entry.
- **Filters & sorting** — severity, type, text filter and sort control
  over the sample-threats table, with sortable column headers and a
  CSV export of the filtered rows (demo data only).
- **Tabs** — "IP & Domain Reputation Overview" (demo reputation scores
  0–100, with a plain-English guide) and "Email & Spam Trends" (demo
  7-day spam/phishing numbers, now with a bar chart and lure breakdown).
- **Threat Data Overview** — live Google Maps (world view) as the map
  background, with the original drawn SVG world map underneath as an
  offline fallback and coloured pins overlaid on top: green = low,
  orange = medium/elevated, blue = informational. Pin numbers are demo
  counts per region. Pins and the region list open demo detail views.
  A "Last updated" timestamp is shown, plus a "Use drawn map / Use
  Google Maps" toggle.
- **Sample threats table** — indicator, type, severity, location, and
  demo reputation for all 16 sample entries. Click any row (or the
  "View detail" button on a search result) to open the detail view.
- **IP detail view** — Location Data, Owner Details (IP, FWD/REV DNS
  match, hostname, domain, network owner), Reputation Details, Email
  Volume Data, Content Details, Block Lists, Additional Information,
  plus Timeline & Confidence, a 7-day reputation sparkline, Risk
  Factors and Related Demo Indicators. The "Submit … Ticket" buttons
  show a demo note only and submit nothing. Includes a demo entry for
  `45.33.32.156` (Fremont, United States, Linode LLC, Computer Security,
  Neutral reputation).
- **Demo log** — timestamped, filterable by category, exportable as
  `.txt`, capped display at 8 (50 kept in memory).
- **Learn section** — spotting-threat cards, glossary and general
  "what to do if you clicked" guidance, plus an in-page "Run demo
  checks" self-test (6 checks, no network calls).
- **Theme toggle** — dark (default) / light, via CSS variables.

## Honest limits

- **Demo data only. No live threat feed, no real-time detection, and no
  live lookups.** A "no match" result does not mean an indicator is safe
  or unsafe in real life.
- All indicators, locations, scores and trend numbers are invented
  examples for learning.
- Do not block, report, or act on any entry in this demo in real life.
  For real threat intelligence, use a trusted, reputable service.
- New entries use TEST-NET IPs only (192.0.2.0/24, 198.51.100.0/24,
  203.0.113.0/24) and `.test` domains. The retained `45.33.32.156`
  entry is a legacy demo placeholder from v1.x, not a live target.
- The map background is live Google Maps and needs internet; offline
  it falls back to the drawn demo map. Map tiles loading from Google
  is the only network call in the app — no location is sent to Google,
  and the pins are demo counts per region, not live detections.

## Files

- `index.html` — the whole app (HTML, CSS, JavaScript)
- `README.md` — this file

## Testing

- `node --check` on the extracted script: pass (no syntax errors)
- jsdom functional tests: **36/36 pass, 0 errors** — page loads at
  v100.0 with no current-version `v1.3` string in the HTML, demo badge
  present and no Cisco/Talos branding (only the no-branding
  disclaimer), 16 table rows render with live stat counts summing to
  16, search for `45.33.32.156` opens a detail view showing Fremont /
  Linode LLC / Computer Security / Neutral with email volume 3.0 last
  day / 2.1 last month / 0% change and all block lists "Not Listed",
  ticket buttons show a demo-only note, table rows open details, close
  button hides the detail view, existing searches still work, both tabs
  switch, the SVG map with 8 pins is present, suggestions appear and
  recent searches show, severity/text filters and reputation sorting
  change the row count/order, new TEST-NET entries (`203.0.113.88`,
  `demo-malware.test`) search and open detail with
  timeline/sparkline/risks/related, map pins open detail, theme toggle
  switches `data-theme` light/dark, demo log is seeded with 2 entries
  and its filter and Clear work, Learn section and Run demo checks
  report 6/6, and CSV/log export handlers run without error.

- Google Maps test, 13 Dec 2026: `node --check` pass; jsdom **41/41 pass, 0 errors** — Google Maps embed present (world view, `q=World`, `z=2`, no API key, HTTP 200 on fetch), drawn-map fallback present with 6 continent paths, 8 pins in the overlay with unchanged counts and keyboard access, toggle switches Google ↔ drawn and back, pin click/Enter and region buttons still open detail, 16 table rows, search, tabs, theme toggle, in-app demo checks now 10/10, and the privacy note states the Google Maps tiles exception.

- v1.3 re-test, 13 Dec 2026: `node --check` pass; jsdom 15/15 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", 8 rows render, search for `45.33.32.156` + Fremont detail, ticket demo note, row-click detail, both tabs, no-match search and Clear log all work.
- v1.2 re-test, 13 Dec 2026: `node --check` pass; jsdom 12/12 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", search for `45.33.32.156` works and is logged, row click opens the Fremont detail, both tabs switch, close hides detail, Clear log works.

Suggested price if listed on Gumroad: US$19, in line with Joel's
affordable catalogue. Suggested GitHub repo (private, after approval):
`Xgo-Threat-Intel-Dashboard`.

**Not published** — v100.0 was built and tested locally only. Not
pushed to GitHub, Google Drive or Gumroad, and not merged with any
other app.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
