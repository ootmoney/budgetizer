Implementation Plan - Personal Finance Dashboard
Problem Statement
Build a locally-run web app where a user can upload PDF and CSV bank/credit card statements, automatically parse and categorize transactions, manually override categories, and view a spending breakdown with pie charts plus an income vs. savings summary.

Requirements
Upload PDF and CSV statements; multiple files merged into one unified transaction list
PDF parsing extracts what it can; unrecognized rows are shown for manual correction
Auto-categorization using keyword/merchant matching with a standard default category set (customizable)
Any positive value in a bank statement is treated as income
Income vs. total spending → savings calculated automatically
Pie chart of spending by category
Optional persistence: user can choose to save sessions to a local database
Runs entirely locally (no cloud, data stays on the user's machine)
Background
Tech Stack:

Python + FastAPI for the backend — excellent PDF/CSV parsing ecosystem, runs locally with a simple uvicorn command
React + Vite for the frontend — fast local dev, component-friendly for a dashboard UI
SQLite for optional persistence — zero-config, file-based, ships with Python
Recharts for pie charts — works well in React with no server dependency
pdfplumber for PDF text extraction — reliable for tabular bank data
Keyword-based categorization stored in a configurable rules file the user can extend
Proposed Solution
A single-repo app with a Python backend API and a React frontend. The user opens a browser tab pointed at localhost, uploads one or more statement files, reviews the parsed transactions (fixing any PDF extraction issues inline), adjusts categories if needed, then views the dashboard with a pie chart, category breakdown table, and an income/savings summary card. They can optionally save the session.

flowchart TD
    A[User uploads PDF/CSV files] --> B[Backend parses files]
    B --> C{Parse issues?}
    C -- Yes --> D[Flag rows for manual review]
    C -- No --> E[Auto-categorize transactions]
    D --> E
    E --> F[Frontend: Transaction review table]
    F --> G[User overrides categories if needed]
    G --> H[Dashboard: Pie chart + breakdown + savings summary]
    H --> I{Save session?}
    I -- Yes --> J[Store in SQLite]
    I -- No --> K[Done]
Task Breakdown
Task 1: Project scaffold and dev environment

Objective: Set up the monorepo structure with a FastAPI backend and React+Vite frontend, both runnable locally with one command each.
Implementation: Create /backend (FastAPI, uvicorn, pdfplumber, pandas, sqlite3) and /frontend (Vite + React + TypeScript). Add a root README.md with setup instructions. Add CORS middleware to FastAPI so the frontend can talk to it on a different port.
Test: GET /health returns {"status": "ok"}. Frontend renders "Hello World" at localhost:5173.
Demo: Two terminals, both servers running, browser shows the placeholder page.
Task 2: PDF parsing endpoint

Objective: Accept a PDF file upload, extract transaction rows using pdfplumber, and return a normalized list of transactions (date, description, amount, type) — flagging any rows that couldn't be parsed confidently.
Implementation: POST /upload/pdf endpoint. Use pdfplumber to extract tables and text. Apply heuristics to identify transaction rows (date pattern, numeric amount). Rows that don't match get a "needs_review": true flag. Normalize into a standard transaction schema and return JSON array.
Test: Upload a sample bank PDF; assert known transactions appear correctly and that a deliberately malformed row comes back flagged.
Demo: Upload a real bank PDF, see the extracted transaction list with any problem rows highlighted.
Task 3: CSV parsing endpoint

Objective: Accept a CSV file upload and return the same normalized transaction schema as the PDF endpoint.
Implementation: POST /upload/csv endpoint. Use pandas to read the file, detect common column name patterns (Date, Description, Amount, Debit/Credit). Normalize into the same standard transaction schema established in Task 2. Return JSON array.
Test: Upload a sample CSV with known transactions, assert the response contains the correct number of rows with correct amounts and signs (negative = expense, positive = income).
Demo: Upload a real CSV via curl or the frontend, see clean normalized JSON back that matches the PDF output format.
Task 4: Auto-categorization engine

Objective: Assign a spending category to each transaction based on keyword/merchant rules.
Implementation: Create a categories.json config file with default rules mapping keywords to categories (Groceries, Dining, Transport, Utilities, Entertainment, Shopping, Health, Travel, Other). Write a categorize(description: str) -> str function that does case-insensitive substring matching. Wire it into both upload endpoints so every returned transaction includes a category field. Income transactions (positive amount) get category "Income" automatically.
Test: Unit test the categorizer with known merchant names; assert correct category assignment and that unknown merchants fall back to "Other".
Demo: Upload a statement and see every transaction come back with a category assigned.
Task 5: Frontend file upload UI

Objective: Build the upload page where users can drag-and-drop or select multiple PDF/CSV files and see a loading state while parsing.
Implementation: React component with a file input (accepting .pdf and .csv), a submit button, and a loading spinner. On submit, POST each file to the appropriate backend endpoint, collect all results, and merge them into a single transaction list in component state. Deduplicate by (date + description + amount) to handle overlapping statements.
Test: Upload two files, assert the merged list has no duplicates and contains transactions from both files.
Demo: Upload a CSV and a PDF together, see a merged transaction list appear on screen.
Task 6: Transaction review table with inline category editing

Objective: Display parsed transactions in an editable table where users can fix descriptions and override categories for any row, with flagged rows visually highlighted.
Implementation: A sortable table component showing date, description, amount, and a category dropdown (populated from categories.json). Rows with needs_review: true are highlighted in yellow. Category changes update local state immediately. Include an "Add / Rename Category" control that updates the category list in state.
Test: Render the table with mock data including a flagged row; assert the row is highlighted and that changing the dropdown updates the displayed category.
Demo: Show a transaction list, change a category in the dropdown, see it update instantly. Edit a flagged row's description and resolve the flag.
Task 7: Dashboard — pie chart and spending breakdown

Objective: Show a spending pie chart and a category-by-category breakdown table derived from the current transaction list.
Implementation: Use Recharts PieChart component. Aggregate transactions by category (exclude "Income"). Render a breakdown table alongside the chart showing category name, total amount, and percentage of total spending. Both update reactively when the user edits a category in the transaction table.
Test: Given a known set of categorized transactions, assert the aggregated totals match expected values.
Demo: Upload statements, change a category on a transaction, watch the pie chart and breakdown table update in real time.
Task 8: Income and savings summary card

Objective: Display total income deposited, total spent, and money saved (income − expenses) for the loaded statements.
Implementation: A summary card component that sums all "Income" category transactions for total income, sums all expense transactions for total spending, and displays the delta as savings (with a color indicator — green if positive, red if negative).
Test: Assert correct calculation given a known mix of income and expense transactions, including the edge case where spending exceeds income.
Demo: Show the summary card updating correctly as transactions are edited or recategorized.
Task 9: Optional session persistence

Objective: Let the user save the current session (all transactions + categories) to a local SQLite database and reload past sessions.
Implementation: SQLite schema with tables for sessions (id, name, date) and transactions (session_id, date, description, amount, category, needs_review). Backend endpoints: POST /sessions (save), GET /sessions (list), GET /sessions/{id} (load). Frontend: a "Save Session" button that prompts for a name, and a "Load Past Session" dropdown on the upload page.
Test: Save a session, reload it via the API, assert all transactions and categories are intact.
Demo: Save a session, refresh the browser, load the session from the dropdown, and see the full dashboard restored.
Task 10: Polish, category customization persistence, and README

Objective: Persist custom categories between sessions, clean up the UI, and document how to run the app end-to-end.
Implementation: Save the current category list (including user additions/renames) to a user_categories.json file on the backend, loaded at startup. Add a settings panel to manage categories. Write a complete README.md covering installation, running locally, and how to add custom categorization rules.
Test: Add a custom category, restart the backend, assert the category is still available.
Demo: Full end-to-end walkthrough: install, run, upload statements, review, view dashboard, save session, reload i