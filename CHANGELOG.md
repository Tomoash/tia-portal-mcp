# Changelog

Main new features only. Full release notes: <https://benesl-automation.cz/en/tia-mcp/novinky/>

## 2.25.1 – 16 December 2026

Bugfix release. 563 tools.

- **WinCC Unified screens swapped between two TIA Portal instances:** when YAML screens were exported or imported in
  two TIA Portal instances at the same time, TIA Portal Openness could mix up the `.yml` files, so screens of one
  project ended up in the other. Exporting and importing documents (WinCC Unified screens, lists, scripts, tags and
  the task scheduler, SIMATIC SD and hardware) now runs one at a time on the whole PC, also across processes. Other
  tools on different instances still run in parallel. A screen export also checks that the file holds that screen.
- **`tia_hmi_unified_layers` on V21.1** no longer restores a screen from the backup only because the import reordered
  its dynamizations or events. Their content is still compared, in any order (also for `tia_hmi_unified_draw`).
- **HMI tag properties on TIA Portal V20:** `tia_hmi_unified_attribute_info` with a `tag:` target no longer fails with
  the Openness error "Property : ConfirmationType not found". It returns the names and values of the tag's properties
  and says that TIA Portal did not report which of them can be written, as `tia_hmi_unified_tag_details` does since
  2.25.0.

## 2.25.0 – 15 December 2026

New TIA Portal instances from the AI, safer block edits, PLC refactoring, tests without PLCSIM and the live WinCC
Unified runtime. 563 tools.

- **New TIA Portal instance with or without a window:** `tia_start_instance` starts TIA Portal in the version the
  project needs and makes it the active instance. `open_project` can open a project in a new instance, convert a
  project from an older version into a copy, and unpack a `.zap` archive. `save_project_as` saves a copy and continues
  in it. A long job on one instance no longer blocks tools on another instance or another TIA Portal version.
- **Safer block edits:** `tia_edit_block` changes only part of a block (a piece of SCL or a single LAD/FBD network)
  instead of rewriting the whole block. A write that adds new compile errors to a block that compiled before is rolled
  back from the backup. A block changed by a person in TIA Portal after the AI read it is not overwritten. Plans that
  touch safety, hardware, networks or a real PLC can require approval by two different people.
- **PLC refactoring:** `tia_block_calls` updates every call of an FB or FC after its interface changes (SCL and
  LAD/FBD, in one TIA Portal transaction), `tia_replace_operands` rewires an operand across the whole program, and
  `tia_set_member_attributes` sets HMI access, setpoint and retain flags for many DB and UDT members at once.
- **Everyday programming:** `tia_show` opens an object in the TIA Portal editor, `tia_compile_fix` groups compile
  errors with their likely cause and fix, `tia_auto_declare` adds missing declarations, `tia_rename_bulk` renames or
  renumbers many objects in one transaction, `tia_project_notes` keeps conventions and decisions for the AI, and
  `tia_extract_constants` turns repeated literals into constants. `tia_scl_format` formats SCL to a house style, and
  code reviews report complexity metrics and accept justified exceptions marked in the code.
- **Tests:** `tia_scl_test` runs unit tests of SCL blocks on the PC without PLCSIM, in milliseconds. `tia_io_test`
  runs the I/O check at commissioning against the real PLC or PLCSIM Advanced and writes an XLSX report. Unit tests
  gain edge-case tests for FBs, SCL branch coverage, faster PLC time and power-cycle tests in PLCSIM Advanced.
- **Live WinCC Unified runtime:** the `tia_hmi_rt_*` tools read and write tags, list and acknowledge alarms, read
  logged values and alarms, and test HMI alarms together with PLCSIM, through the runtime's GraphQL interface or Open
  Pipe. A script debugger attaches to the runtime, also on another PC or panel.
- **WinCC Unified engineering:** on V21.1 a whole screen is drawn with a single YAML import, a navigation generator
  builds menus from the screen tree, and new tools cover HMI UDTs, recipes, plant objects and the task scheduler.
  `tia_hmi_unified_lint` checks HMI tags against the PLC, `tia_hmi_unified_script_review` reviews and tests JavaScript,
  and `tia_hmi_unified_generate_widget` creates custom web controls and SVG objects.
- **Conversion and migration:** `tia_convert_block` converts LAD/FBD blocks to SCL (and SCL to LAD/FBD where
  possible), `tia_hmi_convert_vbscript` converts WinCC Comfort/Advanced VB scripts to Unified JavaScript, and the
  migration tools now convert Rockwell Studio 5000 (L5X) exports and STEP 7 V5.x (Classic) STL sources with
  their symbol tables.
- **VS Code and documentation:** `tia_workspace` keeps a PLC program as files for VS Code and git and pushes changes
  back with a compile; a VS Code extension is included as a preview. `tia_docs_search` searches the TIA Portal help
  installed on the PC and company standards, and `tia_explain_status` explains STATUS and ErrorID codes of
  communication, Modbus and motion instructions.
