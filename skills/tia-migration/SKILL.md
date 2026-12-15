---
name: tia-migration
description: "Use for migrating older projects – STL/AWL to SCL, WinCC Comfort to Unified, older TIA versions, S7-300/400 blocks, and projects from other PLC platforms."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Migration

* Scope: `tia_migrate_scan` (what and how much to convert, platform, effort), preview `tia_migrate_blocks_preview`.
* STL → SCL: `tia_convert_stl_to_scl` (block by block, check the result with `tia_lint_block`), in bulk
  `tia_migrate_convert` → `tia_migrate_apply` after consent.
* Comfort → Unified: `tia_hmi_unified_fix_migration`, `tia_hmi_migrate_faceplates`, `tia_hmi_migrate_udt_tags`,
  `tia_hmi_migrate_symbol_library`, texts `tia_hmi_unified_fit_texts`, alarms `tia_hmi_unified_fix_alarm_texts`.
* After migration: `tia_compile_device`, `tia_review_program`, compare the behaviour in a virtual FAT (skill
  tia-fat-commissioning).

Migrate a copy of the project and in parts; for each part write what changed and what must be verified manually.
