# Implementation Plan: Personal Finance Dashboard

## Overview

Build a locally-run personal finance dashboard with a FastAPI backend and React + Vite + TypeScript frontend. The app parses PDF and CSV bank/credit card statements, auto-categorizes transactions, supports inline review and category editing, and displays a spending pie chart, category breakdown table, and income/savings summary card. Optional session persistence is backed by SQLite. All data stays on the user's machine.

The implementation follows the ten-task sequence from the original plan, moving from scaffold through parsing, categorization, frontend UI, dashboard visualization, persistence, and final polish.

---

## Tasks

- [ ] 1. Project scaffold and dev environment
  - [ ] 1.1 Create the backend project structure
    - Create `backend/` directory with `main.py`, `routers/`, `services/`, `models.py`, `config.py`
    - Add `pyproject.toml` or `requirements.txt` pinning: `fastapi`, `uvicorn[standard]`, `pdfplumber`, `pandas`, `pydantic>=2`, `hypothesis` (for property tests)
    - Implement `GET /health` returning `{"status": "ok"}` with HTTP 200
    - Add CORS middleware in `main.py` allowing `http://localhost:5173`
    - _Requirements: 1.1, 1.2, 1.4_

  - [ ] 1.2 Create the frontend project structure
    - Scaffold with `npm create vite@latest frontend -- --template react-ts`
    - Install dependencies: `recharts`, `axios` (or native fetch wrappers)
    - Create `src/types.ts` with all shared TypeScript interfaces (`Transaction`, `SourceType`, `SessionSummary`, `DateRange`, `AggregatedCategory`, `SummaryTotals`)
    - Render a placeholder page at `http://localhost:5173`
    - _Requirements: 1.3, 1.5_

  - [ ]* 1.3 Write unit tests for the health endpoint
    - Use `pytest` + `httpx` (ASGI test client) to assert `GET /health` returns 200 and `{"status": "ok"}`
    - _Requirements: 1.1_

- [ ] 2. PDF parsing endpoint
  - [ ] 2.1 Implement `services/pdf_parser.py`
    - Write `parse_pdf(file_bytes: bytes, source_type: SourceType) -> UploadResponse`
    - Implement table extraction strategy using `pdfplumber` (`page.extract_tables()`)
    - Implement line-by-line text fallback with date+amount regex heuristics
    - Apply `normalize_amount(raw, source_type)` to every extracted row
    - Set `needs_review=True` for rows missing date, description, or amount
    - Return `raw_text` when zero candidate transactions are found
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

  - [ ] 2.2 Wire `POST /upload/pdf` in `routers/upload.py`
    - Accept `file: UploadFile` and `source_type: str` as form fields
    - Delegate to `parse_pdf`; return `UploadResponse`
    - Return HTTP 400 `{"detail": "Could not read PDF file"}` on `pdfplumber` exceptions
    - _Requirements: 2.1, 2.2, 2.4_

  - [ ]* 2.3 Write property test for amount normalization (Property 2)
    - **Property 2: Amount Normalization by Source Type**
    - **Validates: Requirements 2.5, 3.5, 4.3, 4.4**
    - Use `hypothesis` to generate arbitrary `raw: float` values and assert:
      - `credit_card` source always yields `amount < 0`
      - `bank_account` source preserves the raw sign
    - _Requirements: 2.5, 4.3, 4.4_

  - [ ]* 2.4 Write property test for needs-review flag (Property 6)
    - **Property 6: Needs-Review Flag on Unparseable Rows**
    - **Validates: Requirements 2.3, 3.4**
    - Generate synthetic PDF bytes (or mock `pdfplumber` output) with rows missing date/amount; assert `needs_review=True` on every such row
    - _Requirements: 2.3_

