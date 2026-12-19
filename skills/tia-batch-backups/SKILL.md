---
name: tia-batch-backups
description: "Use when the user wants to run TIA MCP tools without chat (script, batch, CI) or back up the open project regularly with archive rotation."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Batches and backups

Command line (no AI chat) – explain it to the user, do not run it for them:
* `tia-mcp list --contains block` (overview), `tia-mcp describe tia_read_block` (parameters).
* `tia-mcp run tia_read_block device_name=PLC_1 block_name=FB_Motor` – values as JSON, otherwise text; JSON output,
  exit code 0 = OK, 1 = tool error, 2 = usage error.
* `tia-mcp batch batch.json [--continue]` – a list of `{"tool": …, "args": {…}}`; without `--continue` it stops at the
  first error.
* The rules are the same as in chat: writes only in write mode, plans with approval, audit. An unattended job (Task
  Scheduler, CI) must run as the same Windows user as TIA Portal, and the application needs a permanent allow in the
  Openness firewall (group "Siemens TIA Openness") – otherwise it waits for a dialog.

Scheduled backup of the open project:
1. `tia_backup_schedule(action='start', target_dir='D:\\Backups\\Line', interval_min=30, keep=10)` – a folder outside the
   project.
2. `tia_backup_schedule(action='status')` – next backup, last result; `run_now` makes a backup immediately.
3. `tia_backup_schedule(action='list')` – archives and history; `stop` ends the schedule.
A project with unsaved changes is skipped (nothing is saved on the user's behalf); rotation deletes only archives of
this schedule. The schedule runs while the server runs; for backups with the chat closed use the nightly task
`tia_nightly_check`. One-off archive before a bigger change: `tia_project_archive`.
