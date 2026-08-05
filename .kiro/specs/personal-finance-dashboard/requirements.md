# Requirements Document

## Introduction

A locally-run personal finance dashboard where a user uploads PDF and CSV bank or credit card statements, automatically parses and categorizes transactions, manually reviews and corrects any parsing issues or category assignments, and views a spending breakdown with a pie chart plus an income vs. savings summary. All data remains on the user's machine. Multiple uploaded files are merged into a single unified transaction list for the session. The user designates each file as either a "bank account" source or a "credit card" source at upload time, which determines how transaction signs map to income and expenses.

## Glossary

- **Backend**: The FastAPI Python process running locally, responsible for file parsing, categorization, persistence, and serving the REST API.
- **Frontend**: The React + Vite + TypeScript application running locally in the browser, responsible for all user interaction and visualization.
- **Transaction**: A single financial record with a date, description, amount, category, source type, and optional needs-review flag.
- **Source Type**: A user-assigned designation for each uploaded file — either "bank account" or "credit card" — that governs how transaction amounts map to income and expenses.
- **Bank Account Source**: A file designated as a bank account statement. Positive amounts are classified as income; negative amounts are classified as expenses.
- **Credit Card Source**: A file designated as a credit card statement. All amounts (regardless of sign) are classified as expenses. No income is derived from credit card sources.
- **Unified Transaction List**: The merged, deduplicated set of all transactions parsed from all files uploaded in the current session.
- **Category**: A label assigned to each transaction (e.g., Groceries, Dining, Transport, Income, Other) used for aggregation in the dashboard.
- **Needs-Review Flag**: A boolean attribute on a transaction indicating that the Backend could not parse it with sufficient confidence and the user should manually verify or correct it.
- **Session**: A named snapshot of the current unified transaction list and category assignments, stored in the local SQLite database.
- **Dashboard**: The Frontend view containing the date range picker, pie chart, category breakdown table, and income/savings summary card.
- **Date Range Picker**: A UI control on the Dashboard that filters the unified transaction list to a user-selected start and end date (inclusive).
- **Pie Chart**: A Recharts PieChart visualization of spending aggregated by category, excluding Income transactions.
- **Category Breakdown Table**: A table on the Dashboard listing each spending category, its total amount, and its percentage of total spending within the selected date range.
- **Income/Savings Summary Card**: A card on the Dashboard displaying total income, total spending, and savings (income minus spending) within the selected date range.
- **Auto-Categorizer**: The Backend component that assigns a category to each transaction based on keyword/merchant matching rules defined in a rules file.
- **Rules File**: A JSON configuration file (`categories.json`) on the Backend mapping keywords to category names.
- **User Categories File**: A JSON file (`user_categories.json`) on the Backend persisting the user's custom and renamed categories across sessions.

---

## Requirements

### Requirement 1: Project Scaffold and Health Check

**User Story:** As a developer, I want a working project scaffold with a FastAPI backend and a React+Vite+TypeScript frontend, so that I can start all subsequent development from a known-good baseline.

#### Acceptance Criteria

1. THE Backend SHALL expose a `GET /health` endpoint that returns `{"status": "ok"}` with HTTP 200.
2. THE Backend SHALL include CORS middleware permitting requests from the Frontend's local development origin.
3. THE Frontend SHALL render a placeholder page at `http://localhost:5173` when the development server is running.
4. THE Backend SHALL be startable with a single `uvicorn` command from the `/backend` directory.
5. THE Frontend SHALL be startable with a single `npm run dev` (or equivalent Vite) command from the `/frontend` directory.

---

### Requirement 2: PDF File Upload and Parsing

**User Story:** As a user, I want to upload a PDF bank or credit card statement, so that the Backend extracts my transactions automatically without requiring me to manually type them.

#### Acceptance Criteria

1. THE Backend SHALL expose a `POST /upload/pdf` endpoint that accepts a multipart file upload of a PDF file.
2. WHEN the Backend successfully parses transaction rows from a PDF, THE Backend SHALL return a JSON array where each element contains `date`, `description`, `amount`, `needs_review` (boolean), and `source_type` fields.
3. WHEN a row in the PDF cannot be parsed with sufficient confidence, THE Backend SHALL include that row in the response with `needs_review` set to `true` and the raw extracted text in the `description` field.
4. IF the entire PDF file yields no recognizable transaction structure, THEN THE Backend SHALL return the full raw extracted text of the file in a response field named `raw_text` alongside an empty `transactions` array, so the Frontend can display it for manual entry.
5. THE Backend SHALL normalize all returned transaction amounts so that expenses are represented as negative numbers and income-eligible amounts are represented as positive numbers, following the sign conventions of the source type designated by the caller.

---

### Requirement 3: CSV File Upload and Parsing

