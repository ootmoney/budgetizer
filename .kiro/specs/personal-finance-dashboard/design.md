# Design Document

## Personal Finance Dashboard

---

## Overview

A locally-run, single-user web application that parses PDF and CSV bank/credit card statements, auto-categorizes transactions, allows manual review and correction, and displays a spending breakdown with a pie chart and an income/savings summary. All data remains on the user's machine.

The system follows a clean client-server split: a **FastAPI backend** (Python) handles all file parsing, categorization, and persistence; a **React + Vite + TypeScript frontend** handles all user interaction and visualization.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        User's Machine                       │
│                                                             │
│  ┌───────────────────┐      HTTP/JSON      ┌─────────────┐  │
│  │  Browser          │ ◄──────────────────► │  FastAPI    │  │
│  │  localhost:5173   │                     │  Backend    │  │
│  │                   │                     │  :8000      │  │
│  │  React + Vite     │                     │             │  │
│  │  TypeScript       │                     │  pdfplumber │  │
│  │  Recharts         │                     │  pandas     │  │
│  └───────────────────┘                     │  sqlite3    │  │
│                                            └──────┬──────┘  │
│                                                   │         │
│                                    ┌──────────────▼──────┐  │
│                                    │  Local Filesystem   │  │
│                                    │  categories.json    │  │
│                                    │  user_categories.json│ │
│                                    │  budgetizer.db      │  │
│                                    └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Directory Layout

```
Budgetizer/
├── backend/
│   ├── main.py                  # FastAPI app, route registration, CORS, startup
│   ├── routers/
│   │   ├── upload.py            # /upload/pdf, /upload/csv
│   │   ├── sessions.py          # /sessions CRUD
│   │   └── categories.py        # /categories GET/POST
│   ├── services/
│   │   ├── pdf_parser.py        # pdfplumber extraction logic
│   │   ├── csv_parser.py        # pandas-based CSV normalizer
│   │   ├── categorizer.py       # keyword-matching categorizer
│   │   └── persistence.py       # SQLite session storage
│   ├── models.py                # Pydantic request/response models
│   ├── config.py                # Rules file loading, category merging
│   ├── categories.json          # Default keyword-to-category rules
│   ├── user_categories.json     # User overrides (created on first save)
│   └── budgetizer.db            # SQLite database (created on first save)
├── frontend/
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── api/
│   │   │   └── client.ts        # Typed fetch wrappers for all endpoints
│   │   ├── components/
│   │   │   ├── UploadZone.tsx   # Drag-and-drop + file picker + source type selector
│   │   │   ├── TransactionTable.tsx  # Sortable editable transaction table
│   │   │   ├── Dashboard.tsx    # Date picker + pie chart + breakdown + summary
│   │   │   ├── PieChartView.tsx # Recharts PieChart wrapper
│   │   │   ├── CategoryBreakdown.tsx # Category totals table
│   │   │   ├── SavingsSummaryCard.tsx # Income/spending/savings display
│   │   │   └── SessionManager.tsx    # Save/load session controls
│   │   ├── hooks/
│   │   │   ├── useTransactions.ts    # Transaction list state + operations
│   │   │   ├── useCategories.ts      # Category list state + persistence
│   │   │   └── useDateFilter.ts      # Date range filter logic
│   │   ├── utils/
│   │   │   ├── deduplication.ts      # Transaction dedup by (date, description, amount)
│   │   │   ├── aggregation.ts        # Category totals, income/spending calculation
│   │   │   └── dateUtils.ts          # Date range comparison helpers
│   │   └── types.ts             # Shared TypeScript interfaces
│   ├── vite.config.ts
│   └── package.json
└── README.md
```


---

## Data Models

### Backend Pydantic Models (`models.py`)

