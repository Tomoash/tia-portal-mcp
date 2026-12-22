# TIA MCP skills 2.28.1

Ready-made procedures for AI agents that work with Siemens TIA Portal through the TIA MCP server. Each skill tells the agent which TIA MCP tools to call, in which order, and where to stop and ask the user. The skills contain no code; they need TIA MCP installed and registered in the AI client (installer: <https://benesl-automation.cz/en/tia-mcp/>).

## Install

- **Claude Code (plugin):** `/plugin install tia-mcp --marketplace Tomoash/tia-portal-mcp` (Claude Code 2.1.275 or later), or in two steps `/plugin marketplace add Tomoash/tia-portal-mcp` and `/plugin install tia-mcp@benesl-automation`.
- **Any agent with Agent Skills (skills.sh):** `npx skills add Tomoash/tia-portal-mcp`.
- **GitHub Copilot CLI:** `copilot plugin marketplace add Tomoash/tia-portal-mcp`, then `copilot plugin install tia-mcp@benesl-automation` (Agent Plugins manifest `plugin.json`).
- **OpenAI Codex by hand:** copy the `skills/tia-*` folders to `~/.agents/skills/` (all projects) or to `.agents/skills/` in a repository.
- **With TIA MCP installed:** `Install_Clients.bat` installs the skills for Claude Code and Codex automatically (`scripts\install_playbooks.py --user --lang en|cs`, Czech version included).

## Skills

| Skill | |
|---|---|
| `tia-getting-started` | Use at the start of any work with TIA Portal through TIA-MCP – connecting to TIA, project overview, write mode and the rules for working safely. |
| `tia-batch-backups` | Use when the user wants to run TIA MCP tools without chat (script, batch, CI) or back up the open project regularly with archive rotation. |
| `tia-compare-reference` | Use when the user wants to compare two projects or lines, see what changed against a reference or a released version, find a similar older project for a new specification or search across all company projects. |
| `tia-documentation` | Use when the user wants to document blocks (titles, network and variable comments), block help for Shift+F1, a fault table, an operating manual or handover documentation. |
| `tia-drives` | Use for SINAMICS drives in Startdrive – drive and telegram overview, checking and comparing parameters, parameter export, copying between drives and firmware change. |
| `tia-eplan-hardware` | Use for exchanging hardware between EPLAN and TIA (AutomationML), checking the schematic against the project, searching the hardware catalogue and comparing the hardware of two projects. |
| `tia-fat-commissioning` | Use to prepare and run FAT/SAT, a virtual FAT in PLCSIM Advanced, the I/O checklist, download to the PLC and online checks during commissioning. |
| `tia-git-team` | Use when the user wants to version a TIA project in git, connect it to GitHub/GitLab/Azure DevOps, run automatic checks, review changes or release a version. |
| `tia-hmi-unified` | Use for WinCC Unified HMI work – screens, items, dynamization, scripts, faceplates, validation, screenshots and the automatic test in simulation. |
| `tia-libraries-standard` | Use to manage the company type library (versions, project updates), check a project against the company standard and get an overview of the company's projects. |
| `tia-migration` | Use for migrating older projects – STL/AWL to SCL, WinCC Comfort to Unified, older TIA versions, S7-300/400 blocks, and projects from other PLC platforms. |
| `tia-network-opcua` | Use for IP addresses and PROFINET names (IP plan in Excel), network topology, connecting devices to PROFINET and the OPC UA server interface for MES or SCADA. |
| `tia-report-problem` | Use when the user wants to report a TIA-MCP bug or problem to the vendor (Benešl Automation) – choosing recorded errors, a preview of the report and sending it with consent. |
| `tia-requirements-analysis` | Use when the user brings a specification, enquiry or technical spec of a machine (PDF, Word, e-mail) and wants requirements, missing data, questions for the customer, a basis for an offer, a list of extra work or a specification for the project skeleton. |
| `tia-review` | Use to check the quality of a PLC program, audit a project before handover or check it against the company standard. |
| `tia-safe-change` | Use when the user wants to change a PLC program (new block, logic change, tags) – a plan with approval, snapshots, compile and review. |
| `tia-safety` | Use for work with the safety program (F-CPU, F-blocks) – overview and fingerprint of the F-program, review, F-logic from a cause and effect matrix, Safety Administration and validation. |
| `tia-service-diagnostics` | Use when a machine is stopped or reports a fault and the service technician is looking for the cause – diagnosis from the program, alarms and online values. |
| `tia-simit` | Use for virtual commissioning with SIMIT – simulation status and control, snapshots of the initial state, model signals over OPC UA, SIMIT + PLCSIM scenarios and a virtual FAT with the plant model from SIMIT. |
| `tia-software-units` | Use when the user wants to split a PLC program into Software Units (technological units, namespaces, published blocks and relations). |
| `tia-system-design` | Use to design the control system of a machine or line – I/O budget, station split, CPU choice, F-modules, PROFINET and IP plan, bill of materials – and to create the designed hardware in TIA. |
| `tia-translate-texts` | Use when the user wants to translate a TIA project (alarms, comments, HMI texts) into another language, optionally with a company glossary. |
| `tia-unit-test` | Use when the user wants to test an FB or FC – test cases from the code, generating the test block and running it in PLCSIM Advanced. |
| `tia-verify-in-docs` | Use before writing code with an instruction, parameter or TIA setting you are not sure about, and when the user asks about an instruction's behaviour, an error code or a setting – search in the TIA help, company standards and the online Siemens documentation. |

Siemens, SIMATIC, TIA Portal, WinCC and SINAMICS are trademarks of Siemens AG. TIA MCP is not a Siemens product.