**User Story:** As a user, I want to upload a CSV bank or credit card statement, so that the Backend extracts my transactions in the same format as PDF parsing.

#### Acceptance Criteria

1. THE Backend SHALL expose a `POST /upload/csv` endpoint that accepts a multipart file upload of a CSV file.
2. WHEN the Backend parses a CSV file, THE Backend SHALL detect common column name patterns including at minimum `Date`, `Description`, `Amount`, and separate `Debit`/`Credit` columns.
3. WHEN the Backend successfully parses a CSV, THE Backend SHALL return a JSON array in the same schema used by `POST /upload/pdf` (`date`, `description`, `amount`, `needs_review`, `source_type`).
4. IF a CSV row is missing a required field after parsing, THEN THE Backend SHALL include that row in the response with `needs_review` set to `true`.
5. THE Backend SHALL normalize CSV transaction amounts using the same sign convention as PDF parsing, relative to the source type designated by the caller.

---

### Requirement 4: Source Type Designation

**User Story:** As a user, I want to designate each uploaded file as either a "bank account" or a "credit card" source at upload time, so that the system correctly distinguishes my income from my expenses.

#### Acceptance Criteria

1. THE Frontend SHALL present a source type selector (bank account / credit card) for each file the user selects before submitting the upload.
2. THE Frontend SHALL include the designated source type in each upload request to the Backend.
3. WHEN a file is designated as a "bank account" source, THE Backend SHALL classify positive-amount transactions from that file as eligible for income calculation and negative-amount transactions as expenses.
4. WHEN a file is designated as a "credit card" source, THE Backend SHALL classify all transactions from that file as expenses regardless of amount sign, and SHALL NOT include any transactions from that file in the income calculation.

---

### Requirement 5: Auto-Categorization

**User Story:** As a user, I want each transaction automatically assigned a spending category, so that I do not have to manually categorize every entry.

#### Acceptance Criteria

1. THE Auto-Categorizer SHALL assign a category to each transaction by performing case-insensitive substring matching of the transaction description against keywords in the Rules File.
2. WHEN no keyword in the Rules File matches a transaction description, THE Auto-Categorizer SHALL assign the category "Other" to that transaction.
3. WHEN a transaction is income-eligible (positive amount from a bank account source), THE Auto-Categorizer SHALL assign the category "Income" to that transaction, overriding keyword matching.
4. THE Backend SHALL include a `category` field in all transaction responses from `POST /upload/pdf` and `POST /upload/csv`.
5. THE Rules File SHALL include default keyword-to-category mappings covering at minimum the categories: Groceries, Dining, Transport, Utilities, Entertainment, Shopping, Health, Travel, and Other.
6. THE Backend SHALL load the Rules File at startup and apply its mappings to all subsequent categorization operations during that session.

---

### Requirement 6: Frontend File Upload UI

**User Story:** As a user, I want a drag-and-drop or file-picker upload interface that accepts multiple PDF and CSV files simultaneously, so that I can load all my statements in one action.

#### Acceptance Criteria

1. THE Frontend SHALL provide a file input control that accepts files with `.pdf` and `.csv` extensions.
2. THE Frontend SHALL allow the user to select multiple files in a single upload action.
3. WHEN a file is selected, THE Frontend SHALL display a source type selector for that file before submission.
4. WHEN the user submits the upload, THE Frontend SHALL post each file to the appropriate Backend endpoint (`/upload/pdf` or `/upload/csv`) based on the file extension.
5. WHILE files are being uploaded and parsed, THE Frontend SHALL display a loading indicator.
6. WHEN all uploads complete, THE Frontend SHALL merge all returned transaction arrays into the Unified Transaction List in application state.
7. WHEN merging transactions, THE Frontend SHALL deduplicate entries with identical `date`, `description`, and `amount` values to prevent double-counting from overlapping statements.

---

### Requirement 7: Transaction Review Table

**User Story:** As a user, I want to see all parsed transactions in an editable table where I can fix descriptions and override categories, so that I can correct any parsing errors before viewing the dashboard.

#### Acceptance Criteria

1. THE Frontend SHALL display the Unified Transaction List in a sortable table showing at minimum: `date`, `description`, `amount`, and `category`.
2. WHEN a transaction has `needs_review` set to `true`, THE Frontend SHALL visually highlight that row (e.g., yellow background) to draw the user's attention.
3. THE Frontend SHALL provide a category dropdown on each row populated from the current category list, allowing the user to override the assigned category.
4. WHEN the user selects a different category from the row dropdown, THE Frontend SHALL update that transaction's category in the Unified Transaction List immediately without a page reload.
5. THE Frontend SHALL provide an "Add Category" control that allows the user to enter a new category name, adding it to the category list available in all row dropdowns.
6. WHEN a transaction has `needs_review` set to `true`, THE Frontend SHALL allow the user to edit the `description` field inline and clear the `needs_review` flag upon confirmation.

