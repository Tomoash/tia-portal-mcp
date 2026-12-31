---
name: tia-software-units
description: "Use when the user wants to split a PLC program into Software Units (technological units, namespaces, published blocks and relations)."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Splitting the program into Software Units

1. Go through the program: `tia_list_blocks(device_name)`, call hierarchy `tia_generate_call_hierarchy`.
2. Propose the split into units (technological units), namespaces, what to publish and the relations between units.
   Show the proposal.
3. After consent: `tia_unit_create(device_name, name, namespace=…)` →
   `tia_unit_move_blocks(device_name, unit, blocks=[…])` (a copy with namespace first; `delete_original=True` only
   after verification) → `tia_unit_relation(device_name, unit, related)` → `tia_unit_set_access(…, access="Published")`.
4. If the program should follow the Siemens Automation Framework (ISA-88 units and equipment modules): the state is shown by
   `tia_saf(action="check", device_name)`, the skeleton by `tia_saf(action="preview", spec=…)` and, after consent,
   `action="plan"`. It works best on the Siemens AF project, whose templates are copied. Give the user the `manual` list.
5. `tia_unit_check(device_name)` and compile with `tia_compile_device`. STL blocks cannot go into a unit – say so up
   front.