- [ ] 3. CSV parsing endpoint
  - [ ] 3.1 Implement `services/csv_parser.py`
    - Write `parse_csv(file_bytes: bytes, source_type: SourceType) -> UploadResponse`
    - Implement `_detect_columns` using `COLUMN_ALIASES` to map canonical names to actual column headers
    - Handle both single `Amount` column and separate `Debit`/`Credit` columns
    - Apply `normalize_amount` and set `needs_review=True` for rows missing date or amount/debit/credit
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 3.2 Wire `POST /upload/csv` in `routers/upload.py`
    - Accept `file: UploadFile` and `source_type: str`
    - Delegate to `parse_csv`; return `UploadResponse`
    - Return HTTP 400 `{"detail": "Could not read CSV file"}` on `pandas` exceptions
    - _Requirements: 3.1, 3.3_

  - [ ]* 3.3 Write unit tests for CSV column detection
    - Test `_detect_columns` with sample headers: `["Date","Description","Amount"]`, `["Transaction Date","Merchant","Debit","Credit"]`, and a malformed case
    - Assert correct canonical-to-actual mapping in each case
    - _Requirements: 3.2_

- [ ] 4. Checkpoint — Ensure all backend parsing tests pass
  - Run `pytest backend/` and confirm all tests pass before proceeding to categorization.
  - Ask the user if any questions arise about parsing behavior.

- [ ] 5. Auto-categorization engine
  - [ ] 5.1 Implement `config.py` and `categories.json`
    - Write `load_rules(path)`, `load_user_categories(path)`, `merge_categories(defaults, overrides)`, `save_user_categories(path, categories)`
    - Create `categories.json` with default keyword rules covering: Groceries, Dining, Transport, Utilities, Entertainment, Shopping, Health, Travel, Other
    - Wire startup event in `main.py` to load and merge rules into app state
    - _Requirements: 5.5, 5.6, 12.1, 12.2_

  - [ ] 5.2 Implement `services/categorizer.py`
    - Write `categorize(description: str, rules: list[dict], is_income_eligible: bool) -> str`
    - Apply `"Income"` override before keyword matching when `is_income_eligible=True`
    - First-match wins; fall back to `"Other"` if no keyword matches
    - Integrate into `parse_pdf` and `parse_csv` so every returned transaction includes a `category` field
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [ ]* 5.3 Write property test for income override (Property 3)
    - **Property 3: Income Override in Categorization**
    - **Validates: Requirements 5.1, 5.3**
    - Use `hypothesis` to generate arbitrary description strings; assert `categorize(desc, rules, is_income_eligible=True)` always returns `"Income"`
    - _Requirements: 5.3_

  - [ ]* 5.4 Write property test for keyword categorization (Property 4)
    - **Property 4: Keyword Categorization Correctness**
    - **Validates: Requirements 5.1, 5.2**
    - For each rule in the default rules list, generate a description that contains one of its keywords (case-varied); assert the correct category is returned when `is_income_eligible=False`
    - _Requirements: 5.1_

  - [ ]* 5.5 Write property test for unknown-description fallback (Property 5)
    - **Property 5: Unknown Descriptions Default to "Other"**
    - **Validates: Requirements 5.2**
    - Use `hypothesis` to generate strings guaranteed to contain no rule keywords; assert `categorize` returns `"Other"` when `is_income_eligible=False`
    - _Requirements: 5.2_

  - [ ]* 5.6 Write property test for transaction response schema completeness (Property 1)
    - **Property 1: Transaction Response Schema Completeness**
    - **Validates: Requirements 2.2, 3.3, 5.4**
    - Use `hypothesis` to generate synthetic upload payloads; assert every element in the response has all required fields with correct types
    - _Requirements: 2.2, 3.3, 5.4_

- [ ] 6. Checkpoint — Ensure categorization and all backend tests pass
  - Run `pytest backend/` and confirm property tests and unit tests all pass before building the frontend.