```python
from pydantic import BaseModel
from typing import Optional, List
from datetime import date
from enum import Enum

class SourceType(str, Enum):
    bank_account = "bank_account"
    credit_card = "credit_card"

class Transaction(BaseModel):
    id: str                         # UUID, generated at parse time
    date: date                      # ISO 8601 date
    description: str
    amount: float                   # Negative = expense, positive = income
    category: str                   # Assigned category label
    source_type: SourceType
    needs_review: bool = False

class UploadResponse(BaseModel):
    transactions: List[Transaction]
    raw_text: Optional[str] = None  # Populated only when no transactions parsed

class SessionCreate(BaseModel):
    name: str
    transactions: List[Transaction]

class SessionSummary(BaseModel):
    id: int
    name: str
    date: str                       # ISO 8601 datetime of save

class SessionDetail(BaseModel):
    id: int
    name: str
    date: str
    transactions: List[Transaction]

class CategoryList(BaseModel):
    categories: List[str]
```

### Frontend TypeScript Types (`types.ts`)

```typescript
export type SourceType = "bank_account" | "credit_card";

export interface Transaction {
  id: string;
  date: string;           // ISO 8601 date string
  description: string;
  amount: number;         // Negative = expense, positive = income
  category: string;
  source_type: SourceType;
  needs_review: boolean;
}

export interface SessionSummary {
  id: number;
  name: string;
  date: string;
}

export interface DateRange {
  start: string;          // ISO 8601
  end: string;            // ISO 8601
}

export interface AggregatedCategory {
  category: string;
  total: number;
  percentage: number;
}

export interface SummaryTotals {
  income: number;
  spending: number;
  savings: number;
}
```

### SQLite Schema

```sql
CREATE TABLE IF NOT EXISTS sessions (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    name    TEXT NOT NULL,
    saved_at TEXT NOT NULL   -- ISO 8601 datetime
);

CREATE TABLE IF NOT EXISTS transactions (
    id          TEXT NOT NULL,
    session_id  INTEGER NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    date        TEXT NOT NULL,         -- ISO 8601 date
    description TEXT NOT NULL,
    amount      REAL NOT NULL,
    category    TEXT NOT NULL,
    source_type TEXT NOT NULL,
    needs_review INTEGER NOT NULL DEFAULT 0  -- 0 = false, 1 = true
);
```


---

## Configuration Files

### `categories.json` (Rules File)

```json
{
  "rules": [
    { "keywords": ["walmart", "kroger", "safeway", "whole foods", "trader joe", "aldi", "publix", "costco"], "category": "Groceries" },
    { "keywords": ["mcdonald", "starbucks", "chipotle", "subway", "doordash", "ubereats", "grubhub", "restaurant", "dining", "cafe", "pizza", "burger"], "category": "Dining" },
    { "keywords": ["uber", "lyft", "transit", "mta", "bart", "metro", "shell", "bp", "chevron", "exxon", "gas station", "parking"], "category": "Transport" },
    { "keywords": ["electric", "gas", "water", "internet", "verizon", "at&t", "comcast", "xfinity", "utility", "pg&e"], "category": "Utilities" },
    { "keywords": ["netflix", "spotify", "hulu", "disney", "cinema", "theater", "ticketmaster", "steam", "xbox", "playstation"], "category": "Entertainment" },
    { "keywords": ["amazon", "ebay", "target", "best buy", "apple store", "shopping", "mall"], "category": "Shopping" },
    { "keywords": ["cvs", "walgreens", "pharmacy", "hospital", "clinic", "doctor", "dental", "vision", "health"], "category": "Health" },
    { "keywords": ["airbnb", "hotel", "marriott", "hilton", "flight", "airline", "delta", "united", "southwest", "travel"], "category": "Travel" }
  ]
}
```

### `user_categories.json` (User Overrides)

Created on first save; uses same structure as `categories.json`. On startup, user rules take precedence over default rules for overlapping keywords.

```json
{
  "rules": [],
  "extra_categories": []
}
```

---

## API Contracts

### `POST /upload/pdf`

**Request:** `multipart/form-data`
- `file`: PDF binary
- `source_type`: `"bank_account"` or `"credit_card"`

**Response 200:**
```json
{
  "transactions": [
    {
      "id": "uuid",
      "date": "2024-01-15",
      "description": "STARBUCKS #1234",
      "amount": -5.75,
      "category": "Dining",
      "source_type": "bank_account",
      "needs_review": false
    }
  ],
  "raw_text": null
}
```

