# Employee compliance report card

[Open the interactive demo](https://adityapawar441.github.io/overdue-tracker/index.html) · [Download the project ZIP](https://raw.githubusercontent.com/adityapawar441/overdue-tracker/main/Overdue-Tracker.zip)

This public example uses 30 mock tasks dated 2 January 2027. The company dashboard uses a separate, private import. The demo does not connect to the company workspace.

## 2 January update

- **Baserow** uses a single-select Raw Status field with Open, In Progress and Completed.
- **n8n** saves Open for a valid task with a blank status, even if its violation tier is already correct. Explicit selections are preserved. Completed tasks have their overdue fields cleared.
- **Superset** has 15 visuals, including four count cards, four percentage cards, an employee scorecard, status and escalation breakdowns, longest delay by owner and a task register.
- **Review.html** lets you try filters, select an employee and simulate a different review date without signing in.

## Sample findings

| Measure | Sample result |
|---|---:|
| Completed / all tasks | 5 of 30 (16.7%) |
| Within due date / open | 3 of 25 (12%) |
| Overdue / open | 22 of 25 (88%) |
| L2 / open | 20 of 25 (80%) |

L2 tasks are included in overdue totals. Completion dates are unavailable, so completion rates cannot establish whether work was finished on time.

## Setup and tests

1. Import `Mock_Audit_Logs.csv` into Baserow. Set Raw Status to **single select** with the exact three labels above. Use date-only ISO format for Due Date, a nullable integer for Days Overdue and text for Item, Owner and Escalation Tier.
2. Import `Overdue_Tracker.json` into n8n. Set your Baserow API origin and table ID in Settings. Assign a restricted read and update token to both HTTP nodes using Header Auth with the Authorization field and a value of Token followed by a space and your token. Test before enabling the 08:00 Asia/Kolkata schedule.
3. Enter an Item and Due Date. Leave calculated fields blank. Pending applies until the due date passes, L1 covers 1–2 days late and L2 covers 3 or more. Empty rows are ignored. Incomplete entries are flagged for review. Missing owners appear as Unassigned.
4. Load `audit_tasks.csv` as public.audit_tasks in PostgreSQL. Preserve column names. Use DATE for Due Date and As Of, INTEGER for Task ID, Days Overdue and the four count columns, and TEXT otherwise. Run `python dashboard.py HOST:PORT` for your audit database, then import `Superset_Overdue.zip` into Superset with your audit_reader credentials. Refresh the snapshot separately when source data changes.
5. Run `node test.cjs` after extracting the ZIP. The tests use the bundled workflow and cover blank status, single-select values, incomplete records, repeat runs and date boundaries. Node.js 22 requires no additional test packages.

The optional Windows and DuckDB refresh scripts are examples for a separately configured WSL installation. Adjust the Linux user path, API origin and AUDIT_TABLE_ID for your environment. Store tokens outside the repository.
