# TIA MCP – MCP server for Siemens TIA Portal

TIA MCP connects AI agents (Claude, ChatGPT, Gemini, GitHub Copilot, Cursor and others) to a live project in
Siemens TIA Portal V17 to V21.1 through the TIA Openness interface. You describe the task in plain language and the
agent does it in your project: PLC blocks, tags, hardware, WinCC Unified, alarms, translations, code review and
documentation.

- **611 tools** in version 2.30.0, 275 of them can change the project, the rest only read
- Separate modules for **SIMATIC AX** (23 tools), **WinCC V8** classic (14 tools, preview) and **STEP 7 V5.x**
  (27 tools, preview)
- Runs **locally on your Windows computer**, next to TIA Portal
- **Every write is backed up first**, logged and can be rolled back
- Reading and analysis are **free**; writing needs a PRO licence (free 7-day trial)

Website and documentation: <https://benesl-automation.cz/en/tia-mcp/>

![The AI writes an FB in SCL in TIA Portal, compiles it and draws the call in LAD](docs/images/ai-demo-en.webp)

## User guide (PDF)

Installation, first steps with ten ready-made prompts, what TIA MCP can do and how it keeps your project safe:

- [TIA MCP User Guide 2.22.0 (English, PDF)](docs/TIA-MCP-User-Guide-2.22.0-en.pdf)
- [TIA MCP – návod 2.22.0 (Czech, PDF)](docs/TIA-MCP-Navod-2.22.0-cs.pdf)

