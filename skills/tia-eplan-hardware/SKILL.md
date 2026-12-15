---
name: tia-eplan-hardware
description: "Use for exchanging hardware between EPLAN and TIA (AutomationML), checking the schematic against the project, searching the hardware catalogue and comparing the hardware of two projects."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# EPLAN and hardware

* Schematic check: `tia_cax_compare(eplan_aml)` – differences in hardware (MLFB, firmware, position), addresses and
  tags. Recommend what to take over from EPLAN and what to fix in the schematic.
* Import from EPLAN only after consent: `tia_import_cax(import_path, mode="RetainTiaDevice")`; returns the import log.
* Export for EPLAN: `tia_export_cax(export_path)`.
* Catalogue: `tia_hw_catalog("6ES7 131-6BH01-0BA0")` – TypeIdentifier and versions for creating a module.
* Compare the HW of two projects or versions without TIA: `tia_hw_documents_compare(a, b)` (SIMATIC SD exports).
