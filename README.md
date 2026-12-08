<p align="center">
  <img src="docs/images/banner.png" alt="Automation scripts - a cross-drive file librarian and a Google Sheets expense tracker" width="100%" />
</p>

<p align="center">
  <img src="docs/images/badges/python-3776ab-6af2d5.svg" alt="Python" />
  <img src="docs/images/badges/sqlite-003b57-d9baa5.svg" alt="SQLite" />
  <img src="docs/images/badges/windows-0078d4-cd3611.svg" alt="Windows" />
  <img src="docs/images/badges/apps-script-4285f4-f6ee80.svg" alt="Google Apps Script" />
  <img src="docs/images/badges/google-sheets-34a853-4c2951.svg" alt="Google Sheets" />
</p>

Two automation tools built for day-to-day personal productivity. **Librarian** is a Python command-line tool that catalogs files across every local and cloud-synced drive on a Windows PC, finds them by keyword from that catalog, and tidies loose downloads through a reviewed plan that can be undone. **Expense Tracker** is a Google Apps Script project bound to a Google Sheets budget: a quick-entry sidebar, budget checks as you type, a monthly budget report, month-end closing and a daily email summary. The interfaces are in Thai. Every name, path and amount in the screenshots is fictional.

The source code is private. This repository presents the project: what it does, how it is built, and screenshots.

## Screenshots

<table>
  <tr>
    <td colspan="2"><img src="docs/images/librarian-find.png" alt="Librarian: scanning four folders into the catalog, then finding invoices ranked by relevance with duplicate copies grouped" /></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/images/librarian-plan.png" alt="Librarian: the pile report of loose downloads with installer, duplicate and personal-data flags, then a dry run of a filing plan that refuses two unsafe moves" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Librarian output on a fictional folder tree</sub></td>
  </tr>
  <tr>
    <td width="50%" rowspan="2"><img src="docs/images/report.png" alt="Expense Tracker: monthly report of budget against actual spending, with over-budget and unbudgeted categories highlighted" /></td>
    <td width="50%"><img src="docs/images/sidebar-expense.png" alt="Expense Tracker sidebar: an expense saved with an instant budget check" width="300" /></td>
  </tr>
  <tr>
    <td><img src="docs/images/sidebar-invest.png" alt="Expense Tracker sidebar: savings and investment entry with buy or sell and a portfolio" width="300" /></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Expense Tracker report and Quick Add sidebar with fictional data</sub></td>
  </tr>
</table>

## Librarian

A command-line "librarian" for a Windows PC with several drives and Google Drive folders. It answers "where did I put that file?" across all of them, and keeps Downloads, the desktop and a notes inbox from piling up, without ever moving or deleting anything that was not reviewed first.

### Features

| Command | What it does |
|---|---|
| `scan` | Walks every configured root into a SQLite catalog, skipping build and system folders, junctions and symbolic links; slow cloud folders are rescanned on a longer interval |
| `find` | Keyword search over the whole catalog in Thai or English, with filters for extension, date and drive; ranks by name match, exact title and recency, pushes backup folders and loose downloads down, and folds identical copies into one result; plain, Markdown link or JSON output |
| `tag` | Saves your own words for a file so it can be found by them later; tags follow the file when it moves |
| `touch` | Updates the catalog for specific paths right away, without a full scan |
| `pile` | Lists what is waiting in Downloads, the desktop and the notes inbox with age and size, and flags installers, unfinished downloads, already-extracted archives, copies by name and exact duplicates by content hash |
| `apply` | Runs a filing plan of move, rename and trash steps; a dry run by default and real changes only with an explicit approval flag; every applied step is logged |
| `undo` | Reverses a whole applied batch from the log |
| `audit-index` | Checks the notes index file for dead paths and for folders that are not listed |
| `nudge` | Prints a one-line reminder when the piles pass a threshold and starts a background scan when the catalog is stale |
| `selftest` | Builds a throwaway folder tree and runs 40 checks covering search, tags, piles, apply, undo and the Recycle Bin rules |

### Highlights

- **Safety rules before every move.** A plan step is refused if it would overwrite a file, move a folder into itself, touch a configured no-move zone such as shared drives, or bring a file flagged as personal data into the notes vault. A folder counts as personal data when anything inside it matches the rules, which catches extracted archives.
- **Deletion only through the Recycle Bin, and only when it is safe.** "Trash" uses the Windows Shell API with undo enabled, only on NTFS volumes. Before a batch it reads each drive's Recycle Bin size limit and "delete immediately" setting, and refuses items that would overflow the bin, because Windows would otherwise silently and permanently purge older items to make room.
- **Search that never goes blank during a long scan.** Each root is scanned into a staging table and swapped in with one transaction, so searches keep returning the previous results while a multi-hour cloud folder scan runs. A lock file with a heartbeat prevents two scans at once and recovers from a crashed scan.
- **Thai-aware matching.** File names and queries are Unicode-normalised and case-folded, multi-word queries fall back from AND to OR when nothing matches, and punctuation differences such as `visitor-badge` and `visitor badge` count as the same title.
- **Standard library only.** Python's `sqlite3`, `ctypes` and `winreg` cover the catalog, the Windows Shell and Recycle Bin calls, and the registry settings, so the tool needs no installation beyond Python.

### Architecture

