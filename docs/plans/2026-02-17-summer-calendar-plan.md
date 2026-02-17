# Summer Vacation Calendar Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a self-contained HTML calendar for summer 2026 (weeks 22–33) displaying kids custody schedule and events, driven by a hand-editable JSON file.

**Architecture:** A single `index.html` (HTML + inline CSS + inline JS) fetches `data.json` at load time. JS computes ISO week dates, builds a `<table>`, colors cells based on kids schedule, then positions event bar overlays. No dependencies.

**Tech Stack:** Vanilla HTML, CSS, JavaScript. No libraries, no build tools.

**Note on testing:** This is a browser-rendered UI with no test framework. Each task ends with a manual browser verification step (open/refresh `index.html`) and a commit. Code is built incrementally so each step produces visible, verifiable output.

---

### Task 1: Create sample data.json

**Files:**
- Create: `data.json`

**Step 1: Create the JSON file with realistic sample data**

```json
{
  "kidsSchedule": [
    { "start": "2026-06-08", "end": "2026-06-14" },
    { "start": "2026-06-22", "end": "2026-06-28" },
    { "start": "2026-07-06", "end": "2026-07-12" },
    { "start": "2026-07-20", "end": "2026-07-26" }
  ],
  "events": [
    { "name": "Schools end", "date": "2026-06-06" },
    { "name": "Trip to Joensuu", "start": "2026-07-10", "end": "2026-07-14" },
    { "name": "Camping", "start": "2026-06-23", "end": "2026-06-25" },
    { "name": "Schools start", "date": "2026-08-12" }
  ]
}
```

**Step 2: Verify the JSON is valid**

Run: `python3 -c "import json; json.load(open('data.json')); print('Valid JSON')"`
Expected: `Valid JSON`

**Step 3: Commit**

```bash
git add data.json
git commit -m "feat: add sample calendar data"
```

---

### Task 2: Create HTML skeleton with table structure

**Files:**
- Create: `index.html`

**Step 1: Create the HTML file with basic structure**

Create `index.html` with:
- A `<!DOCTYPE html>` page with `<meta charset="utf-8">` and a title "Kesäloma 2026"
- A `<style>` block (empty for now, will be filled in Task 3)
- A `<div id="calendar"></div>` container
- A `<script>` block with the table generation logic:

The JS should:
1. Compute the Monday of ISO week 22 of 2026. Algorithm: find Jan 4 2026 (always in ISO week 1), find its Monday, add `(weekNum - 1) * 7` days.
   - Jan 4, 2026 is a Sunday. Its Monday is Dec 29, 2025. Week 22 Monday = Dec 29 + 21 * 7 = May 25, 2026.
