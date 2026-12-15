---
name: tia-review
description: "Use to check the quality of a PLC program, audit a project before handover or check it against the company standard."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Code review and project audit

* One block: `tia_review_block` (rules) + `tia_read_block_scl` and your own assessment of the logic.
* Whole PLC: `tia_review_program(device_name, background=True)` → `tia_job_status(job_id, wait_s=60)` (waits for the
  end, do not poll in a loop).
* Whole project: `tia_project_audit(save_to="…\\audit.xlsx")` – review of all PLCs, cross-PLC and network checks,
  unused objects; `tia_review_cross_plc` separately for communication between PLCs.
* Company standard: `tia_standard_check(repo_dir=…, save_to="…\\standard.md")` – naming, languages, consistency,
  required library types with version. Standard template: `tia_standard_template`.
* Safety: `tia_safety_review` (F-program, dangerous patterns, cause and effect matrix).
* HMI Unified: `tia_hmi_unified_validate`, `tia_hmi_unified_lint`.

Output for the user: findings sorted by severity, each with device, block/network and a concrete fix. Write fixes only
after consent (see skill tia-safe-change). Invent nothing – rely only on tool outputs.
