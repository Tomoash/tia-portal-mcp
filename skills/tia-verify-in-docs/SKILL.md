---
name: tia-verify-in-docs
description: "Use before writing code with an instruction, parameter or TIA setting you are not sure about, and when the user asks about an instruction's behaviour, an error code or a setting – search in the TIA help, company standards and the online Siemens documentation."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Verifying instructions and parameters in the documentation

Do not invent instructions, parameters or error codes. Say what you could not find and have it verified.

1. System instruction: `tia_lookup_instruction("TSEND_C")` – kind (FB with instance / function), parameters,
   availability per CPU; `did_you_mean` for typos.
2. Details in the documentation: `tia_docs_search(query, source=…)`
   * `"tia_help"` – TIA help installed on the PC (offline index; parameter tia_version, e.g. "V21"),
   * `"company"` – company standards and norms (`folder` is remembered),
   * `"siemens"` – online TIA help on docs.tia.siemens.cloud and a SiePortal link (the query goes to Siemens – no
     customer or project names),
   * `"all"` – everything at once. What is available: `action="status"`.
3. Check written SCL with `tia_check_scl_instructions(scl_source, device_name=…)` – finds invented calls.
4. Name the source in your answer (file and page, or link). The company standard takes precedence over general
   practice; point out when sources disagree.