```mermaid
flowchart LR
    CFG["Settings<br/>roots, no-move zones,<br/>personal-data rules"] --> SCAN["scan"]
    SCAN --> DB[("SQLite catalog")]
    DB --> FIND["find"]
    TAGS["Tags"] --> FIND
    PILE["pile<br/>Downloads, desktop, inbox"] --> PLAN["Filing plan<br/>reviewed by a person"]
    PLAN --> APPLY["apply<br/>dry run, then approved"]
    APPLY --> FS["File system<br/>and Recycle Bin"]
    APPLY --> LOG[("Move log")]
    APPLY --> DB
    LOG --> UNDO["undo"]
    UNDO --> FS
```

Main parts:

- **Settings:** the drives and folders to catalog, folders to skip, slow cloud roots, no-move zones, personal-data folders and file-name patterns, and reminder thresholds
- **Catalog:** the scanner, the SQLite store and instant single-path updates
- **Search:** query building, ranking, duplicate grouping and tags
- **Filing:** pile detection, plan checks, Recycle Bin budget, move log and undo
- **Notes vault upkeep:** keeps paths in the notes index in step with moves and audits it

## Expense Tracker

An Apps Script project bound to a personal budget spreadsheet. The spreadsheet keeps a transaction log, a category list, a yearly plan with a budget per category per month, and dashboards built with formulas. The script adds fast entry, checks and reports on top of it.

### Features

| Area | What it does |
|---|---|
| Menu | Adds an Expense Tracker menu to the spreadsheet with all the actions below |
| Quick Add sidebar | Enter income, expense, or savings and investment; categories change with the type; investments record buy or sell and the portfolio; after saving it shows how much of that category's monthly budget is used and left |
| Budget alert while typing | When an expense is typed straight into the transaction sheet, a toast warns if the category is over budget or has no budget yet |
| Monthly report | Budget against actual for every category of expenses, savings and income, with percentage and remaining amount; lists over-budget categories and spending that has no budget |
| Go to current month | Moves the dashboard and year tab selectors to the current month in one click |
| Close the month | Finds unused budget in the categories marked "save if unused", asks for confirmation and records it as savings on the last day of the month, then shows the report |
| Health check | Trims stray spaces in category names, adds planned categories missing from the dropdown list, extends data validation, and reports unknown categories, likely duplicate entries, unsorted rows, a missing year tab and stale data |
| Daily email | Optional time-based trigger that emails the monthly report every evening and puts an over-budget warning in the subject |
| Web API | A token-protected JSON endpoint to check the connection, read the report or recent rows, add one or up to 100 transactions, edit a row, set a budget, correct dates over a range of rows and close the month (dry run unless confirmed), so other tools can work with the sheet without editor access |

### Highlights

- **Timezone-safe dates.** Dates are created at noon in the spreadsheet's own timezone and months are grouped with the spreadsheet timezone, which fixed entries that used to land on the previous day or slip into the next month when the script and sheet timezones differed.
- **Layout in one settings block.** Sheet names, the plan's first month column, the 14-column stride per year and the row range of each section are kept in a single configuration object, so the budget lookup works out the right cell for any category, year and month.
- **Budget rules enforced by the tool.** Leftover money in selected categories goes to savings at month end instead of rolling over, and the report reminds the user to cover overspending from other categories in the same month.
- **Guarded web access.** Every API call must carry a token kept in Script Properties, month closing and bulk date corrections return a dry run unless confirmed, and bulk writes are capped per request.

### Sheet layout it expects

| Tab | Contents |
|---|---|
| Transactions | One row per entry: date, type (income, expense, savings and investment), description or buy and sell, category, amount, portfolio |
| Categories | Category name and its type; feeds the dropdowns |
| Projects | List of savings and investment portfolios |
| Plan | Category rows grouped into income, expense and investment sections, with one column per month and a total column for each year |
| Overall and one tab per year | Formula dashboards with a year and month selector |

### Architecture

```mermaid
flowchart LR
    U["User in Google Sheets"] --> MENU["Custom menu"]
    MENU --> SB["Quick Add sidebar<br/>HTML Service"]
    MENU --> ACT["Report, close month,<br/>health check, current month"]
    SB -- "google.script.run" --> CORE["Script core<br/>budget lookup, monthly totals"]
    ACT --> CORE
    EDIT["onEdit trigger"] --> CORE
    TRIG["Daily time trigger"] --> MAIL["Email summary"]
    MAIL --> CORE
    API["Web API<br/>token check"] --> CORE
    CORE --> SHEET[("Spreadsheet<br/>Transactions, Categories,<br/>Plan, dashboards")]
```

## Tech stack

- **Librarian:** Python 3 standard library (`sqlite3`, `argparse`, `ctypes`, `winreg`, `hashlib`), Windows Shell API for the Recycle Bin
- **Expense Tracker:** Google Apps Script (`SpreadsheetApp`, `HtmlService`, `ScriptApp` triggers, `MailApp`, `PropertiesService`), HTML, CSS and JavaScript for the sidebar, Google Sheets formulas for the dashboards

## Notes

Screenshots use fictional files, categories and amounts. Folder paths in the Librarian screenshots were shortened to `C:\Users\demo`.

## Author

Built by **Waramet Densaimat** ([@MIDBEER](https://github.com/MIDBEER)).
