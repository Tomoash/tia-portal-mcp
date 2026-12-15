---
name: tia-drives
description: "Use for SINAMICS drives in Startdrive – drive and telegram overview, checking and comparing parameters, parameter export, copying between drives and firmware change."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# SINAMICS drives

* Overview: `tia_drives` – drives, drive objects, telegrams, max. speed, motor data. Point out mismatches (telegram
  vs. axis, zero motor data).
* Parameters: `tia_drive_params(device_name, params="p1082, 1120-1121", text="ramp")`; export to Excel
  `tia_drive_export_params(device_name, out_path)`.
* Series machines and drive replacement: `tia_drive_compare(device_a, device_b, params=…)`, then
  `tia_drive_copy_params(source_device, target_device, dry_run=True)` → show the changes → after consent
  `dry_run=False`.
* Telegram: `tia_drive_telegram(device_name, telegram_number)` – Startdrive changes it only for a drive on the PLC's IO
  system.
* Firmware: `tia_drive_change_firmware(device_name, version=…, dry_run=True)` → show the plan → after consent
  `dry_run=False` (a backup of the old drive stays in the project).
* Safety Integrated (TIA V21): acceptance test `tia_drive_safety_acceptance` – protocol for the acceptance, nothing more.

Change Safety Integrated parameters (`include_safety`) only on explicit instruction and remind about a new acceptance
test.
