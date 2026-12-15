---
name: tia-documentation
description: "Use when the user wants to document blocks (titles, network and variable comments), block help for Shift+F1, a fault table, an operating manual or handover documentation."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Documenting blocks and the project

Write only what follows from the code and the project. Do not invent functions that are not in the code; leave what
you don't know as a question.

**Comments in a block** (the code does not change):
1. `tia_block_doc_context(device_name, block_name)` – interface, code, existing texts, what is missing, who calls the
   block, recommended language.
2. Propose the block title and comment, a title and comment for each network (what it does and why) and comments for
   variables without one. Show the proposal as a table.
3. After consent `tia_set_block_documentation(…, title=…, comment=…, networks={"1": {…}}, members={…})`
   (a snapshot is taken before writing).

**Block help (Shift+F1 in TIA):** for each block `tia_block_doc_context`, write summary, description, parameters and
notes and call `tia_block_help(device_name, blocks=[…], texts={…}, langs=["en-US"])`. Show where the files were saved.

**Fault table:** `tia_alarm_table(out_xlsx, hmi_devices=[…], plc_devices=[…])`, then for each alarm fill in Possible
cause and Remedy for the operator from its text and code (`tia_search`, `tia_read_block_scl`).

**Operating manual:** `tia_manual_schema` (text structure) → `tia_manual_collect(plc_name, out_json, hmi_name=…)` →
write content.json → `tia_manual_render(data_json, content_json, out_dir)`. HMI screenshots later with
`tia_manual_screenshots`, after project changes `tia_manual_update` (rewrites only the affected chapters).

**Handover documentation:** `tia_handover_doc(plc_name, out_dir, hmi_name=…, content={…})`; for the next release
`baseline_json` from the previous run shows the changes.