- [ ] 7. Frontend file upload UI
  - [ ] 7.1 Implement `src/api/client.ts`
    - Write typed fetch wrappers for: `uploadPdf`, `uploadCsv`, `getCategories`, `postCategories`, `getSessions`, `getSession`, `postSession`
    - _Requirements: 6.4, 11.1, 11.2, 11.3, 12.4_

  - [ ] 7.2 Implement `useTransactions` and `useCategories` hooks
    - `useTransactions`: state `transactions: Transaction[]`, expose `addTransactions`, `updateCategory`, `updateDescription`, `loadSession`
    - `useCategories`: initialize from `GET /categories` on mount; expose `addCategory` which appends and calls `POST /categories`; fall back to hardcoded defaults if the request fails
    - _Requirements: 6.6, 6.7, 7.4, 7.5, 12.3, 12.5_

  - [ ] 7.3 Implement `utils/deduplication.ts`
    - Write `deduplicateTransactions(txns: Transaction[]): Transaction[]` using a `Set<string>` keyed on `"${date}|${description}|${amount}"`
    - _Requirements: 6.7_

  - [ ] 7.4 Implement `UploadZone.tsx`
    - File input accepting `.pdf` and `.csv`, `multiple` attribute enabled
    - Render per-file source type selector (bank account / credit card) after selection, before submit
    - Submit handler iterates files, dispatches to `uploadPdf` or `uploadCsv` per extension, shows spinner during in-flight requests
    - On completion: merge results, deduplicate, call `addTransactions`
    - Display dismissible error banner on upload failure
    - _Requirements: 4.1, 4.2, 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7_

  - [ ]* 7.5 Write property test for transaction deduplication (Property 7)
    - **Property 7: Transaction Deduplication Idempotence**
    - **Validates: Requirements 6.7**
    - Use a JavaScript property test library (e.g., `fast-check`) to generate arbitrary `Transaction[]` arrays with duplicates; assert the output has no duplicate `(date, description, amount)` triples and applying `deduplicateTransactions` again yields the same result
    - _Requirements: 6.7_

- [ ] 8. Transaction review table with inline category editing
  - [ ] 8.1 Implement `TransactionTable.tsx`
    - Sortable by date, description, amount, category (toggle asc/desc on header click)
    - Rows with `needs_review=true` get CSS class `review-row` (yellow background)
    - Category cell: `<select>` populated from `categories`; `onChange` calls `updateCategory(id, value)`
    - Description cell for review rows: editable `<input>` with a confirm button that calls `updateDescription(id, value)` and clears `needs_review`
    - "Add Category" control: text input + button that calls `addCategory(name)`
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6_

  - [ ]* 8.2 Write unit tests for `TransactionTable.tsx`
    - Render with mock data including a `needs_review=true` row; assert yellow highlight class is applied
    - Simulate dropdown change; assert `updateCategory` called with correct args
    - Simulate description edit + confirm; assert `updateDescription` called and `needs_review` cleared
    - _Requirements: 7.2, 7.3, 7.4, 7.6_

