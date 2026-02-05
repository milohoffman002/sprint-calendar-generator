# Sprint Calendar Generator 📅

A minimalist web tool for generating agile sprint calendars. Plan your entire year of sprints with customizable start days, sprint lengths, and fiscal year alignment.

## Why

Agile teams need clear sprint boundaries for planning. This tool generates a complete annual sprint calendar organized by quarters — no spreadsheets, no manual date counting. Just set your parameters and get a clean, exportable sprint schedule.

## Features

- **Customizable Sprint Length** — Set any duration from 1-52 weeks (default: 2 weeks)
- **Flexible Start Day** — Choose which day of the week sprints begin (default: Wednesday)
- **Year Selection** — Generate calendars for any year (default: 2026)
- **Starting Week Offset** — Adjust when sprints begin:
  - `-1` = Last week of December (sprints start in previous year)
  - `1-3` = 1st, 2nd, or 3rd week of January
- **Fiscal Year Support** — Toggle fiscal year mode and set which calendar quarter maps to FY Q1
- **Quarter Organization** — Sprints grouped by Q1, Q2, Q3, Q4 (calendar or fiscal)
- **Export to TXT** — Download your sprint calendar as a text file
- **Instant Generation** — Calendar updates in real-time as you adjust settings

## Quick Start

**Option 1: Open directly**
```bash
open index.html
```

**Option 2: Serve locally**
```bash
npx serve .
# Then open http://localhost:3000
```

## Usage

1. **Set your parameters:**
   - Sprint Length: How many weeks per sprint
   - Start Day: Which day of the week sprints begin
   - Year: The calendar year to generate
   - Starting Week: Offset for when sprints begin (-1 to 3)

2. **Enable Fiscal Year (optional):**
   - Check "Fiscal Year" box to show fiscal quarter dropdown
   - Select "Starting Quarter" to map calendar quarters to fiscal quarters
   - Example: Starting Quarter = Q3 means FY Q1 = July-Sept

3. **View your calendar:**
   - Four quarter cards display your sprints
   - Calendar mode: `Q1 (Jan-Mar)` → `26.01 (1/14 - 1/27)`
   - Fiscal mode: `FY26.Q1 (Jul-Sep)` → `26.01 (7/1 - 7/14)`

4. **Export:**
   - Click "Export Calendar" to download `2026.txt`

## Example Outputs

**Calendar Year (default):**
```
Q1 (Jan - Mar)
26.01 (1/14 - 1/27)
26.02 (1/27 - 2/10)
26.03 (2/10 - 2/24)
...
```

**Fiscal Year (Starting Quarter = Q3):**
```
FY26.Q1 (Jul - Sep)
26.01 (7/1 - 7/14)
26.02 (7/14 - 7/28)
...

FY26.Q2 (Oct - Dec)
26.07 (10/7 - 10/20)
...

FY26.Q3 (Jan - Mar)
26.14 (1/13 - 1/26)
...

FY26.Q4 (Apr - Jun)
26.20 (4/7 - 4/20)
...
```

## Philosophy

- **Single file** — Everything in one HTML file, zero dependencies
- **No backend** — Runs entirely in the browser
- **Dark mode** — Easy on the eyes for planning sessions
- **Instant feedback** — See changes immediately

## Roadmap

- [ ] iCal/ICS export for calendar apps
- [ ] Sprint naming customization
- [ ] Holiday exclusion options
- [ ] Team velocity tracking integration
