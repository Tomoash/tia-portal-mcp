---
name: tia-compare-reference
description: "Use when the user wants to compare two projects or lines, see what changed against a reference or a released version, find a similar older project for a new specification or search across all company projects."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Comparing projects and reference projects

Works on text exports (`tia_export_project_to_text` / `tia_git_commit`) – TIA Portal is only needed for the export.

* **Two projects as a whole:** `tia_project_compare(dir_a=…, dir_b=…, out_md="…\\comparison.md", out_xlsx=…)`.
  Against a released version: `ref_a="v1.2"` (git tag) and `ref_b` empty. Export the open project first with
  `export_a_first=True`. Different PLC names: `device_map={"PLC_L1": "PLC_L2"}`.
  Tell the user the program match, differences in the bill of materials and hardware, blocks on one side only and,
  separately, F-blocks (a safety engineer must assess those). Detail of one block: `tia_change_report`.
* **Both projects open in TIA:** `tia_compare_plc_software(device_name, other_project=…)`.
* **Projects overview:** `tia_projects(action="list")`, new ones `tia_projects(action="scan", folder=…)` and `add`
  (with the export's `repo_dir`). Mark a reference project with `tags=["reference"]`.
* **Profiles:** `tia_projects(action="profile")` – CPU, I/O, drives, safety, blocks from the exports (once, then after
  changes).
* **Similar reference for a specification:** `tia_projects(action="similar", spec_path=…)` or `io={…}, safety=…,
  query="…"`. Show the score and reasoning, then `tia_project_compare` with the best reference – what to reuse, what is
  different.
* **Search across projects:** `tia_projects(action="search", query="G120")` – blocks, comments, tags, HW / MLFB.
  Reuse a block from another project: `tia_copy_block_between_projects` or a library (skill tia-libraries-standard).