**Response 200 (no structure found):**
```json
{
  "transactions": [],
  "raw_text": "...full extracted text of the PDF..."
}
```

---

### `POST /upload/csv`

**Request:** `multipart/form-data`
- `file`: CSV binary
- `source_type`: `"bank_account"` or `"credit_card"`

**Response 200:** Same schema as `/upload/pdf`.

---

### `GET /health`

**Response 200:** `{"status": "ok"}`

---

### `GET /categories`

**Response 200:**
```json
{ "categories": ["Dining", "Groceries", "Transport", "Utilities", "Entertainment", "Shopping", "Health", "Travel", "Income", "Other"] }
```

### `POST /categories`

**Request:** `{ "categories": ["Dining", "Groceries", "MyCustom"] }`
**Response 200:** `{ "categories": [...] }`

---

### `POST /sessions`

**Request:**
```json
{
  "name": "January 2024",
  "transactions": [ /* Transaction array */ ]
}
```
**Response 201:** `{ "id": 1, "name": "January 2024", "date": "2024-02-01T12:00:00" }`

### `GET /sessions`

**Response 200:** `[{ "id": 1, "name": "January 2024", "date": "2024-02-01T12:00:00" }]`

### `GET /sessions/{id}`

**Response 200:** `{ "id": 1, "name": "...", "date": "...", "transactions": [...] }`

**Response 404:** `{ "detail": "Session not found" }`


---

## Key Algorithms

### PDF Parsing (`pdf_parser.py`)

The parser uses a multi-strategy approach with `pdfplumber`:

1. **Table extraction** — try `page.extract_tables()`. For each table, scan header rows to identify date, description, and amount columns by normalized column name matching.
2. **Line-by-line text extraction** — if no tables found, fall back to `page.extract_text()` and apply regex heuristics.
3. **Row classification heuristics**:
   - A row is a candidate transaction if it contains a date-like token (`\d{1,2}[/-]\d{1,2}[/-]\d{2,4}` or `Mon DD YYYY`) AND a numeric amount token (`-?\$?\d+\.\d{2}`).
   - Rows that match the date+amount pattern but are missing a description are flagged `needs_review=True`.
   - Rows with no date or no amount are collected as `needs_review=True` with raw text in `description`.
4. **Fallback** — if zero candidate transactions were extracted after all pages, return `raw_text=<full text>` and `transactions=[]`.

```python
def parse_pdf(file_bytes: bytes, source_type: SourceType) -> UploadResponse:
    rows = []
    raw_lines = []
    with pdfplumber.open(io.BytesIO(file_bytes)) as pdf:
        for page in pdf.pages:
            tables = page.extract_tables()
            if tables:
                for table in tables:
                    rows.extend(_parse_table(table, source_type))
            else:
                text = page.extract_text() or ""
                raw_lines.append(text)
                rows.extend(_parse_text_lines(text.splitlines(), source_type))

    if not rows:
        return UploadResponse(transactions=[], raw_text="\n".join(raw_lines))
    return UploadResponse(transactions=rows)
```

### CSV Parsing (`csv_parser.py`)

```python
COLUMN_ALIASES = {
    "date":        ["date", "transaction date", "posted date", "trans. date"],
    "description": ["description", "merchant", "memo", "transaction", "name"],
    "amount":      ["amount", "transaction amount"],
    "debit":       ["debit", "debit amount", "withdrawal"],
    "credit":      ["credit", "credit amount", "deposit"],
}

def parse_csv(file_bytes: bytes, source_type: SourceType) -> UploadResponse:
    df = pd.read_csv(io.BytesIO(file_bytes))
    df.columns = [c.strip().lower() for c in df.columns]

    col_map = _detect_columns(df.columns)  # maps canonical -> actual col name
    transactions = []
    for _, row in df.iterrows():
        txn = _build_transaction(row, col_map, source_type)
        transactions.append(txn)
    return UploadResponse(transactions=transactions)
```

If a row is missing the mapped date or lacks both amount/debit/credit, `needs_review=True` is set.

