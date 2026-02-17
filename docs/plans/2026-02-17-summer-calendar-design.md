# Summer Vacation Calendar — Design

## Overview

A self-contained HTML calendar for summer 2026 (weeks 22–33) that shows kids custody schedule and events. Data lives in a separate JSON file for easy hand-editing. No dependencies, no build step.

## File Structure

```
loma/
  index.html    — HTML + CSS + JS, all inline
  data.json     — calendar data
```

## JSON Data Format

```json
{
  "kidsSchedule": [
    { "start": "2026-06-01", "end": "2026-06-07" }
  ],
  "events": [
    { "name": "Schools end", "date": "2026-06-06" },
    { "name": "Trip to Joensuu", "start": "2026-07-10", "end": "2026-07-14" }
  ]
}
```

- **kidsSchedule**: Array of periods. `start` = first full day with kids, `end` = last full day.
- **events**: Array of events. Single-day uses `date`, multi-day uses `start`/`end`.

## Calendar Table Layout

- 12 rows (weeks 22–33), 8 columns (week number + Mon–Sun)
- Each cell shows day-of-month number in top-left corner
- 1st of each month shows month name (e.g., "1 Jul")
- Week number column is narrow, neutral gray background
- Header row (Mon–Sun) in light gray

## Cell Coloring (Kids Schedule)

- **No kids**: White (`#ffffff`)
- **Kids with you**: Soft red (`#ef4444`)
- **Start day (arriving)**: `linear-gradient(to bottom right, #ef4444 50%, #ffffff 50%)` — top-left red, bottom-right white
- **End day (leaving)**: `linear-gradient(to bottom right, #ffffff 50%, #ef4444 50%)` — top-left white, bottom-right red
- Days between start and end (exclusive of boundaries) are fully red

## Event Bars

- Absolutely positioned `<div>`s in an overlay container on top of the table
- Blue/teal bar (`#2563eb`) with white text, rounded corners, subtle shadow
- Positioned below the day number so they don't overlap it
- Multi-day bars span across cells; events crossing week boundaries split into separate bar segments per row
- Multiple events on the same day stack vertically

## Styling

- System sans-serif font stack
- Light grid lines between cells
- Weekend columns (Sat, Sun) with subtle background tint
- Clean, minimal design

## Print Support

- `@media print` with landscape orientation
- Table fits to page width, no mid-table page breaks
- Colors preserved (`-webkit-print-color-adjust: exact`, `print-color-adjust: exact`)

## How It Works

1. Open `index.html` in a browser
2. JS fetches `data.json` via `fetch('./data.json')`
3. JS computes dates for weeks 22–33 of 2026, builds the table DOM
4. Each cell is checked against kids schedule periods; appropriate background applied
5. Event bars are positioned in a second pass using `getBoundingClientRect()` relative to table cells
6. Edit `data.json`, refresh browser to see changes

## Edge Cases

- Same-day start+end: show start diagonal (arrival takes precedence)
- Events extending beyond weeks 22–33: clipped to visible range
- Events crossing week boundaries: split into per-row segments
