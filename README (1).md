# Smart Life Planner

A menu-driven Python 3.10+ application for estimating Pakistan trips and managing monthly finances. Destination prices are illustrative estimates and are **not guaranteed market prices**.

## Features
- Trip costs: transport per traveller, room count (ceiling based on room capacity), accommodation by nights, food by days, activities/miscellaneous and 10% emergency reserve. Zero nights means no lodging expense.
- Feasibility: below-budget, exact-budget, or over-budget; calculated destination and duration/traveller alternatives.
- Monthly budgets: Home & Kitchen or Personal Finance categories, custom categories, planned and actual expenses, savings, remaining balance, and overspending.
- JSON persistence and ReportLab PDFs after user confirmation. PDF footers include developer details from config.
- Pytest suite. Uses Counter, defaultdict and deque from collections.

## Run
1. Install Python 3.10+.
2. `python -m pip install -r requirements.txt`
3. Edit `config/developer.json` with your public-facing name, GitHub username, and email.
4. `python main.py`
5. Run tests: `pytest -q`

## Modules
`models/` data models; `services/` calculations, optimization, and management; `utils/` validation; `pdf/` report generation; `data/` destination and saved records; `tests/` test suite.

## Cost assumptions
Destination data are illustrative baseline estimates in PKR. Costs are treated as estimates; actual prices, seasonality, road access, availability and group discounts vary. The emergency reserve is 10% of the estimated subtotal. Transport is per traveller, lodging is per room per night, food/activity/miscellaneous costs are per person per day.

## Developer / submission
Use your own details in `config/developer.json`. Repository target: `python-smart-life-planner`. Suggested commits: core models and data; calculations and validation; budget management; PDF/reporting; tests and documentation.

## Limitations and safe handling
JSON corruption is treated as missing/default data. This is a student-project baseline rather than live booking or market-price software. Keep private financial records and generated reports out of a public repository.
