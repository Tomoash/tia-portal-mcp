---
name: tia-system-design
description: "Use to design the control system of a machine or line – I/O budget, station split, CPU choice, F-modules, PROFINET and IP plan, bill of materials – and to create the designed hardware in TIA."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Automation system design

1. The input is a specification from `tia_requirements` (or `tia_spec_template` / `tia_spec_machine_template`).
   Without one, start with the skill tia-requirements-analysis.
2. `tia_architecture_propose(spec_path=…, reserve_percent=20, hmi_panels=…, out_md="…\\design.md",
   out_xlsx="…\\design.xlsx", out_json="…\\design.json")`. When TIA V18+ is running add `verify=True` – order numbers
   are checked in the TIA catalogue.
3. Show the user: the CPU (and why an F-CPU), stations with modules, I/O with reserve, IP plan, bill of materials and
   **open points** (power supply, cabinet, drive and HMI types, station split by machine layout). Draw the topology
   from `mermaid`. The bill of materials is a candidate, not an order – highlight items with "verified: no".
4. Other modules or CPU thresholds: your own catalogue (`catalog_path`, pattern `core/data/architecture_catalog.json`).
5. Create the hardware in the open project only after the user agrees with the design:
   `tia_architecture_plan(architecture_json="…\\design.json")` → `tia_plan_show` → after explicit consent
   `tia_plan_approve` → `tia_plan_execute`. Find missing order numbers (`missing`) with `tia_hw_catalog`.
6. Network and addresses: `tia_connect_profinet` for each station and drive, IPs from the design's IP plan, check with
   `tia_network_topology`. Program skeleton: `tia_spec_preview` → `tia_spec_plan`.