- [ ] 9. Dashboard — pie chart and spending breakdown
  - [ ] 9.1 Implement `useDateFilter` hook
    - State `dateRange: DateRange`; derive `filteredTransactions` from `transactions + dateRange`
    - `filterByDateRange`: ISO 8601 string comparison (`t.date >= start && t.date <= end`)
    - Initialize `dateRange` to `(min(t.date), max(t.date))` when transactions first load
    - _Requirements: 8.1, 8.2, 8.6_

  - [ ] 9.2 Implement `utils/aggregation.ts`
    - Write `aggregateByCategory(txns: Transaction[]): AggregatedCategory[]` — excludes Income, computes per-category totals and percentages
    - Write `computeSummary(txns: Transaction[]): SummaryTotals` — income sum, absolute spending sum, savings delta
    - _Requirements: 9.1, 9.2, 9.3, 10.2, 10.3, 10.4_

  - [ ] 9.3 Implement `PieChartView.tsx`, `CategoryBreakdown.tsx`, and `Dashboard.tsx`
    - `PieChartView`: Recharts `<PieChart>` + `<Pie>` + `<Tooltip>` consuming `AggregatedCategory[]`
    - `CategoryBreakdown`: `<table>` with columns Category, Total ($), Percentage (%)
    - `Dashboard`: wraps date range picker inputs + `PieChartView` + `CategoryBreakdown` + `SavingsSummaryCard`; passes `filteredTransactions` to each child; reacts to `dateRange` changes
    - _Requirements: 8.3, 8.4, 8.5, 9.1, 9.2, 9.3, 9.4_

  - [ ]* 9.4 Write property test for date range filter (Property 8)
    - **Property 8: Date Range Filter Completeness and Exclusivity**
    - **Validates: Requirements 8.2, 8.3, 8.4, 8.5**
    - Use `fast-check` to generate arbitrary transaction lists and date ranges; assert the filtered result contains exactly transactions whose `date` falls within `[start, end]`
    - _Requirements: 8.2_

  - [ ]* 9.5 Write property test for date range initialization (Property 9)
    - **Property 9: Date Range Picker Initialization Covers Full Span**
    - **Validates: Requirements 8.6**
    - Generate arbitrary non-empty `Transaction[]`; assert initialized `dateRange.start == min(t.date)` and `dateRange.end == max(t.date)`
    - _Requirements: 8.6_

  - [ ]* 9.6 Write property test for category aggregation (Property 10)
    - **Property 10: Category Aggregation Totals Are Correct**
    - **Validates: Requirements 9.1, 9.3**
    - Use `fast-check` to generate a transaction list; assert each `total` equals sum of `|amount|` for that category, and `percentage == (total / totalSpending) * 100`
    - _Requirements: 9.1, 9.3_

  - [ ]* 9.7 Write property test for Income exclusion from aggregation (Property 11)
    - **Property 11: Income Category Excluded from Spending Aggregation**
    - **Validates: Requirements 9.2**
    - Generate lists containing Income-category transactions; assert no Income slice appears in `aggregateByCategory` output
    - _Requirements: 9.2_

- [ ] 10. Income and savings summary card
  - [ ] 10.1 Implement `SavingsSummaryCard.tsx`
    - Accept `SummaryTotals` as props; display `income`, `spending`, and `savings` as three distinct values
    - Render savings in green when `savings > 0`, red when `savings <= 0`
    - _Requirements: 10.1, 10.5, 10.6_

  - [ ] 10.2 Wire `SavingsSummaryCard` into `Dashboard.tsx`
    - Pass `computeSummary(filteredTransactions)` to `SavingsSummaryCard`
    - Confirm reactive updates when `filteredTransactions` changes (category edit in table → card updates)
    - _Requirements: 10.7_

  - [ ]* 10.3 Write property test for summary totals arithmetic (Property 12)
    - **Property 12: Summary Totals Arithmetic Correctness**
    - **Validates: Requirements 10.2, 10.3, 10.4**
    - Use `fast-check` to generate transaction lists; assert `computeSummary` satisfies `income`, `spending`, and `savings = income - spending` identities
    - _Requirements: 10.2, 10.3, 10.4_

  - [ ]* 10.4 Write property test for savings color indicator (Property 13)
    - **Property 13: Savings Color Indicator**
    - **Validates: Requirements 10.5, 10.6**
    - Render `SavingsSummaryCard` with generated `SummaryTotals`; assert green class when `savings > 0`, red class when `savings <= 0`
    - _Requirements: 10.5, 10.6_

- [ ] 11. Checkpoint — Ensure all frontend tests pass
  - Run `npm test -- --run` (or `vitest run`) from `frontend/` and confirm all tests pass before implementing persistence.

