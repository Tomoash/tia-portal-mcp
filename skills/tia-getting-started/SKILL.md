---
name: tia-getting-started
description: "Use at the start of any work with TIA Portal through TIA-MCP – connecting to TIA, project overview, write mode and the rules for working safely."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Getting started with a TIA project

1. `get_running_tia_instances` → `connect_to_tia` (no PID needed when only one instance runs). The user opens the
   project in TIA, or `open_project` with their consent.
2. `tia_project_overview` – PLCs, F-CPUs, HMIs, program structure, inconsistent blocks. Use it instead of
   `list_devices` + `tia_list_blocks` for every PLC.
3. `tia_get_conventions` – naming and project rules; follow them in every code proposal.
4. `tia_get_status` – write mode (read_only / write), licence, latest snapshots.

Rules:
* Change nothing without the user's explicit consent. Describe the change first (what, where, why), then write.
* Write tools take a snapshot before the change; on error offer `tia_restore_snapshot` with the `snapshot_id`.
* Do not save the project (`save_project`) unless the user asks for it.
* Don't know the tool? `tia_find_tools("what I want to do")`; run a tool outside the profile with `tia_call_tool`.
* Longer multi-step task (handover, migration to Unified, HMI test, skeleton from a specification)? `tia_workflows`
  offers guided workflows, `tia_workflow_start` runs one and stops where the user has to decide.
* Verify any instruction or parameter you are not sure about (`tia_lookup_instruction`, `tia_docs_search`) – never
  invent one.
* Error `TiaDisconnected`: TIA crashed or restarted – **do not call the same tool again**. Ask the user to open the
  same project; the server reconnects by itself. Otherwise `connect_to_tia`.
* Error with `did_you_mean` (e.g. device not found): use the suggested name, do not guess.
* `TiaBusy` / a dialog open in TIA: `tia_ui_dialogs`, tell the user what to close in TIA.
