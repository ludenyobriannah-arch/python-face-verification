# IT Help Desk Ticketing & Service Analytics

A reproducible SQL portfolio project that models a simulated internal help desk and answers practical IT service-management reporting questions.

**Tools:** SQLite, SQL, Python, pandas, Matplotlib, Jupyter / Google Colab.

## Business questions

- How many tickets are resolved, open or in progress?
- Which issue categories and priorities generate the most work?
- What does the unresolved critical-ticket backlog look like?
- How are tickets distributed across departments and technicians?
- How long do resolved tickets take, and how often do they meet an example resolution SLA?

## Sample dashboard metrics

| KPI | Result |
| --- | ---: |
| Total tickets | 40 |
| Resolved tickets | 29 |
| Open tickets | 6 |
| In-progress tickets | 5 |
| Resolution rate | 72.5% |
| Critical tickets | 7 |
| Unresolved critical tickets | 3 |
| Average time to resolution | 2.62 hours |
| Resolved within example SLA | 27 of 29 (93.1%) |

Network / Wi-Fi is the largest issue category (7 tickets). There are 11 unresolved tickets, including 3 critical tickets that warrant review in this scenario. Two of 29 resolved tickets missed the illustrative SLA.

These are simulated findings from the included fixed sample dataset, not performance measures from an employer or a live support desk.

## Database design

The notebook creates six tables with primary and foreign keys, then loads sample departments, users, technicians, issue categories, ticket records and ticket updates.

```mermaid
erDiagram
    DEPARTMENTS ||--o{ USERS : contains
    USERS ||--o{ TICKETS : requests
    TECHNICIANS o|--o{ TICKETS : assigned
    CATEGORIES ||--o{ TICKETS : classifies
    TICKETS ||--o{ TICKET_UPDATES : records
```

## Technical scope

| Skill | Application |
| --- | --- |
| DDL and relational keys | Six linked tables and enforced foreign-key integrity |
| Parameterized INSERTs | Repeatable sample-data seeding |
| JOIN and LEFT JOIN | Ticket-to-user, category and technician reporting |
| GROUP BY, COUNT, AVG | Volume and resolution metrics |
| CASE and date calculations | Priority sorting, elapsed time, SLA status |
| CTEs and RANK() | SLA summaries and resolved-ticket volume rankings |
| pandas and Matplotlib | Dataframes, six charts and eight exportable CSV reports |

The project uses a fresh, in-memory SQLite database rather than overwriting a disk database. Backlog age is calculated as of September 22, 2026 to make the demo reproducible.

## Example SLA

| Priority | Resolution target |
| --- | ---: |
| Critical | 2 hours |
| High | 4 hours |
| Medium | 8 hours |
| Low | 24 hours |

The analysis compares unrounded elapsed hours against these example targets for resolved tickets. It does not calculate live SLA timers, business hours, pauses or contractual compliance. Resolved-ticket volume alone should not be interpreted as a full measure of technician performance.

## Running the project

### Google Colab

1. Download [help_desk_ticket_analytics.ipynb](help_desk_ticket_analytics.ipynb) from GitHub.
2. Open [Google Colab](https://colab.research.google.com/) and upload the notebook.
3. Run the cells in order. If necessary, install the dependencies from the requirements file in the notebook environment.
4. Review the charts and tables, then download the CSVs from `outputs/`.

### Local notebook environment

Use Python 3.12 and a Jupyter environment. From the project directory:

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook help_desk_ticket_analytics.ipynb
```

The Python code cells were run locally, including all SQL statements, visualizations, CSV generation and validation assertions. The test environment used Python 3.12, SQLite 3.55.0, pandas 2.2.3 and Matplotlib 3.10.8; the Jupyter and Colab interfaces themselves were not tested during this review.

## Project outputs

The notebook produces report dataframes, six charts and eight CSV files in `outputs/`:

- Status, priority, issue category and department summaries.
- Technician workload and resolution times.
- SLA analysis.
- Daily ticket volume.

The final cell checks record counts, active and critical tickets, SLA results, referential integrity, average resolution time and CSV generation. All results are regenerated when the notebook runs.

## Project files

- [Notebook](help_desk_ticket_analytics.ipynb): database setup, reports, charts, exports and checks.
- [Requirements](requirements.txt): tested Python library versions.