### Amount Normalization

The sign convention is applied after raw parsing in a single `normalize_amount` function:

```python
def normalize_amount(raw: float, source_type: SourceType) -> float:
    """
    bank_account: positive → income (keep positive), negative → expense (keep negative)
    credit_card:  all amounts → expense (force negative)
    """
    if source_type == SourceType.credit_card:
        return -abs(raw)
    return raw  # bank_account preserves sign
```

### Auto-Categorizer (`categorizer.py`)

```python
def categorize(description: str, rules: list[dict], is_income_eligible: bool) -> str:
    if is_income_eligible:
        return "Income"
    desc_lower = description.lower()
    for rule in rules:
        for keyword in rule["keywords"]:
            if keyword.lower() in desc_lower:
                return rule["category"]
    return "Other"
```

`is_income_eligible` is `True` when `source_type == "bank_account"` and `amount > 0`.

Rules are checked in order; first match wins. Rules loaded from `user_categories.json` are prepended to the list so they take precedence over defaults.

### Frontend Deduplication (`deduplication.ts`)

```typescript
export function deduplicateTransactions(txns: Transaction[]): Transaction[] {
  const seen = new Set<string>();
  return txns.filter(t => {
    const key = `${t.date}|${t.description}|${t.amount}`;
    if (seen.has(key)) return false;
    seen.add(key);
    return true;
  });
}
```

### Date Range Filter (`useDateFilter.ts`)

```typescript
export function filterByDateRange(
  txns: Transaction[],
  range: DateRange
): Transaction[] {
  return txns.filter(t => t.date >= range.start && t.date <= range.end);
}
```

Dates are compared as ISO 8601 strings (`YYYY-MM-DD`), which sort lexicographically correctly.

### Spending Aggregation (`aggregation.ts`)

```typescript
export function aggregateByCategory(txns: Transaction[]): AggregatedCategory[] {
  const spending = txns.filter(t => t.category !== "Income");
  const totals: Record<string, number> = {};
  for (const t of spending) {
    totals[t.category] = (totals[t.category] ?? 0) + Math.abs(t.amount);
  }
  const totalSpending = Object.values(totals).reduce((s, v) => s + v, 0);
  return Object.entries(totals).map(([category, total]) => ({
    category,
    total,
    percentage: totalSpending > 0 ? (total / totalSpending) * 100 : 0,
  }));
}

export function computeSummary(txns: Transaction[]): SummaryTotals {
  const income = txns
    .filter(t => t.category === "Income")
    .reduce((s, t) => s + t.amount, 0);
  const spending = txns
    .filter(t => t.category !== "Income")
    .reduce((s, t) => s + Math.abs(t.amount), 0);
  return { income, spending, savings: income - spending };
}
```


---

## Component Design

### Backend

#### `main.py`
- Creates the FastAPI app instance
- Registers CORS middleware allowing `http://localhost:5173`
- Includes routers: `upload`, `sessions`, `categories`
- On startup: loads `categories.json` and `user_categories.json`, merges them, stores in app state

#### `services/pdf_parser.py`
- `parse_pdf(file_bytes, source_type) -> UploadResponse`
- Delegates to `_parse_table` and `_parse_text_lines` internal helpers
- Calls `normalize_amount` and `categorize` for each row

#### `services/csv_parser.py`
- `parse_csv(file_bytes, source_type) -> UploadResponse`
- Column detection via `_detect_columns` with alias matching
- Handles `Amount` single-column and `Debit`/`Credit` two-column layouts

#### `services/categorizer.py`
- `categorize(description, rules, is_income_eligible) -> str`
- Stateless pure function; rules passed in from app state

#### `services/persistence.py`
- `init_db(db_path)` — creates tables if not exist
- `save_session(name, transactions) -> int` — returns session id
- `list_sessions() -> list[SessionSummary]`
- `get_session(id) -> SessionDetail | None`

#### `config.py`
- `load_rules(path) -> list[dict]` — loads `categories.json`
- `load_user_categories(path) -> list[dict]` — loads `user_categories.json`, returns `[]` if file missing
- `merge_categories(defaults, user_overrides) -> list[dict]` — user entries prepended for precedence
- `save_user_categories(path, categories)` — writes updated list to `user_categories.json`