---

### Requirement 8: Date Range Filtering

**User Story:** As a user, I want a date range picker on the dashboard, so that I can focus the pie chart, breakdown table, and savings summary on a specific time period.

#### Acceptance Criteria

1. THE Dashboard SHALL include a Date Range Picker with a start date and end date input.
2. WHEN the user changes the start or end date, THE Frontend SHALL reactively filter the Unified Transaction List to include only transactions whose `date` falls within the selected range (inclusive of both endpoints).
3. WHEN the date range filter is active, THE Pie Chart SHALL reflect only the spending totals of transactions within the filtered date range.
4. WHEN the date range filter is active, THE Category Breakdown Table SHALL reflect only the spending totals of transactions within the filtered date range.
5. WHEN the date range filter is active, THE Income/Savings Summary Card SHALL reflect only the income and spending totals of transactions within the filtered date range.
6. THE Frontend SHALL initialize the Date Range Picker to cover the full date span of the Unified Transaction List when transactions are first loaded.

---

### Requirement 9: Pie Chart and Category Breakdown

**User Story:** As a user, I want a pie chart and a breakdown table showing spending by category, so that I can understand where my money is going.

#### Acceptance Criteria

1. THE Pie Chart SHALL display each spending category as a proportional slice of total spending within the current filtered date range.
2. THE Pie Chart SHALL exclude transactions with the category "Income" from the spending aggregation.
3. THE Category Breakdown Table SHALL list each spending category, the total amount spent in that category, and the percentage of total spending that category represents, within the current filtered date range.
4. WHEN the user overrides a transaction's category in the Transaction Review Table, THE Pie Chart and Category Breakdown Table SHALL update reactively to reflect the new category assignment without requiring a page reload.

---

### Requirement 10: Income and Savings Summary Card

**User Story:** As a user, I want a summary card showing total income deposited, total spent, and net savings, so that I can see my overall financial position for the loaded statements.

#### Acceptance Criteria

1. THE Income/Savings Summary Card SHALL display total income, total spending, and savings as three distinct values.
2. THE Income/Savings Summary Card SHALL calculate total income as the sum of all transaction amounts with category "Income" within the current filtered date range.
3. THE Income/Savings Summary Card SHALL calculate total spending as the sum of the absolute values of all expense transactions within the current filtered date range.
4. THE Income/Savings Summary Card SHALL calculate savings as total income minus total spending.
5. WHEN savings is a positive value, THE Income/Savings Summary Card SHALL display the savings amount with a green color indicator.
6. WHEN savings is zero or a negative value, THE Income/Savings Summary Card SHALL display the savings amount with a red color indicator.
7. WHEN the user overrides a transaction's category in the Transaction Review Table, THE Income/Savings Summary Card SHALL update reactively to reflect the changed totals.

---

### Requirement 11: Optional Session Persistence

**User Story:** As a user, I want to optionally save my current transaction session to a local database and reload it later, so that I do not have to re-upload and re-review statements on subsequent visits.

#### Acceptance Criteria

1. THE Backend SHALL expose a `POST /sessions` endpoint that accepts a session name and the current Unified Transaction List (including categories), and persists them to a local SQLite database.
2. THE Backend SHALL expose a `GET /sessions` endpoint that returns a list of saved sessions with at minimum `id`, `name`, and `date` fields.
3. THE Backend SHALL expose a `GET /sessions/{id}` endpoint that returns the full transaction list for the specified session.
4. THE Frontend SHALL provide a "Save Session" button that prompts the user for a session name and then calls `POST /sessions`.
5. THE Frontend SHALL provide a "Load Past Session" control on the upload page listing sessions returned by `GET /sessions`.
6. WHEN the user loads a past session, THE Frontend SHALL populate the Unified Transaction List and category list from the loaded session data, replacing any currently loaded transactions.
7. THE Backend SHALL store sessions and transactions in a local SQLite database file, ensuring no data leaves the user's machine.

---

### Requirement 12: Category Customization Persistence

**User Story:** As a user, I want any category additions or renames I make during a session to persist across application restarts, so that I do not have to reconfigure categories every time I use the app.

#### Acceptance Criteria

1. THE Backend SHALL expose an endpoint to save the current category list (including user additions and renames) to the User Categories File on the local filesystem.
2. WHEN the Backend starts, THE Backend SHALL load the User Categories File if it exists and merge its categories with the default Rules File categories, giving precedence to user-defined entries.
3. WHEN the user adds or renames a category in the Frontend, THE Frontend SHALL call the Backend to persist the updated category list to the User Categories File.
4. THE Backend SHALL provide a `GET /categories` endpoint that returns the current merged category list.
5. THE Frontend SHALL load the category list from `GET /categories` on application startup and use it to populate all category dropdowns.
