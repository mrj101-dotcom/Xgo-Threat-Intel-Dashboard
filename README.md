# Xgo Threat Intel Dashboard — Demo — v1.3

An original dark threat-intelligence dashboard web app, inspired by the
layout Joel shared (a Cisco Talos screenshot) — **not** a copy of it.
No Cisco or Talos branding, logos, assets, or text are used. The name,
colours, map and copy are original.

## What's new in v1.3 — Peak Performance upgrade
- Faster search: a lowercase index of the 8 demo indicators is built once at load (was toLowerCase() + indexOf scans on every entry, every search).
- Faster table: all 8 rows are built in one innerHTML write with a single delegated click/keydown listener on the table body (was 8 rows x createElement + 2 listeners each + an indexOf per row).
- Tabs and detail view use cached refs (was querySelectorAll / getElementById on every click); detail sections are filled from cached `<dl>` refs.
- Demo log now builds entries with textContent instead of parsing innerHTML; `touch-action: manipulation` on buttons, below-fold cards/panels use `content-visibility: auto`.
- No features removed, no prices changed. All features, demo labelling and honest limits unchanged.

## What's new in v1.2
- 2027-spec polish: glassy cards, panels, map and result areas with soft shadows and rounded corners, tighter header, tabular numbers on stat cards, larger touch targets (44px buttons/tabs), focus-visible outlines, responsive phone + desktop layout, and a small on-screen demo log ("Demo log · simulated entries only", timestamped, capped at 8, with Clear) for searches, detail views, tab switches and ticket notes.
- Privacy note added on screen: demo data only, stored in this file — no network calls, no tracking, no account.
- No price change. Demo data only, no live threat feed, no real-time detection.

## What's new in v1.1
- Summary count above the sample-threats table ("Showing 8 demo
  indicators · 2 High · 3 Medium · 3 Low"), computed live from the
  demo dataset.
- Note: no link to the Abuse IP Checker was added at first — that project
  did not exist yet as a file (its folder was empty). It was created
  separately while this upgrade was in progress, so the link was then
  added under the search box: "Related demo: Xgo Abuse IP Checker"
  (relative link to `../xgo-abuse-ip-checker/index.html`).

Open `index.html` in a browser. Single file, no accounts, no keys, no
network calls.

## What it does

- **Intelligence Search** — search by IP, URL, domain, network owner, or
  file SHA256 against a small built-in demo dataset (8 sample entries).
  Try: `203.0.113.45`, `example-bad.test`, `198.51.100.23`, `45.33.32.156`, or
  `9f86d081884c7d659a2feaa0c55ad015`.
- **Tabs** — "IP & Domain Reputation Overview" (demo reputation scores
  0–100, with a plain-English guide) and "Email & Spam Trends" (demo
  7-day spam/phishing numbers).
- **Threat Data Overview** — a simple original SVG world map (abstract
  continents drawn from scratch) with coloured pins: green = low,
  orange = medium/elevated, blue = informational. Pin numbers are demo
  counts per region. A "Last updated" timestamp is shown.
- **Sample threats table** — indicator, type, severity, location, and
  demo reputation for all 8 sample entries. Click any row (or the
  "View detail" button on a search result) to open the detail view.
- **IP detail view** — Location Data, Owner Details (IP, FWD/REV DNS
  match, hostname, domain, network owner), Reputation Details, Email
  Volume Data, Content Details, Block Lists, and Additional
  Information. The "Submit … Ticket" buttons show a demo note only and
  submit nothing. Includes a demo entry for `45.33.32.156` (Fremont,
  United States, Linode LLC, Computer Security, Neutral reputation).

## Honest limits

- **Demo data only. No live threat feed, no real-time detection, and no
  live lookups.** A "no match" result does not mean an indicator is safe
  or unsafe in real life.
- All indicators, locations, scores and trend numbers are invented
  examples for learning.
- Do not block, report, or act on any entry in this demo in real life.
  For real threat intelligence, use a trusted, reputable service.

## Files

- `index.html` — the whole app (HTML, CSS, JavaScript)
- `README.md` — this file

## Testing

- `node --check` on the extracted script: pass (no syntax errors)
- jsdom functional tests: **14/14 pass, 0 errors** — page loads, 8
  table rows render, detail view hidden initially, search for
  `45.33.32.156` opens a detail view showing Fremont / Linode LLC /
  Computer Security / Neutral with email volume 3.0 last day / 2.1 last
  month / 0% change and all block lists "Not Listed", ticket buttons
  show a demo-only note, table rows open details, close button hides
  the detail view, existing searches still work, both tabs switch, and
  the SVG map with 8 pins is present.

- v1.2 re-test, 13 Dec 2026: `node --check` pass; jsdom 12/12 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", search for `45.33.32.156` works and is logged, row click opens the Fremont detail, both tabs switch, close hides detail, Clear log works.

Suggested price if listed on Gumroad: US$19, in line with Joel's
affordable catalogue. Suggested GitHub repo (private, after approval):
`Xgo-Threat-Intel-Dashboard`.

- v1.3 re-test, 13 Dec 2026: `node --check` pass; jsdom 15/15 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", 8 rows render, search for `45.33.32.156` + Fremont detail, ticket demo note, row-click detail, both tabs, no-match search and Clear log all work.
