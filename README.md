# Campus Cleanliness Reporter

StudentLife Hack · Project #42 · Environment & Sustainability

Record cleanliness reports by location, and automatically surface the **recurring problem areas**.
Two front-ends share one core: a **terminal menu** and a modern **NiceGUI web app**.

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt    # nicegui + matplotlib (Python 3.10+)

python main.py                     # terminal menu
python main.py --gui               # web UI at http://localhost:8080
python main.py --reset-sample      # restore the 48-record demo dataset, then start
python -m unittest discover -s tests -t .     # run the test suite
```

The core app uses only the standard library; Matplotlib is needed for charts and NiceGUI only for `--gui`.
If either is missing the app tells you and carries on (text summary instead of charts; terminal instead of GUI).

## Brief requirements → where they live

| Requirement | Implementation |
|---|---|
| Interactive terminal interface | `ccr/cli.py` – numbered menu, ANSI colours, paginated tables, guided prompts |
| Defensive input validation | `ccr/validation.py` (one set of validators shared by CLI, GUI and importer) + loop-until-valid wrappers in `cli.py` (`ask`, `ask_choice`, `ask_yes_no`, `ask_id`) |
| Core logic: record by location, summarise recurring areas | `ccr/logic.py` – `ReportStore`, `build_area_stats`, `recurring_areas` |
| Local persistence (JSON/CSV) | `ccr/storage.py` – atomic writes, schema checks, auto-recovery from missing/corrupt files |
| Query & search | `ReportStore.search` – keyword (multi-word AND) + area, status, issue, rating range, date range |
| Executive summary | `ccr/summary.py` – totals, averages, status indicator, distributions, weekly trend, key trends |
| Visual plotting | `ccr/charts.py` – trend, per-location, distribution, status donut (PNG) |
| Markdown / TXT / CSV export | `ccr/export.py` |
| Threshold warnings | `ccr/alerts.py` |
| GUI | `ccr/gui.py` – NiceGUI, 6 pages, dark mode |
| Bulk CSV import + row error log | `ccr/importer.py` → `exports/import_errors.log` |

## Data model

`id, date (YYYY-MM-DD), location, area_type, rating (1-5), issue_type, description (≤300), reporter, status`

* Area types: Classroom, Library, Cafeteria, Restroom, Hostel, Lab, Corridor, Outdoor
* Issue types: None, Litter, Overflowing bin, Spill, Odor, Missing supplies, Graffiti
* Status: Open, In Progress, Resolved (if left blank: *Resolved* for rating ≥ 4 with no issue, otherwise *Open*)

## How "recurring area" is decided

Reports are grouped by location (case-insensitive). Inside the look-back window (default 30 days) a location is **recurring** when either:

1. it has at least **3 problem reports** (rating ≤ 3), or
2. it has **2+ reports** and an **average rating ≤ 2.5**.

Each flagged area shows count, average, most common issue, last reported date, open items and a **trend**
(improving / stable / worsening – earlier half of its reports vs later half) plus the reason(s) it was flagged.
Window, minimum count and average limit are adjustable in both front-ends.

## Threshold warnings

| Code | Level | Trigger |
|---|---|---|
| `CRITICAL_RATING` | critical (1) / warning (2) | unresolved report rated 1–2 |
| `OVERDUE` | warning; critical after 14 days | unresolved for more than 3 days |
| `LIMIT_BREACH` | critical | 3+ unresolved critical reports at one location |
| `ANOMALY` | info | rating ≥ 4 with an issue, rating ≤ 2 with no issue, same-day possible duplicates |

## Validation rules (examples)

Rating must be a whole number 1–5 (rejects blank, text, `3.5`, `0`, `6`) · date must be a real `YYYY-MM-DD` date, not in the future ·
location 2–60 chars from a safe character set (blocks `<script>` etc.) · description ≤ 300 chars · reporter name letters only ·
area/issue/status chosen by name **or number**. The GUI shows these messages live under each field.

## Persistence & recovery

* JSON file `data/reports.json` (`{"schema_version": 1, "reports": [...]}`); pass `--data file.csv` to use CSV storage instead.
* Writes go to a temp file then `os.replace` – a crash never leaves a half-written file.
* Missing file → a clean template is created. Corrupt / wrong-shape file → copied to `reports.corrupt-<timestamp>.json`, then a clean file is started.
* Individual invalid records are skipped and reported at start-up instead of aborting the load.
* CSV export neutralises spreadsheet formula injection (cells starting `= + - @` get a leading `'`); import reverses it.

## Sample data

`scripts/generate_sample_data.py [--today YYYY-MM-DD]` regenerates the demo files relative to a date:

* `data/sample_reports.json` / `.csv` – 48 records: five hotspots, calm locations, and edge cases
  (rating 1 and 5, a 300-character description, same-day duplicate, rating/issue mismatches, `&` `'` `( )` in names, a report dated today, the oldest record 44 days back)
* `data/reports.json` – the working copy (initially identical)
* `data/bad_import_sample.csv` – 2 good rows + 10 deliberately bad rows (wrong date format, future date, rating 7, rating "abc", blank location, unknown area, illegal characters, 320-char description, missing rating, exact duplicate)

Regenerate when the dates start to look old, so the "last 30 days" and "overdue" logic has fresh data.

## Demo script (matches section 9 of the brief)

1. `python main.py --reset-sample` → branded welcome screen, warning count on start-up.
2. Menu **1**: add a report; type a bad date (`31/12/2026`), rating `9`, then `abc`, then a blank location – each is rejected with a message and re-asked.
3. Menu **6** (recurring areas), **7** (executive summary), **8** (threshold warnings).
4. Menu **0** to exit, run `python main.py` again → your new record is still there (**persistence**).
5. Menu **9** (charts) and **10** (export all three formats) → files appear in `exports/`.
6. Menu **11** with `data/bad_import_sample.csv` → 2 imported, 10 rejected, see `exports/import_errors.log`.
7. `python main.py --gui` → same data in the web UI: dashboard, live form validation, filterable table, analytics charts, upload the bad CSV.

## Project layout

```
main.py                  launcher (--cli / --gui / --data / --reset-sample / --port)
ccr/models.py            Report dataclass + constants
ccr/validation.py        validators, build_report()
ccr/storage.py           JSON/CSV persistence + recovery
ccr/importer.py          CSV bulk import + error log
ccr/logic.py             ReportStore, search, recurring-area engine
ccr/alerts.py            threshold warnings
ccr/summary.py           executive summary
ccr/tables.py            fixed-width tables, pagination
ccr/charts.py            Matplotlib charts
ccr/export.py            Markdown / TXT / CSV export
ccr/cli.py               terminal UI
ccr/gui.py               NiceGUI UI
data/  exports/  scripts/  tests/
```

## Tests

`python -m unittest discover -s tests -t .` – validation, storage recovery, recurring-area logic, importer error log,
alerts, summary, exports, charts fallback, scripted CLI sessions with bad input, and a GUI smoke test that runs every
NiceGUI page/handler against a stub of NiceGUI (so it works without NiceGUI installed).