- [ ] 12. Optional session persistence
  - [ ] 12.1 Implement `services/persistence.py`
    - Write `init_db(db_path)` to create `sessions` and `transactions` tables if not exist (SQLite schema from design)
    - Write `save_session(name, transactions) -> int`, `list_sessions() -> list[SessionSummary]`, `get_session(id) -> SessionDetail | None`
    - Call `init_db` in `main.py` startup event
    - _Requirements: 11.1, 11.2, 11.3, 11.7_

  - [ ] 12.2 Wire session endpoints in `routers/sessions.py`
    - `POST /sessions` → `save_session`; return 201 with `SessionSummary`
    - `GET /sessions` → `list_sessions`
    - `GET /sessions/{id}` → `get_session`; return 404 `{"detail": "Session not found"}` if missing
    - _Requirements: 11.1, 11.2, 11.3_

  - [ ] 12.3 Implement `SessionManager.tsx`
    - "Save Session" button: opens a name-prompt modal, calls `postSession`, shows success/error feedback
    - "Load Past Session" dropdown: fetches `GET /sessions` on render, on select calls `getSession(id)` then `loadSession(txns)`
    - Session load errors show an error modal with a "Try again" option
    - _Requirements: 11.4, 11.5, 11.6_

  - [ ]* 12.4 Write property test for session round-trip fidelity (Property 14)
    - **Property 14: Session Round-Trip Fidelity**
    - **Validates: Requirements 11.1, 11.3, 11.6**
    - Use `hypothesis` to generate arbitrary `Transaction` lists; save via `save_session`, load via `get_session`, assert all fields are identical to originals
    - _Requirements: 11.1, 11.3, 11.6_

- [ ] 13. Polish, category customization persistence, and README
  - [ ] 13.1 Wire `GET /categories` and `POST /categories` in `routers/categories.py`
    - `GET /categories` returns current merged category list from app state
    - `POST /categories` validates the incoming list, calls `save_user_categories`, updates app state
    - _Requirements: 12.1, 12.4_

  - [ ] 13.2 Implement user category merge precedence on startup
    - Load `user_categories.json` in `main.py` startup; prepend user rules to default rules so user-defined keywords override defaults
    - Create `user_categories.json` with empty `rules` and `extra_categories` if it does not yet exist
    - _Requirements: 12.2, 12.3_

  - [ ]* 13.3 Write property test for user category merge precedence (Property 15)
    - **Property 15: User Category Merge Precedence**
    - **Validates: Requirements 12.2**
    - Use `hypothesis` to generate keyword overlaps between default and user rules; assert `merge_categories` always returns the user-defined category for the overlapping keyword
    - _Requirements: 12.2_

  - [ ] 13.4 Create `README.md` at repo root
    - Document prerequisites (Python 3.11+, Node 18+)
    - Provide step-by-step install and run instructions for both backend and frontend
    - Explain how to add custom categorization rules to `categories.json` and `user_categories.json`
    - _Requirements: 1.4, 1.5_

- [ ] 14. Final checkpoint — Full integration verification
  - Run `pytest backend/` and `vitest run` (or `npm test -- --run`) from `frontend/`; confirm all tests pass.
  - Ensure all tasks pass, ask the user if questions arise.

---

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP build
- Each task references specific requirements for full traceability
- Checkpoints (tasks 4, 6, 11, 14) ensure incremental validation at meaningful milestones
- Property tests use `hypothesis` (Python) and `fast-check` (TypeScript/JavaScript) to validate universal correctness guarantees
- Unit tests validate specific examples and edge cases
- The backend is startable with `uvicorn main:app --reload` from `backend/`
- The frontend is startable with `npm run dev` from `frontend/`

---

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["1.3", "2.1", "7.1"] },
    { "id": 2, "tasks": ["2.2", "3.1", "5.1", "7.2", "7.3"] },
    { "id": 3, "tasks": ["2.3", "2.4", "3.2", "5.2", "7.4"] },
    { "id": 4, "tasks": ["3.3", "5.3", "5.4", "5.5", "5.6", "7.5"] },
    { "id": 5, "tasks": ["8.1", "9.1", "9.2"] },
    { "id": 6, "tasks": ["8.2", "9.3", "10.1"] },
    { "id": 7, "tasks": ["9.4", "9.5", "9.6", "9.7", "10.2"] },
    { "id": 8, "tasks": ["10.3", "10.4", "12.1"] },
    { "id": 9, "tasks": ["12.2", "12.3"] },
    { "id": 10, "tasks": ["12.4", "13.1", "13.2"] },
    { "id": 11, "tasks": ["13.3", "13.4"] }
  ]
}
```