Both PDFs are also attached to the [2.22.0 release](https://github.com/Tomoash/tia-portal-mcp/releases/tag/v2.22.0).

What it can do, with screenshots: [docs/FEATURES.md](docs/FEATURES.md)

> This repository holds the public documentation, the tool reference and the issue tracker.
> TIA MCP is a commercial product; its source code is not published here.

## Requirements

- Windows 10 or 11 (64-bit)
- TIA Portal V17 to V21.1 with TIA Openness installed
- Windows user in the "Siemens TIA Openness" group (the installer adds you)
- An MCP client, or the built-in web interface with a local model

On a Mac or Linux, use a Windows virtual machine with TIA Portal and TIA MCP.

## Install

1. Download the installer from <https://benesl-automation.cz/licence/> (the SHA-256 checksum is next to the link).
2. Run it and choose "Install for me only". No administrator rights and no Python are needed.
3. Pick your AI clients. The installer writes only its own `tia-portal` entry and backs up the original file.

   ![Choosing AI clients in the installer](docs/images/wizard-clients-en.webp)

4. Sign out of Windows and back in once, so the Openness group membership takes effect.

Step-by-step guide with screenshots: <https://benesl-automation.cz/en/tia-mcp/instalace/>

## Supported clients

Claude Desktop, Claude Code, Cursor, VS Code with GitHub Copilot, Visual Studio 2022 / 2026, Windsurf,
Google Antigravity, Gemini CLI, OpenAI Codex and LM Studio are registered by the installer. ChatGPT, Claude.ai and
Microsoft 365 Copilot connect through remote access. Local models run through Ollama, LM Studio or vLLM, so the
project never has to leave your computer.

## Skills for Claude Code and Codex

The [`skills/`](skills/) folder holds 24 ready-made procedures for AI agents: getting started, safe PLC changes,
review, FAT and commissioning, WinCC Unified, git and CI, migration, drives, safety, documentation, service
diagnostics and more. Each one tells the agent which TIA MCP tools to use, in which order, and when to stop and ask
you. They contain no code and work only together with an installed TIA MCP.

- Claude Code: `/plugin install tia-mcp --marketplace Tomoash/tia-portal-mcp`
- Agents that support Agent Skills: `npx skills add Tomoash/tia-portal-mcp`
- OpenAI Codex by hand: copy the `skills/tia-*` folders to `~/.agents/skills/`

The TIA MCP installer adds the same skills to Claude Code and Codex on your computer, in English or Czech.
More in [skills/README.md](skills/README.md).

## What it covers

| Area | Tools | What it does |
|---|---|---|
| Service diagnostics – why the machine stopped | 8 | The PLC program traced back from the symptom, live values (OPC UA, Web API, S7, PLCSIM), device and terminal from the EPLAN PDF, the manual chapter, fault recording and a service report. Writes nothing to the PLC. |
| Guided workflows | 3 | Project handover, finishing the Unified migration, HMI test, project from a specification, virtual FAT, pre-download check and service. Tools run one after another on their own; writes wait for approval. |
| PLC – programming | 43 | SCL, LAD, FBD, DBs and UDTs, block interfaces, tags, libraries, compile and download. |
| Project from a specification | 4 | An Excel specification, a check and a plan for approval: PLC tags, data types, function blocks, DBs and translation. |
| PLC – reading and analysis | 13 | Reading blocks and DBs, cross references, call hierarchy, comparison. |
| HMI – WinCC Unified and Comfort | 52 | Screens, items, faceplates, scripts, tags, Comfort → Unified migration, screenshots. |
| Unified faceplates | 2 | Faceplate templates for a motor, valve, analog value and PID, mapping UDTs and DBs to signals and screen generation. |
| Hardware and networks | 25 | Devices, modules, addresses, IP, PROFINET, subnets, topology. |
| Commissioning | 18 | Watch and force tables, user constants, instruction reference. |
| Simulation and virtual FAT | 10 | PLCSIM Advanced: instance control, tag read/write, trace, test scenarios. |
| Virtual FAT – scenarios | 2 | Test scenarios from DBs, alarms, an I/O list and a state machine, executed in PLCSIM Advanced with tag recording to CSV. |
| Documentation, review and reports | 28 | Code review, safety report, change report, I/O checklist, operator manuals, translations. |
| Project audit | 4 | Review of all PLCs, a check across PLCs and the network, unused blocks, UDTs and tags; one verdict and a report. |
| Manual update | 1 | Comparing the source data with the previous manual version, mapping changes to chapters and applying edits with a document revision. |
| Alarms | 4 | PLC alarm export and import, alarm tables, alarms from a list. |
| Alarm review | 1 | Static review of WinCC Unified alarms and PLC messages per ISA-18.2 and EEMUA 191 with a score and a report. |
| SIMATIC SD documents | 3 | Export/import of blocks as readable text (.s7dcl) and import preview with diff. |
| Hardware as SIMATIC SD | 2 | Export and import of the whole project's hardware as readable YAML with a diff preview and a backup (TIA Portal V21.1). |
| Safety | 2 | F-signature and safety report. |
| F-program review | 1 | Extended review of an S7-1500F F-program: F-I/O, signatures and baseline, cycles and watchdog, structure. An aid, not a validation. |
| Migration from other platforms | 6 | Beckhoff, B&R, CODESYS/WAGO and Schneider → Siemens: SCL, LAD, data types, I/O, Unified HMI, axes, report; STL → SCL, GRAPH reading. |
| Technology objects | 5 | Axes, cams, measuring inputs and PID: creation, parameters, leading axes; users and roles (UMAC). |
| Software Units | 7 | Units, namespaces, relations, published blocks, moving blocks into units and checks. |
| SINAMICS drives | 7 | Startdrive: drive creation, parameters, telegrams, drive comparison and Excel export. |
| OPC UA | 11 | PLC server interfaces: generation from DBs, UANodeSet import and export. |
| IP plan and PROFINET | 13 | IP addresses and PROFINET names via Excel: export, check, apply, topology comparison. |
| Multiuser Engineering | 6 | Project servers, local sessions, object marking and check-in. |
| Engineering tools | 9 | HW catalog, EPLAN ↔ TIA (AML), library upgrade, safety from C&E matrix, unit tests, Test Suite. |
| Tracing and comparison | 1 | Signal path from the PLC to the HMI screens (tags, blocks, screens, scripts). |
| Security and users | 15 | UMAC users and roles, project and PLC protection, password policy, certificates. |
| Safety validation and F-parameters | 5 | Safety Validation Assistant (V21), activation tests, F-parameters of fail-safe modules. |
| HMI – connections, alarms and logging | 5 | WinCC Unified: HMI connections to PLCs, alarms, classes, logs, logging tags, runtime settings. |
| Fingerprints and version control | 5 | Content fingerprints of blocks, VCI workspaces, export and synchronisation with files for Git. |
| Git | 1 | Status, history, branches, merge, tags and push with a preview; never force, reset or rebase. |
| Block help | 1 | User-defined help for your own blocks (Shift+F1 in TIA) generated from code and an AI description. |
| TIA → BAVIS (web SCADA) | 1 | Generates a ready BAVIS web SCADA project from TIA data blocks, UDTs and alarms: connections, addressed tags, objects, alarms and screens. |
| Handover documentation | 1 | Handover PDF: architecture, blocks, I/O, alarms, review, fingerprints and changes since the last issue, protocol. |
| Diagnostics via CPU web server | 1 | Read-only S7-1500 Web API: operating mode, diagnostic buffer, alarms and values; trusted or pinned certificate. |
| Live PLC values | 3 | Reading values, trends and writing to a running S7-1500 through the Web API; writing is off by default, with a preview and a token. |
| Hardware – modules | 5 | Free slots, moving and copying modules, swapping for another type while keeping the configuration, module description. |
| HMI – Unified lists, scripts and tags | 20 | Text and graphic lists, global script modules, native tag export and import, limits, screen groups, rescaling to another resolution, validation, dynamizations and plant views. |
| HMI – fixes after Comfort → Unified migration | 3 | Symbol library objects to dynamic SVG widgets, truncated texts and characters in alarm texts. |
| HMI – Comfort and migration | 6 | Complete export and import of Comfort panels (screens, lists, connections, cycles, VB scripts) for migration and versioning. |
| HMI – simulation and screenshots | 3 | What the PC offers for runtime and simulation, preparing the HMI for simulation and a screenshot plan built from the navigation. |
| HMI – automated test in simulation | 2 | A test plan from the WinCC Unified project and its run against the simulation and PLCSIM Advanced: navigation, buttons, I/O fields and alarms, a report with screenshots of failures. |
| HMI runtime & screenshots | 2 | Starting and stopping the WinCC Unified simulation with confirmation, and screenshots of the screens for the manual straight from the running simulation. |
| Commissioning – extended | 7 | Transactions with rollback on error, download to a folder or card, .psc files, DB value snapshots, online connection and R/H status. |
| Drives – commissioning | 9 | Startdrive: motor data and motor codes, function modules, security, the safety acceptance test report, online actions and DCC charts. |
| Drives – firmware and parameter transfer | 6 | Changing the drive firmware version even where Change device is refused (re-creating the drive with network, telegrams, parameters and axes), rollback, copying and importing parameters. |
| Motion – servo axis and templates | 3 | A servo axis in one call (drive, PROFINET, telegram, technology object, mechanics, limits) and control blocks for a basic axis, gearing and camming. |
| Motion | 7 | Cams, interpreter programs and their mappings, connecting technology objects to hardware. |
| Safety – administration | 1 | The official collective F-signature from TIA V21, the F-program password and the F-I/O status block. |
| Libraries – maintenance | 5 | Version comparison, a check for outdated instances, harmonization, clean-up, master copies and archiving of the global library. |
| PLC – checksums and extras | 10 | Checksums, a software comparison of two PLCs, linked tags, the process image, write protection, instance DBs and alarm texts. |
| Project – identity and settings | 12 | Object IDs, project history and archiving, TIA Portal information, diagnostic settings, the PLC web server and display logo, telecontrol. |
| Offline help | 1 | Search in the bundled TIA-MCP documentation without internet – for local models and offline operation. |
| Long-running background jobs | 1 | Importing dozens of sources, compiling large PLCs and HMIs and saving in a separate process that survives a server restart; job status and cancellation. |
| Core, safeguards and project | 35 | TIA connection, status, snapshots and restore, plans with approval, write mode, search, diagnostics. |
| Project without TIA Portal | 1 | Reads a V15.1 to V21.1 project, archive or global library straight from its files: blocks, tags, hardware, screens and the content of WinCC Unified faceplates, search, source export and pictures of screens. The project is not changed. |
| Backup vs. project diff | 1 | What changed since the pre-write backup – diff against the current state of the block, UDT, table or HMI. Writes nothing. |
| Git and CI | 4 | Repository with a remote (GitHub, GitLab, Azure DevOps, Gitea), pipeline template, automatic checks with JUnit output, run history and versioned releases with a tag. |
| Standard and project portfolio | 6 | Checking the project against the company standard (naming, languages, library with versions) and the company project portfolio with status. |
| Playbooks | 1 | Procedures for common tasks – the same as skills in Claude Code and Codex, prompts in Copilot and rules in Cursor. |
| Engineering helpers | 11 | Address map and free addresses, block copy with text replacement, program checks, commissioning generators and the TIA selection passed by the add-in. |
| Error reports to the vendor | 3 | Recorded unexpected errors and a report with a preview before sending – anonymised, without the project or PLC data. |
| Licence and updates | 4 | Licence activation, checking and installing signed updates, rollback. |
| Device wiring and manuals | 1 | Siemens manuals of I/O modules, PLCs and drives downloaded to this PC after you agree to the Siemens terms: picture of the wiring page, the diagnostics table row, cause and remedy of a drive fault, hints for the program. Nothing is bundled or uploaded. |
| Online CPU service, PRONETA and SAT | 4 | CPU Web API: overview, syslog, memory card, I&M, backup and restore (restore only via an approved plan), online F-signature versus the project, network scan with PRONETA Professional and the SAT SDK. |
| Live I/O test during commissioning | 1 | The I/O checklist ticks itself off: inputs from the Web API or PLCSIM (time, who, value), outputs only after a human confirms, XLSX protocol. |
| Automatic test on a running PLC | 1 | Writes to DBs, bit memory and outputs, checks the result and restores all values; PLCSIM, Web API or S7+. A real PLC only when the user allows and confirms it. |
| HMI – Unified layers, screens as YAML and navigation | 5 | Object order (z-order) and screen layers: reading, bring to front and send to back, moving to a layer, hiding a layer; export and import of whole screens as YAML (changes from TIA Portal V21.1); navigation generator (menu buttons, screen windows, function keys) and analysis of a screen export. |
| Language conversion (LAD/FBD ↔ SCL, VB → JS) | 2 | LAD/FBD block to SCL (and SCL to LAD/FBD where possible) as a new block next to the original, with compilation and interface comparison; Comfort VB scripts to Unified JavaScript with places marked for the AI and a syntax check. |
| HMI – Unified script review and custom widgets | 3 | Review of screen and global module JavaScript, offline test of module functions in Node.js with a runtime mock, a Custom Web Control skeleton and a dynamic SVG widget from a description. |
| HMI – live Unified runtime | 13 | Reading and writing tags, active and logged alarms and logged values of a running WinCC Unified runtime via GraphQL or Open Pipe, plus an automatic alarm test with PLCSIM into the FAT report and the runtime script debugger (breakpoints, stepping, variables). |
| TIA instances and projects | 2 | Starting a TIA Portal instance with or without a window (another version too), opening a project with an upgrade or from an archive, save as. |
| Requirements, offers, system design and project comparison | 4 | Analysis of the customer's requirements (requirements with IDs, missing information), estimate of hours and hardware by company norms, extra work against the offer, automation system design (I/O budget, stations, CPU, network, bill of materials) and comparison of two projects as a whole. |
| SCL formatting by company style | 1 | Indentation, keyword case and spacing in SCL by the company style (default matches sources from TIA), diff preview, writing back to the block and code metrics. |
| Workspace for VS Code | 1 | The PLC program as source files (SCL, DBs, UDTs, tags) in a folder for VS Code and git: edit in the editor, push back to TIA with compilation and errors right on the lines, collision check against changes in TIA and a backup. |
| Programmer convenience | 8 | Opening a block or table in the TIA editor, a compile-fix loop with error causes and code snippets, bulk renaming in one transaction, project notes for the AI and magic numbers to constants. |
| Order and HMI generators | 9 | An order from library modules (BA Standard or your own set) in one plan HW → PLC → HMI, rules generating the HMI from the PLC program with safe regeneration, alarms from DB member comments, HMI tags for a whole data block, and the Siemens Automation Framework check and skeleton. |
| TIA Portal V21.1 features | 21 | Project version from ProjectInfo.txt, project check and repair, S7-1500 multicore and MUTEX, download-in-RUN estimate, hardware comparison from SIMATIC SD, Unified recipes and objects from the library, PLC firewall and secrets, CRA / IEC 62443 check, OPC UA client, F-I/O wiring tests, library translations and Startdrive V21.1. |
| Tags in Excel, blocks and animations | 3 | PLC tag tables to Excel and back, creating a block in any language with one tool and ready-made WinCC Unified object animations (visibility, colour, movement). |
| Automation and block patterns | 3 | Recovery after a TIA Portal crash, a nightly project check via Windows Task Scheduler and a library of proven SCL block patterns. |
| PLC program refactoring | 3 | Fixing all calls of a block after an interface change and inserting calls, rewiring an operand across the whole program and bulk member attributes of DBs / UDTs (HMI, OPC UA, setpoint, retain) – with a diff preview and in one transaction. |
| PROFINET network and I/O reserves | 6 | Scanning the real network without PRONETA (DCP, SNMP, LLDP), comparison with the project and a change plan, generator of IPs, names and wiring, card occupancy and I/O reserves, card wiring from their settings checked against the scan and diagnostics, topology drawing with addresses and tags (SVG, PDF, PNG, interactive HTML). |
| Data, formats and exchange | 7 | XML vs SIMATIC SD measurement, hardware lifecycle (Siemens Product Information API), S7-1200 G1 → G2 migration, checking and fixing AML from the TIA Selection Tool, EPLAN in both directions, an OPC UA companion specification wizard and MTP (VDI/VDE/NAMUR 2658) for PCS neo. |
| SIMIT simulation | 7 | Virtual commissioning with SIMIT: simulation control and snapshots via the Remote Control Interface, model signals via OPC UA and SIMIT + PLCSIM scenarios with a protocol. |
| Scheduled project backup | 1 | Archive of the open project at an interval, rotation of the last N archives and backup history in the project. |
| Safety, security and code deadlocks | 3 | Cause & effect matrix extracted from the F-program, compared with the specified matrix and tested in PLCSIM, a map of open services and encryption of the PLCs with IEC 62443 recommendations, and detection of deadlocks in sequences, handshakes, interlocks and mutexes. |
| Firmware vulnerabilities and SBOM (PRO) | 4 | Checks the project's article numbers and firmware versions against Siemens ProductCERT security advisories (CSAF) and the CISA KEV catalogue, recommended firmware and update plan, report and CycloneDX SBOM for the CRA. |

Full list with a description of every tool: [docs/TOOLS.md](docs/TOOLS.md).

## Write safety

- A local client may write after installation. Every write first saves a backup, is recorded in the audit log and
  can be rolled back. If an existing object cannot be backed up, the write is not performed.
- Project rules protect objects such as F-blocks, forbid chosen tools and can rule out any access to a real PLC. Only a
  person can change them in the web interface; the AI cannot.
- The read-only lock is switched on by the user and survives restarts. Only a person at the computer can lift it.
- Multi-step changes are prepared as a plan and run only after your approval.
- Remote clients get read-only tools until you allow writes.
- Download to a real PLC and writing values to a running PLC are off until you enable them, and then each one
  needs a preview and a confirmation.

More: <https://benesl-automation.cz/en/tia-mcp/data-a-know-how/>

## Price

| | |
|---|---|
| Reading and analysis | free, no time limit |
| Trial | 7 days, 1 workstation, all tools, 50 project writes |
| PRO | 295 € per computer per year, excl. VAT; 250 € each from 3 computers; 220 € each from 10 computers |
| ENTERPRISE | more than 20 computers, on request |

The licence is bound to the workstation and verified offline. Updates are digitally signed.

## Support and feedback

- Bugs and feature requests: open an issue in this repository. Do not attach customer projects or passwords.
- Licences: <licence@benesl-automation.cz>
- Release notes: [GitHub releases](https://github.com/Tomoash/tia-portal-mcp/releases), [CHANGELOG.md](CHANGELOG.md),
  <https://benesl-automation.cz/en/tia-mcp/novinky/>

## Trademarks

Siemens, SIMATIC, TIA Portal, WinCC, STEP 7 and Openness are trademarks of Siemens AG. TIA MCP is an independent
product of Benešl Automation and is not a Siemens product. It contains no Siemens components. Claude, ChatGPT,
Gemini, Copilot and Cursor are trademarks of their respective owners.
