---
name: tia-requirements-analysis
description: "Use when the user brings a specification, enquiry or technical spec of a machine (PDF, Word, e-mail) and wants requirements, missing data, questions for the customer or a specification for the project skeleton."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Analysing a customer specification

TIA Portal is not needed. You read the customer document; TIA-MCP turns your structure into a specification and checks.

1. `tia_requirements(action="checklist")` – areas the specification should cover (scope, standards, safety, control
   system, I/O, drives, networks, HMI, modes, faults, remote access, environment, documentation, acceptance).
2. Go through the specification area by area and build the `analysis`: requirements (`text`, `category`, `priority`,
   `verification`, `source` = chapter / page), equipment (`tag`, `type` Motor / Valve / Analog / PID, `station`,
   ranges, `drive` VFD for inverters), signals if the specification has them, safety functions with PL / SIL, open
   questions and assumptions. **Do not fill gaps** – what is missing or unclear goes to `open_questions`, not to
   requirements.
3. `tia_requirements(action="write", analysis=…, out_path="…\\specification.xlsx", out_md="…\\analysis.md")`.
   Fix errors (duplicate IDs, tags) and call again. Show the user a summary: number of requirements, I/O budget,
   completeness and questions for the customer (from out_md, ready to send).
4. After the customer's answers (column Answer in the Open points sheet):
   `tia_requirements(action="check", spec_path=…)`.
5. Next steps: system design (skill tia-system-design), a similar older project
   `tia_projects(action="similar", spec_path=…)`, program skeleton `tia_spec_preview` → `tia_spec_plan`.
6. At FAT / handover: `tia_requirements(action="trace", spec_path=…, export_dir=…, test_files=[…])` – what is not
   implemented or verified. Put the requirement ID (REQ-012) into the network title or block comment.

Safety functions and PL / SIL are confirmed by the risk assessment, not by this overview – always tell the user.
