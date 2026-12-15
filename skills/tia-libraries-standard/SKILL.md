---
name: tia-libraries-standard
description: "Use to manage the company type library (versions, project updates), check a project against the company standard and get an overview of the company's projects."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Libraries and company standard

Libraries:
* Open the company library `tia_open_global_library`, types and versions `tia_library_types`, compare libraries
  `tia_library_compare`.
* Outdated instances in the project: `tia_library_check_versions`, `tia_library_update_check`.
* Update (write, after consent): `tia_library_update_project`; maintenance `tia_library_maintain`.
* New type / copy: `tia_library_create_master_copy`, insert `tia_instantiate_library_element`.

Standard:
* `tia_standard_template(out_path)` – a `tia-standard.json` template to edit (name patterns, languages, required
  library types with a minimum version, rule severity).
* `tia_standard_check(repo_dir=…)` – verdict, score, findings with advice. In CI the `standard` check in tia-ci.json.

Projects overview: `tia_projects(action="scan", folder=…)` finds projects, `tia_projects(action="add", …)` registers
them, `tia_projects()` shows their state (released version, checks, uncommitted changes) and what needs attention.
