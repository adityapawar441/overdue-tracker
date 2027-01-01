# Overdue Tracker

[Open the interactive sample dashboard](https://adityapawar441.github.io/overdue-tracker/index.html)

The browser preview uses 30 mock tasks dated 31 December 2026. The Apache Superset dashboard runs separately on the configured laptop. This public repository contains no live workspace records or login credentials.

## Update · 1 January 2027

The scheduled n8n workflow ran successfully at 08:00 IST after the new-task fix. A task with a blank status and a valid due date now enters the normal escalation process. Empty rows are ignored. Incomplete rows appear in the workflow summary for review.

**Test the fix** by extracting the ZIP and running `node test.cjs` in its folder with Node.js 22. The test runs the classifier from the bundled workflow offline. It checks date boundaries, blank status, incomplete rows, repeat runs and year rollover. No account or extra package is required.

**Superset files** include the dashboard import template in `Superset_Overdue.zip` and the example dataset in `audit_tasks.csv`. See the reporting instructions below.

[Download the project ZIP](https://raw.githubusercontent.com/adityapawar441/overdue-tracker/main/Overdue-Tracker.zip)

**Open Review.html** in a browser after extracting the ZIP. This standalone preview uses mock data and requires no login. Choose an owner or tier, click a chart segment, or change the review date to simulate how priority changes.

## Adding tasks in Baserow

Enter an Item and Due Date. Owner is optional and appears as Unassigned in reports when blank. A blank Raw Status is treated as Open without changing the source text. Leave Days Overdue and Escalation Tier empty. Run the workflow manually or wait for 08:00 India time. The two calculated columns update on the next run.

The final workflow summary lists ignored empty rows, defaulted statuses and rows requiring review. Missing items, missing or invalid due dates and unfamiliar statuses are skipped until corrected. The fixed preview uses the 30 original mock tasks. It is independent of the private Baserow table and the local Superset dashboard.

## Findings on 31 December 2026

Of 30 tasks, 25 were open. 20 of those 25 were overdue (80%). The 12 tasks at L2 accounted for 60% of the overdue work.

| Group | Rule | Tasks |
|---|---|---:|
| Pending | Due today or later | 5 |
| L1 | 1 or 2 days overdue | 8 |
| L2 | At least 3 days overdue | 12 |
| Completed | Excluded from escalation | 5 |

## Workflow and reporting

1. Import Mock_Audit_Logs.csv into Baserow. Use text for Item, Owner, Raw Status and Escalation Tier. Use date-only ISO format for Due Date and a nullable integer for Days Overdue.
2. Import Overdue_Tracker.json into n8n. Set the Baserow API origin and table ID in Settings. Select a Header Auth credential on both HTTP nodes with Authorization set to Token followed by a space and your restricted database token. Run manually before enabling the daily 08:00 Asia/Kolkata trigger. The workflow processes all pages and updates changed records only. The dates are fixed, so re-running on a later day changes the counts.
3. audit_tasks.csv is the verified reporting snapshot. For a separate Superset installation, load it as public.audit_tasks in PostgreSQL. Preserve the case of the headers. Use DATE for Due Date and As Of, integers for Task ID, Days Overdue and the four count fields, and text for other columns. Run python dashboard.py HOST:PORT to regenerate Superset_Overdue.zip for the audit database. Import that ZIP into Superset with a read-only audit_reader account.
4. The original demonstration used local Superset with DuckDB, seven charts and filters for Owner, Raw Status and Escalation Tier. The 08:10 Windows refresh was tested after the 08:00 n8n check. The included Python scripts are reference implementations for that local configuration. They require a separate Ubuntu-22.04 WSL installation with DuckDB in ~/audit-bi/.venv, a configured Superset installation, Windows Python with requests, a matching Linux username in refresh_windows.py, and AUDIT_TABLE_ID. Copy the two dataset and refresh scripts to %LOCALAPPDATA%/OverdueTrackerDemo and run refresh_windows.py --enroll with a read-only token for your own table. Schedule refresh_windows.py under the same Windows account. For self-hosting, set the API origin in both the script and the workflow.

The public copy contains mock records, a dated interactive preview and reusable templates. It does not grant access to any live workspace.
