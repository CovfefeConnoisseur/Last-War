# LW Command Post — Change Log

All notable changes to the personal Last War: Survival command tools are recorded here.
Packages are named `lw-command-post-YYYY-MM-DD-HHMM.zip`.

## 2026-12-30 — Train History CSV from URL
- Train History import section now has a “Load CSV from URL” option in addition to file upload and Google Sheet link.

## 2026-12-30 — Pagination and URL import polish
- Prev / Next buttons no longer stretch to full width.
- Import from URL reveals the field; a Cancel button next to Load hides it and clears the field.

## 2026-12-30 — Hide Hedge, fix pagination, collapsible URL import
- Hedge tab is hidden for now (easy to restore later).
- Prev / Next no longer crowd the page and member count text.
- Import from URL button reveals the URL field only when tapped.

## 2026-12-30 — Import Alliance Roster from URL
- Added an “Import from URL” field under R4/5 so a public CSV link can be loaded directly (in addition to file upload).

## 2026-12-30 — R4/5 tab polish
- R4/5 tab now has a soldier helmet icon (🪖) to match the other tabs.
- Alliance roster list is shown above the action buttons.
- Prev / Next pagination buttons are smaller so they don’t crowd the list.

## 2026-12-30 — Schedule Conductors row grouping
- Each day is now a row header. Under it, the two inputs are labeled only “Reset Train” and “12:00 Train”.

## 2026-12-30 — Schedule Conductors day labels
- Conductor inputs are now labeled by day and slot instead of “Train 1”, “Train 2”, etc.
- Seven days: Radar Training Day, Base Expansion Day, Age of Science Day, Train Heroes Day, Total Mobilization Day, Enemy Buster Day, Alliance Star Day.
- Each day has two fields: “Reset Train” and “12:00 Train”.

## 2026-12-30 — Force service worker refresh
- Bumped service worker cache to v5 so devices pick up the fixed index.html and stop serving the cached broken version. Tabs should reappear after a refresh.

## 2026-12-30 — Fix tabs disappearing
- Moved the image lightbox markup before the script so the page initializes correctly. Tabs render again.

## 2026-12-30 — Schedule tweaks and contains-match name suggestions
- Week label text is shifted slightly downward so it sits more centered in the blue banner.
- Clicking the generated schedule image expands it full-screen for easier viewing (tap anywhere to close).
- Conductor name fields (schedule and train history) now offer suggestions from the Alliance Roster that match anywhere in the name, not just the start (e.g. typing “Fury” suggests “9VoltsofFury”).

## 2026-12-30 — Schedule Conductors image generator
- Schedule Conductors tab now lets you pick a Monday and enter 14 conductor names (default TBD).
- Generates an image from the template with the week range (“Week of Dec 29 - Jan 4”) in the blue banner and the names in the 14 gold boxes.
- Uses a bold sans-serif (Liberation Sans if available, otherwise Arial/Helvetica). Names auto-shrink to fit.
- Includes train-template.png in the package. Upload it alongside index.html for the generator to work.

## 2026-12-30 — CSV export for Alliance Roster and Train History
- Added CSV export options for Alliance Roster and Train History under Backup / Export.
- Alliance Roster CSV includes standard fields plus any custom fields. Previous Train Dates are semicolon-separated.
- Train History CSV exports Name and Date, sorted newest first.

## 2026-12-30 — Selective backup / export under Settings
- Added a collapsible **Backup / Export** box on the Settings tab.
- Export individual sections: Alliance Roster, Train History, Buffs, or Lawyers.
- Backup Everything exports a single JSON file with all app data.
- Import Backup reads a file and first shows what data it contains before applying it.

## 2026-12-30 — Train entry remove button layout fix
- Fixed the remove (✕) button on train history entries so it no longer expands and covers the conductor name.

## 2026-12-30 — Train History cleanup
- Manual add of conductor by date and name (up to 2 trains per day).
- Name field offers autofill suggestions from the current Alliance Roster (names can still be anything).
- Scrollable train history list with a name filter.
- Clicking a name shows that conductor’s last train date and total times as conductor.
- Import from Google Sheet / CSV is now under a collapsible section.

## 2026-12-30 — Selective Clear Data under Settings
- Added a collapsible **Clear Data** box on the Settings tab.
- Options to clear Alliance Roster, Train History, all Buffs (reset to defaults), or all Lawyers.
- Each action asks for confirmation before removing the data.

## 2026-12-29 — Fix tabs not appearing
- Fixed a JavaScript syntax error in the Alliance Roster form that prevented the rest of the script (including tab rendering) from running.
- Tabs should now appear normally again.

