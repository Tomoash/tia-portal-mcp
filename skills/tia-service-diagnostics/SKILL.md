---
name: tia-service-diagnostics
description: "Use when a machine is stopped or reports a fault and the service technician is looking for the cause – diagnosis from the program, alarms and online values."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Service – why is the machine stopped

1. `tia_diag_why(device_name, symptom="…")` – finds the conditions in the program that block the movement / output
   and what to check; online values are added by `tia_diag_values`.
2. Sources: `tia_diag_sources` (alarms, ProDiag, diagnostic buffer), `tia_prodiag`, `tia_get_alarms`.
3. Follow the signal: `tia_trace_signal`, cross references `tia_get_cross_references`.
4. Record for the vendor / documentation: `tia_diag_record`, `tia_diag_report`.
5. Machine manual and company service procedures: `tia_docs_search(query, source="company")`; meaning of an
   instruction error code or a TIA message `tia_docs_search(query, source="tia_help")`.

Speak the service language: what to check on the machine (sensor, fuse, valve), in what order and why. Change nothing
on the machine and write nothing to the PLC; only read.