- **Data protection for cloud models:** IP and MAC addresses, user names, comments, passwords and your own terms
  (such as the customer's name) can be masked before results leave the PC. The mapping stays on the PC and every
  sent result is logged. It is switched on in the web interface, and the AI cannot switch it off.
- **TIA Portal Add-In 2.11:** hand a selected object over to the AI together with a task, also from Devices &
  networks and from libraries, and commit only selected objects to git.
- **Skills for Claude Code and Codex:** 22 ready-made procedures in `skills/` (review, unit tests, migration,
  documentation, service diagnostics and more). This repository can be added as a Claude Code plugin marketplace.
- **Fixes from field logs:** Openness process crashes at the TIA Portal limit of 500,000 objects, faster import of
  Unified alarms, screenshots through Microsoft Edge when Playwright has no browser, and clearer reasons when TIA
  Portal rejects an imported network.

## 2.24.1 – 13 December 2026

Bugfix release. 524 tools.

- **Import with texts in a language the project does not have:** importing a PLC data type, a block, a PLC tag table
  or an HMI screen or tag table from XML no longer fails when the XML has comments or titles in a language that the
  target project does not use. A language that TIA Portal supports is switched on in the project. Texts in a language
  that TIA Portal does not know are left out of a copy of the file, and the original file is not changed. The result
  lists what changed. With `cultures='skip'`, no language is switched on and such texts are only left out. Both
  options also work before TIA Portal V20.

## 2.24.0 – 9 December 2026

Several TIA Portal instances and versions at once, faster reads and leaner tool definitions. 524 tools.

- **Several TIA Portal instances at once:** TIA MCP keeps a connection to every TIA Portal instance you connect to.
  One is active, and any tool can be run on another open instance by process ID or project name without switching, for
  example to compare two open projects. Calls to TIA Portal are still processed one after another, so a long job on
  one instance delays work on another.
- **Different TIA Portal versions without a restart:** for an instance of another version, for example V21.1 next to
  V21, TIA MCP starts its own helper process and passes the tools on to it. The server and the AI client keep running.
- **Leaner tool definitions:** the definitions an AI client sends to the model in every conversation shrank from about
  138 thousand to 84 thousand tokens in the full profile, and from 24–27 thousand to 15–17 thousand in the profiles of
  up to 128 tools. A new `core` profile with the 41 most used tools takes about 5 thousand; the other tools stay
  available through tool search. The installer picks a profile to suit each AI client.
- **English tool descriptions by default:** descriptions for the AI client are now English by default, because Czech
  costs about twice the tokens for the same content. The model still answers in your language; `TIA_MCP_TOOL_LANG=cs`
  or `de` switches the descriptions.
- **Compact results:** results are sent as JSON without indentation, large data blocks are read without expanding
  every instance of a data type (a DB with 84 instances takes 9.5 thousand tokens instead of 57 thousand, the full
  listing is available on request), and an oversized result is saved to a file with a preview.
- **Faster reads:** the project structure and block exports are remembered until the project changes, the server
  status returns immediately, after a write only the written blocks are compiled, and the job status waits for the job
  to finish instead of being polled.
- **A TIA Portal crash is not hidden:** when TIA Portal crashes in the middle of a tool or a background job, TIA MCP
  returns a clear error with what was completed, even when the tool itself caught the error. Log files are rotated.

## 2.23.0 – 9 December 2026

TIA Portal V21.1 and a firmware vulnerability check. 524 tools.

- **A V21 project stays in V21.** On TIA Portal V21.1, TIA MCP saves a project so that it can still be opened in V21
  and upgrades it to the new version only when explicitly told to. When opening a project it reads which TIA Portal
  version the project is for and rejects a project for a newer version with a clear message.
- **Download in RUN or in STOP?** From the git diff, TIA MCP estimates whether changes can be downloaded to the CPU in
  RUN, with reinitialisation, or only in STOP, based on the CPU family and firmware and on changes to the F-program and
  hardware. The web interface has new tabs for this and for comparing the hardware of two versions from SIMATIC SD.
- **Change impact before you make the change:** before changing a block, DB, UDT or tag, TIA MCP lists the blocks
  that use it, the call chain up to the OB, the data blocks reinitialised on download, whether the F-program and its
  acceptance test are affected and which HMI screens need recompiling, with a risk rating.
- **Multicore S7-1500:** a concurrency check based on the assignment of OBs to cores (data shared between cores
  without a MUTEX, opposite lock order, unbalanced locks) and an SCL template for a MUTEX.
- **More of TIA Portal V21.1:** WinCC Unified recipes with Excel export and import, Unified objects from library
  master copies, Unified screens and tags in Git, the OPC UA client in the S7-1500, F-I/O wiring tests in the Safety
  Validation Assistant, the PLC firewall and secret store, a CRA / IEC 62443-3-3 checklist, library text
  translations, tag table validation without compiling and Startdrive V21.1 functions.
- **Firmware vulnerability check (PRO licence):** article numbers and firmware of all devices in the project checked
  against Siemens ProductCERT security advisories and the CISA KEV catalogue, with the recommended firmware,
  mitigations, an update plan and an SBOM in CycloneDX format. The database is downloaded directly from Siemens and
  CISA and can be moved to a PC without internet access.
- **Tools that AI clients understand:** every tool carries the standard MCP annotations (read-only, changes the
  project, may overwrite, talks to a device on the network), so clients such as VS Code with GitHub Copilot or ChatGPT
  run reads without needless confirmations and ask before changes. Tool descriptions are also available in English
  or German (`TIA_MCP_TOOL_LANG`); the English installer sets English.
- **TIA Portal V15, V15.1 and V16 in preview:** connect, read and export projects and generate blocks; functions the
  older Openness lacks are refused with a clear message. Verified live on V16, not yet on V15 and V15.1.
- **Licences and recovery:** the diagnostics check the licences in the Automation License Manager against the
  installed TIA Portal versions (V21.1 needs a STEP 7 Professional V21.1 licence). After a TIA Portal crash, TIA MCP
  restarts it and reopens the last project; interrupted writes are not repeated.
- **Nightly check and block patterns:** a project check scheduled in Windows Task Scheduler on a copy of the project,
  and SCL block patterns (motor, valve, analog input, scaling, debounce, delayed fault, operating hours, step
  sequence, blinker).
- **Excel, PLCSIM and Unified animations:** PLC tag tables and Unified alarms via Excel with a preview of changes,
  named PLCSIM Advanced memory snapshots, a virtual FAT that always starts from the same state, and ready-made Unified
  animations.

Some V21.1 features need a STEP 7 Professional V21.1 licence. Some V21.1 features, such as responsive Unified screens,
are not yet available through the Openness interface.

Download: <https://benesl-automation.cz/licence/>

## 2.22.2 – 1 December 2026

Bugfix release. 492 tools.

- **Clear message when TIA Portal crashes during a write.** If TIA Portal crashes while TIA MCP writes, for example
  while setting properties of many WinCC Unified objects at once, the tool now reports the crash with the object type
  and properties involved and what was written before it, instead of an unclear "disposed object" error.
- A crash during a write is no longer blamed on reading the backup that precedes the write, so those parts of objects
  are no longer skipped on later reads.

## 2.22.1 – 30 November 2026

SIMATIC SD and more precise error reports. 492 tools.

- **Projects in Git in SIMATIC SD format.** The Git export can store blocks and UDTs as SIMATIC SD documents
  (.s7dcl, TIA Portal V20 and later) instead of or next to XML, so differences between versions read like the text
  TIA Portal V21.1 shows in its editor.
- **Hardware as SIMATIC SD** (TIA Portal V21.1): export the hardware of the whole project as YAML and import it back,
  with a diff preview and a backup of the current hardware before the import.
- **WinCC Unified screens in YAML** (TIA Portal V21.1): export and import screens for Git and HMI reviews, bulk text
  edits and moving screens between devices. A screen replaced by the import is backed up first.
- **Hardware plan from the system design**: an ET 200SP server module in every station, stations connected to the
  CPU over PROFINET with IP addresses and names from the IP plan, module potential groups also on TIA Portal V21.1.
- **Error reports with technical context**: device type, article number and firmware, installed TIA Portal products
  and the licence number. The customer name, licence key and device name are not sent. Licence agreement version 1.3.
- **Missing safety program permission** is no longer reported as an error; TIA MCP explains how to log in to the
  F-CPU or as a user allowed to modify the safety program.

Download: <https://benesl-automation.cz/licence/>

## 2.22.0 – 27 November 2026

From requirements to system design. 488 tools, verified on TIA Portal V21 and V21.1.

- **Customer requirements analysis.** The AI reads requirements from a PDF, Word document or e-mail and TIA MCP
  turns them into a specification: numbered requirements, safety functions, open points and an I/O count.
- **Automation system design.** The specification becomes a hardware design: ET 200SP stations with modules,
  an F-CPU when there are safety signals, CPU class, drives, HMI, IP plan, topology and a bill of materials.
  Article numbers are checked in the TIA Portal catalogue first.
- **Project comparison and references.** Compare two projects as a whole, even without TIA Portal, and find the
  earlier job most similar to a new assignment.
- **SINAMICS drive firmware change** with a plan, a backup and rollback. Verified with a G120C drive;
  S120 multi-axis drives remain manual work in Startdrive.
- **Drive parameter transfer** between drives or through Excel; only differences are written and read back.
- **Servo axis, gearing and kinematics** on the S7-1500T.
- **Helpers for everyday work**: address map, block copy with renaming, open items before the FAT, retentive data
  overview, watch table from a block, analog scaling, memory bits to a data block.
- **Send to Claude from TIA Portal**: select blocks, tags or devices in the project tree and hand them to the AI.
- **A person confirms changes to the PLC**: downloads and live writes are confirmed over a preview the AI cannot rewrite.
- **WinCC Unified alarms from CSV** and screen layers and object order (layers on TIA Portal V21.1 only).

Download: <https://benesl-automation.cz/licence/>
