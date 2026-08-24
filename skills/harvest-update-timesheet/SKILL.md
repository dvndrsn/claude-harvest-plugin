---
name: harvest-update-timesheet
description: Interactively review and fill out a Harvest timesheet for a week (or check for gaps and submit it) using the Harvest MCP tools. Invoke when the user wants to log time, catch up on missing Harvest entries, or submit a timesheet.
user-invocable: true
allowed-tools: mcp__harvest__list_time_entries, mcp__harvest__log_time, mcp__harvest__update_time_entry, mcp__harvest__delete_time_entry, mcp__harvest__get_running_timer, mcp__harvest__stop_timer, mcp__harvest__list_projects, mcp__harvest__list_tasks, mcp__harvest__list_project_assignments, mcp__harvest__submit_timesheet
---

Fill out a Harvest timesheet for a week, driven entirely by the Harvest MCP
tools. This skill has no dependency on any particular repository — do not
read local files or assume project-specific conventions.

# Initial Setup

## 1. Determine Harvest User ID

This account may have manager/admin visibility into other team members'
time, so `list_time_entries` and other calls default to showing everyone,
not just the current user. Resolve which Harvest user is "you" before doing
anything else:

- Ask the user their name if not already known.
- Call `list_users` with `search` set to that name to find their user id.
  If more than one user matches, show the candidates (name + email) and ask
  which one is them.
- Remember the resolved `user_id` at a user level so future runs don't
  re-ask.
- Use this `user_id` (via `user_ids`) whenever fetching or filtering time
  entries so gaps and existing-entry checks are computed only against the
  user's own time, not the whole team's.

## 2. Determine target utilization

Default to 8 hours per day, working 9 AM-5 PM, with a mimumum of 39 hours per week. Ask the user their typical core working hours and daily/weekly targets.

Remember this at a user level.

## 3. Determine Holidays

Default to the below list of company default_holidays. Ask the user their holiday schedule (this may vary by client assignment).

Remember this at a user level.

<default_holidays>
New Year's Day - Jan 1st or nearest following weekday
Martin Luther King Day - third Monday in January
Memorial Day - last Monday in May
Juneteenth - June 19th or nearest weekday
4th of July - July 4th or nearest weekday
Labor Day - first Monday in September
Thanksgiving Day - fourth Thursday in November
Christmas Day - December 25th or nearest weekday
</default_holidays>

# Log Weekly time

## 1. Determine the target week

Default to the current week (Monday–Sunday). Ask the user to confirm or
specify a different week.

## 2. Check for a running timer

Call `get_running_timer`. If a timer is running, ask the user whether to
stop it (`stop_timer`) so that time is captured before you compute gaps.

## 3. Fetch existing entries

Call `list_time_entries` for the target week's date range.

## 4. Fetch valid projects/tasks

Call `list_project_assignments` (and `list_projects` / `list_tasks` as
needed) so project/task choices are always resolved to real IDs from the
user's actual assignments — never guessed or invented.

## 5. Compute and present gaps

Build a per-day table: date, day name, hours already logged, gap vs.
expected hours. Call out days that already meet or exceed the expected
hours (nothing to do) separately from days with a shortfall.

## 6. Collect missing entries interactively

For each day with a gap, ask the user for project, task, hours, and
optional notes — multiple entries per day are fine. Match their answers
against the assignments fetched in step 4 rather than typing in raw IDs.

## 7. Confirm before writing

Show the full list of entries about to be created or changed and get
explicit approval from the user before calling any mutating tool.

## 8. Apply changes

Call `log_time` for new entries (or `update_time_entry` /
`delete_time_entry` if the user is correcting an existing entry) for each
confirmed item. Re-list entries afterward and show the updated week table.

## 9. Offer to submit

Ask if the user wants to submit the timesheet for approval. Only call
`submit_timesheet` after an explicit yes.

## Rules

- Never call `log_time`, `update_time_entry`, `delete_time_entry`,
  `stop_timer`, or `submit_timesheet` without explicit user confirmation of
  the specific entries/action.
- Never guess `project_id`/`task_id` — always resolve from `list_projects`,
  `list_tasks`, or `list_project_assignments`.
- Treat weeks as Monday–Sunday.
- Don't create a duplicate entry for a day/project/task combination that's
  already logged — surface the existing entry and ask before adding more
  time to it.
- Assume no repository context: don't read local files or reference any
  specific codebase's conventions — this skill must work identically in
  any project.
