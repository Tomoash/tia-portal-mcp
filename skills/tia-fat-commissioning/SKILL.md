---
name: tia-fat-commissioning
description: "Use to prepare and run FAT/SAT, a virtual FAT in PLCSIM Advanced, the I/O checklist, download to the PLC and online checks during commissioning."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# FAT and commissioning

Documents: `tia_export_io_checklist` (XLSX with OK/NOK), for an F-CPU `tia_safety_report`, handover document
`tia_handover_doc`, alarms `tia_alarm_table`.

Protocols filled from the project: `tia_export_io_checklist(kind="panel" | "fat" | "install" | "sat" | "all")` – control
cabinet check, FAT, installation and SAT (modules, IP, PROFINET names, screens, F-signature, I/O). Add the specification
with `options={"spec_path": …}`, a performed `tia_io_test` with `io_session`, the company's own checks with `checks_path`.
For a tablet or phone use an `out_path` ending in `.fatsat.json`; `options.screens="layout"` adds the HMI screens.
Results and measured values are entered by a person, do not fill them in. Tell the user what could not be read
(`not_read`).

Virtual FAT: `tia_vfat_plan` (scenario from the project) → show it → `tia_download_to_plcsim` → `tia_vfat_run`
(protocol). Single tests `tia_plcsim_test`, reading and writing signals `tia_plcsim_read` / `tia_plcsim_write`.
If the PLC should end in its original state or the test will be repeated (edit, download, test again), use
`tia_plc_test`: `reset` = initial state, `steps` = steps; it restores every written value at the end.
If the program must be checked against machine behaviour (level, temperature, parts on a conveyor), add the
`process` parameter to `tia_vfat_plan` – a tank, heating or conveyor model linked to the motors, valves and
measurements of the plan – and write cases from the program (`@Tank.set_level`, check `@Tank.max_level_pct<=95`).
Have the user confirm the model parameters (flows, volume); do not invent them.

Online at the machine (always only with the user's consent, the machine may be moving):
* `tia_accessible_devices`, `tia_online_status`, offline/online comparison `tia_compare_online`.
* `tia_download_to_plc` – before downloading show what will be loaded and warn about the CPU STOP.
* Monitoring and forcing: `tia_write_watch_table`, `tia_write_force_table`, `tia_plc_live_read`.

Never write to a running machine (`tia_plc_live_write`, `tia_plc_test`, force) without explicit consent and a description
of the impact. Propose an automatic test on a real PLC (`tia_plc_test` with `source="webapi"` or `"s7plus"`) only after it
passed in PLCSIM. Add `stop_if` to commands, and tell the user at once when the result has `warning` or `not_restored`.