---

### Frontend

#### `useTransactions` hook
- Holds `transactions: Transaction[]` in state
- `addTransactions(newTxns)` — merges + deduplicates
- `updateCategory(id, category)` — updates a single transaction's category
- `updateDescription(id, description)` — updates description and clears `needs_review`
- `loadSession(txns)` — replaces entire list

#### `useCategories` hook
- Holds `categories: string[]` in state
- Initialized by `GET /categories` on mount
- `addCategory(name)` — appends and calls `POST /categories`

#### `useDateFilter` hook
- Holds `dateRange: DateRange` in state
- `filteredTransactions` — derived from `transactions` + `dateRange`
- Initializes range to `(min date, max date)` when transactions load

#### `UploadZone.tsx`
- File input (`accept=".pdf,.csv"`, `multiple`)
- Per-file source type selector rendered in a list after file selection
- Submit handler iterates files, dispatches to `/upload/pdf` or `/upload/csv`
- Shows spinner while any upload is in-flight
- On completion, calls `addTransactions` with merged results

#### `TransactionTable.tsx`
- Sortable by column header click (date, description, amount, category)
- Rows with `needs_review=true` get `className="review-row"` (yellow background via CSS)
- Category cell renders a `<select>` populated from `categories`; `onChange` calls `updateCategory`
- Description cell for review rows renders an editable `<input>` with a confirm button

#### `Dashboard.tsx`
- Wraps date range picker, `PieChartView`, `CategoryBreakdown`, and `SavingsSummaryCard`
- Passes `filteredTransactions` down to each child

#### `PieChartView.tsx`
- Accepts `data: AggregatedCategory[]` (pre-computed, Income excluded)
- Renders Recharts `<PieChart>` with `<Pie>` and `<Tooltip>`

#### `CategoryBreakdown.tsx`
- Renders a `<table>` from `AggregatedCategory[]`
- Columns: Category, Total ($), Percentage (%)

#### `SavingsSummaryCard.tsx`
- Accepts `SummaryTotals`
- Savings rendered in green if `> 0`, red if `<= 0`

#### `SessionManager.tsx`
- "Save Session" button: prompts for name via modal, calls `POST /sessions`
- "Load Session" dropdown: fetches `GET /sessions`, on select calls `GET /sessions/{id}` then `loadSession`

---

## Error Handling

### Backend
- `POST /upload/pdf` and `POST /upload/csv` return HTTP 422 if the file field is missing from the form.
- If `pdfplumber` throws an exception (corrupted PDF), the endpoint catches it and returns HTTP 400 with `{ "detail": "Could not read PDF file" }`.
- If `pandas` fails to parse the CSV, returns HTTP 400 with `{ "detail": "Could not read CSV file" }`.
- `GET /sessions/{id}` returns HTTP 404 if the session does not exist.
- All unhandled exceptions produce FastAPI's default HTTP 500 response.

### Frontend
- Upload errors surface as a dismissible error banner above the upload zone with the HTTP status and detail message.
- Category save errors are retried once automatically; if retry fails, a toast notification informs the user and the local state is kept.
- Session load errors show an error modal with the message and a "Try again" option.
- If `GET /categories` fails on startup, the frontend falls back to a hardcoded default category list so the app remains usable.


---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Transaction Response Schema Completeness

*For any* valid PDF or CSV file uploaded to the backend, every element in the returned `transactions` array SHALL contain the fields `id`, `date`, `description`, `amount`, `category`, `needs_review`, and `source_type` with their correct types (string, date, string, float, string, boolean, string respectively).

**Validates: Requirements 2.2, 3.3, 5.4**

---

### Property 2: Amount Normalization by Source Type

*For any* transaction parsed from a **credit card** source, the normalized `amount` SHALL be negative (i.e., `amount < 0`) regardless of the raw sign in the source file. *For any* transaction parsed from a **bank account** source, the `amount` sign SHALL match the raw sign extracted from the file (positive raw → positive amount, negative raw → negative amount).

