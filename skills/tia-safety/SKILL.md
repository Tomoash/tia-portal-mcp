---
name: tia-safety
description: "Use for work with the safety program (F-CPU, F-blocks) – overview and fingerprint of the F-program, review, F-logic from a cause and effect matrix, Safety Administration and validation."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# F-CPU safety program

The outputs are an aid – they do not replace validation according to IEC 61508 / ISO 13849. Always tell the user.
Change F-blocks only on explicit instruction, and after every change point out the new F-signature and the need for
validation.

* Overview and fingerprint: `tia_safety_report(device_name, save_to="…\\safety_baseline.json")`; after a change
  `compare_with` shows which F-blocks changed. Have the user copy the official collective F-signature from Safety
  Administration.
* Review: `tia_safety_review(device_name, baseline_json=…)` – F-I/O, reintegration, dangerous patterns, changes against
  the baseline.
* F-logic from a cause and effect matrix: `tia_safety_ce_generate(device_name, block_name, matrix_xlsx=…, dry_run=True)`
  → show the networks as a table effect ← causes and the unused causes → write (`dry_run=False`) only after explicit
  consent.
* Safety Administration: `tia_safety_admin(device_name, action=…)` – password only via `password_file` /
  `password_env`, never from the chat.
* Validation (TIA V21): `tia_safety_validation`, F-I/O wiring tests (V21.1) `tia_safety_wiring_tests`.