2. Loop from week 22 to week 33 (12 rows).
3. For each week, create a `<tr>` with 8 `<td>`s: week number + 7 day cells.
4. Each day cell gets a `data-date` attribute in ISO format (e.g., `2026-05-25`) and shows the day-of-month number. On the 1st of a month, show the month name too (e.g., "1 Jun").
5. Wrap the rows in a `<table>` with a `<thead>` containing `Wk | Ma | Ti | Ke | To | Pe | La | Su` (Finnish day abbreviations — or `Mon | Tue | Wed | Thu | Fri | Sat | Sun` if you prefer; we'll use Finnish since the user appears Finnish based on "Joensuu" and "Kesäloma").

Actually, let's use Finnish abbreviations: `Vk`, `Ma`, `Ti`, `Ke`, `To`, `Pe`, `La`, `Su`.

**Step 2: Verify in browser**

Open `index.html` in a browser. You should see a table with 12 rows, correct dates for weeks 22–33 of 2026, and day-of-month numbers in each cell.

Verify spot checks:
- Week 22 Monday = May 25
- Week 23 Monday = June 1
- Week 33 Sunday = August 16

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: generate calendar table for weeks 22-33"
```

---

### Task 3: Style the base table

**Files:**
- Modify: `index.html` (the `<style>` block)

**Step 1: Add CSS for the table layout**

Add styles to the `<style>` block:

- `table`: `border-collapse: collapse`, `width: 100%`, `table-layout: fixed`
- `th, td`: border `1px solid #d1d5db`, padding `8px`, `vertical-align: top`, `height: 70px`, `position: relative`
- `th`: `background: #f3f4f6`, `text-align: center`, `font-weight: 600`, `height: auto`
- Week number column (`.week-num`): `width: 40px`, `background: #f9fafb`, `text-align: center`, `font-weight: 600`
- Day number (`.day-number`): `font-size: 12px`, `color: #374151`, positioned top-left
- Month label (`.month-label`): `font-size: 10px`, `color: #6b7280`, `text-transform: uppercase`
- Weekend columns (Sat, Sun): `background: #f9fafb` (very subtle tint)
- Body: `font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`, `margin: 24px`, `background: #fff`
- Title: `font-size: 24px`, `font-weight: 700`, `margin-bottom: 16px`

Also add a `<h1>Kesäloma 2026</h1>` above the calendar div in the HTML.

**Step 2: Verify in browser**

Refresh `index.html`. The table should look clean with visible grid lines, a title, proper spacing, and a subtle weekend tint.

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: style calendar table"
```

---

### Task 4: Load JSON and color cells by kids schedule

**Files:**
- Modify: `index.html` (the `<script>` block)

**Step 1: Add data loading and cell coloring logic**

Refactor the JS so that:
1. `fetch('./data.json')` loads the data.
2. After building the table, iterate over all day cells.
3. For each cell, check its `data-date` against the `kidsSchedule` array:
   - If the date matches a `start` field: apply diagonal gradient (arriving). CSS: `background: linear-gradient(to bottom right, #ef4444 50%, #ffffff 50%)`
   - If the date matches an `end` field: apply inverse diagonal (leaving). CSS: `background: linear-gradient(to bottom right, #ffffff 50%, #ef4444 50%)`
   - If the date is strictly between some period's `start` and `end`: solid red `background: #ef4444`, and set day number text to white for readability.
   - If both start and end match (same day): use start diagonal (arrival takes precedence).
   - Otherwise: white (default).
4. For weekend cells that are white (no kids), preserve the subtle `#f9fafb` tint. Only override the weekend tint if the cell has a kids schedule color.

**Date comparison:** Parse ISO date strings into `Date` objects. Compare using `getTime()` or string comparison (ISO strings sort lexicographically).

**Step 2: Verify in browser**

Refresh. Cells should show:
- Red cells for June 8–14, June 22–28, July 6–12, July 20–26
- Diagonal gradients on the start/end dates of each period
- White cells elsewhere

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: color cells based on kids schedule"
```

---

### Task 5: Render event bars

**Files:**
- Modify: `index.html` (JS + CSS)

**Step 1: Add event bar rendering logic**

After the table is built and colored:

1. Create a `<div id="event-overlay">` container. Position it with `position: relative` as a wrapper around the table, or use `position: absolute` on a container that wraps both the table and overlay.
2. For each event in `data.events`:
   a. Determine the date range: single-day events use `date` for both start and end; multi-day use `start`/`end`.
   b. Clamp the range to weeks 22–33 bounds (May 25 – Aug 16, 2026).
   c. Group consecutive days by week row (since events crossing week boundaries need separate bars per row).
   d. For each row segment, find the `<td>` elements for the first and last day of that segment.
   e. Use `getBoundingClientRect()` to compute the bar's left, width, and top position relative to the overlay container.
   f. Create a `<div>` with the event name, positioned absolutely.
3. Handle stacking: if multiple events overlap on the same day, offset subsequent bars vertically (e.g., each bar is ~20px tall, stack downward).

**Step 2: Add CSS for event bars**

```css
#event-overlay {
  position: relative;
}
.event-bar {
  position: absolute;
  background: #2563eb;
  color: #fff;
  font-size: 11px;
  font-weight: 500;
  padding: 2px 6px;
  border-radius: 3px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  z-index: 10;
  box-shadow: 0 1px 2px rgba(0,0,0,0.15);
  pointer-events: none;
}
```

**Step 3: Handle window resize**

Add a `resize` event listener that recalculates bar positions (since `getBoundingClientRect()` values change on resize). Debounce it with a simple `setTimeout`.

**Step 4: Verify in browser**

Refresh. You should see:
- "Schools end" as a single-day bar on June 6
- "Camping" spanning June 23–25
- "Trip to Joensuu" spanning July 10–14
- "Schools start" on August 12
- Bars should be blue with white text, positioned within the cells

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: render event bars with spanning and stacking"
```

---

### Task 6: Add print styles

**Files:**
- Modify: `index.html` (CSS)

**Step 1: Add print media query**

```css
@media print {
  @page {
    size: A4 landscape;
    margin: 10mm;
  }
  body {
    margin: 0;
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
  }
  table {
    page-break-inside: avoid;
    width: 100%;
  }
}
```

**Step 2: Verify in browser**

Use browser Print Preview (Cmd+P). The calendar should:
- Appear in landscape orientation
- Show all colors (red cells, diagonal gradients, blue event bars)
- Fit within one page
- Have no page breaks mid-table

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add print styles for landscape A4"
```

---

### Task 7: Final polish and edge case handling

**Files:**
- Modify: `index.html`

**Step 1: Handle edge cases**

- Events extending beyond the visible range (before week 22 or after week 33): clamp to visible dates, don't render bars outside the table.
- Ensure the fetch error is handled gracefully: if `data.json` fails to load, show a clear error message in the calendar container (e.g., "Could not load data.json. Make sure the file exists and you're serving the page via a local server or file://").
- Add a small note below the calendar: "Edit data.json and refresh to update" as a reminder.

**Step 2: Add a legend**

Below the calendar, add a simple legend:
- Red square + "Lapset" (Kids with you)
- White square + "Ei lapsia" (No kids)
- Blue bar + "Tapahtuma" (Event)
- Half-diagonal squares for transition days

**Step 3: Verify everything end-to-end**

Open in browser. Check:
- All dates are correct
- Kids schedule colors are correct (including diagonal transitions)
- Event bars are positioned correctly
- Events crossing week boundaries split properly
- Print preview looks good
- Legend is clear

**Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add legend, error handling, and polish"
```

---

## Execution Notes

- All work happens in two files: `index.html` and `data.json`
- To test locally, you may need a simple HTTP server since `fetch` doesn't work with `file://` in some browsers. Use: `python3 -m http.server 8000` and open `http://localhost:8000`
- The JS should handle date math carefully — use `new Date(year, month, day)` with explicit values to avoid timezone issues. Parse ISO date strings by splitting on `-` rather than relying on `Date.parse()`.