**Validates: Requirements 2.5, 3.5, 4.3, 4.4**

---

### Property 3: Income Override in Categorization

*For any* transaction that is income-eligible (parsed from a bank account source with `amount > 0`), the categorizer SHALL assign the category `"Income"` regardless of the transaction's description content.

**Validates: Requirements 5.1, 5.3**

---

### Property 4: Keyword Categorization Correctness

*For any* transaction description that contains a keyword from the Rules File (case-insensitive substring match), the categorizer SHALL assign the category mapped to that keyword, provided the transaction is not income-eligible.

**Validates: Requirements 5.1, 5.2**

---

### Property 5: Unknown Descriptions Default to "Other"

*For any* transaction description that does not contain any keyword from the Rules File (and is not income-eligible), the categorizer SHALL assign the category `"Other"`.

**Validates: Requirements 5.2**

---

### Property 6: Needs-Review Flag on Unparseable Rows

*For any* row in a PDF or CSV that is missing a required field (date, description, or amount) after parsing, the corresponding transaction in the response SHALL have `needs_review` set to `true`.

**Validates: Requirements 2.3, 3.4**

---

### Property 7: Transaction Deduplication Idempotence

*For any* list of transactions (including duplicates defined by identical `date`, `description`, and `amount` tuples), applying `deduplicateTransactions` SHALL produce a list where no two elements share the same `(date, description, amount)` triple. Applying the function a second time to the result SHALL produce an identical list (idempotent).

**Validates: Requirements 6.7**

---

### Property 8: Date Range Filter Completeness and Exclusivity

*For any* date range `[start, end]` and *for any* transaction list, the result of `filterByDateRange` SHALL contain exactly those transactions `t` where `start <= t.date <= end` — no more, no less.

**Validates: Requirements 8.2, 8.3, 8.4, 8.5**

---

### Property 9: Date Range Picker Initialization Covers Full Span

*For any* non-empty list of loaded transactions, the initial `dateRange` SHALL have `start = min(t.date for t in transactions)` and `end = max(t.date for t in transactions)`.

**Validates: Requirements 8.6**

---

### Property 10: Category Aggregation Totals Are Correct

*For any* filtered transaction list, the `total` for each spending category in the aggregation output SHALL equal the sum of `|amount|` for all transactions in that category, and the `percentage` SHALL equal `(category_total / total_spending) * 100` (with `percentage = 0` when `total_spending = 0`).

**Validates: Requirements 9.1, 9.3**

---

### Property 11: Income Category Excluded from Spending Aggregation

*For any* filtered transaction list containing transactions with category `"Income"`, those transactions SHALL NOT contribute to any category slice in the pie chart aggregation or the category breakdown table totals.

**Validates: Requirements 9.2**

---

### Property 12: Summary Totals Arithmetic Correctness

*For any* filtered transaction list, the `SummaryTotals` computed by `computeSummary` SHALL satisfy:
- `income = sum(t.amount for t where t.category == "Income")`
- `spending = sum(|t.amount| for t where t.category != "Income")`
- `savings = income - spending`

**Validates: Requirements 10.2, 10.3, 10.4**

---

### Property 13: Savings Color Indicator

*For any* `SummaryTotals`, the savings value SHALL be rendered with a green indicator when `savings > 0` and a red indicator when `savings <= 0`.

**Validates: Requirements 10.5, 10.6**

---

### Property 14: Session Round-Trip Fidelity

*For any* list of transactions saved to a session via `POST /sessions`, loading that session via `GET /sessions/{id}` SHALL return a transaction list where every transaction's `id`, `date`, `description`, `amount`, `category`, `source_type`, and `needs_review` fields are equal to the original saved values.

**Validates: Requirements 11.1, 11.3, 11.6**

---

### Property 15: User Category Merge Precedence

*For any* `user_categories.json` containing a rule whose keyword overlaps with a keyword in `categories.json`, after startup the active rules list SHALL apply the user-defined category mapping for that keyword, not the default mapping.

**Validates: Requirements 12.2**