## 2026-12-29 — Alliance Roster Database (ARD) on R4/5
- Added collapsible **Alliance Stats** box under the R4/5 tab.
- Alliance Roster Database supports up to 100 members with fields: Name, Total Power, Total Hero Power, Squad 1–4 Strength, HQ Level, Rank, Notes, Last Train Date, and Previous Train Dates (multiple).
- Users can add custom fields, sort by any visible column, and page through members (10 at a time).
- Manual add/edit/delete, CSV upload, and downloadable template CSV.
- Data is saved with the rest of the app (localStorage / full backup).

## 2026-12-29 — Touch support for primary tab ordering
- Drag-and-drop reordering of primary tabs now works on mobile/touch devices (in addition to mouse).
- Touch and hold, then drag to reorder. The top 4 items still become the visible tabs.

## 2026-12-29 — Drag-and-drop primary tabs (collapsible)
- Primary Tabs section on Settings is now collapsible.
- Replaced checkboxes with a drag-and-drop list. The top 4 items in the ordered list become the visible tabs (in that order). The rest go to the ⋯ menu.
- Order is saved. New tabs automatically appear at the bottom of the list.

## 2026-12-29 — Configurable primary tabs + R4/5 & Settings
- Added two new tabs: **R4/5** (placeholder) and **Settings**.
- On the Settings tab, choose up to 4 tabs to keep on the top bar. The rest appear in the ⋯ menu.
- Preference is saved and restored. Any future tabs will automatically appear in the Settings list.
- Default primary tabs remain Time, Power, Help, Train.

## 2026-12-29 — Compact tab bar with More menu
- Tab bar now shows 4 primary tabs (Time, Power, Help, Train).
- A “⋯” menu button on the right opens a dropdown with the remaining tabs (Hedge, Buffs).
- Clicking outside the menu closes it. Active state is shared between primary tabs and menu items.

## 2026-12-28 19:24 — Spreadsheet upload option
- Added ability to upload a CSV file as an alternative to the Google Sheet link on the Train History tab.
- Uploaded CSV uses the same column detection (Date / Last Train / etc. and Name / Conductor) and replaces the current history.
- Note in UI: Excel files should be saved as CSV first.

## 2026-12-28 19:21 — Broader date column matching
- Date column detection now also matches headers like “Last Train”, “Train Date”, or “Last Run” (in addition to Date / Time / Day / When).

## 2026-12-28 19:07 — Train tab
- Added new Train tab with two sub-tabs:
  - **Train History**: Enter a Google Spreadsheet URL (or refresh from the last saved link). Pulls names and dates, sorts most recent first, shows up to 20 rows with a “Show More” option. Sheet must be shared as “Anyone with the link can view.”
  - **Schedule Conductors**: Placeholder (empty for now).
- Sheet URL and last loaded history are saved with the rest of the app data (localStorage).

## 2026-12-28 17:22 — Coop Buffs in one box (restored base)
- Restored from the user-uploaded previous version of the app.
- Placed Coop Buff I (+20%) and Coop Buff II (+45%) toggles inside a single shared box.
- Turning one on still automatically turns the other off (mutually exclusive).

## 2026-12-28 17:11 — Coop Buff I / II split (rebuild)
- Split the single Alliance Coop Buff into two exclusive toggles:
  - Coop Buff I: +20% speed
  - Coop Buff II: +45% speed
  - Only one (or neither) can be active at a time.
- (Note: This was a full rebuild after the conversation moved to a new project workspace; later replaced by the restored version above.)

## Earlier features (accumulated before project move)
- Time calculator with Capitol Position toggles (Secretary of Development, Secretary of Science, Vice President) using in-game buff amounts.
- Free speed-up time stored as hours/minutes/seconds and applied to calculations.
- Power log with date and notes.
- Help Time tab with Lawyer survivors (UR/SSR with gold/purple styling), hub base helps/slots/extra time, and combinatorial optimizer for best arrangement.
- Lawyers sorted: gold (UR) first, then purple (SSR), each group by help time descending.
- Full JSON backup/export and import.
- Clear-on-focus for number inputs (shows 0 by default, blanks on tap).
- Alliance Coop Buff as a real toggle switch (later split into I/II).
- PWA support (manifest, service worker, icons) for adding to home screen.
- Cpt Hedge dashboard embedded as an iframe tab.
- Single-file offline-friendly design with localStorage persistence.
- “Tech” label used instead of “Res” for research-related capitol options.
