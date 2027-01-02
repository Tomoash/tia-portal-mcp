# Changelog

Main new features only. Full release notes: <https://benesl-automation.cz/en/tia-mcp/novinky/>

## 2.30.0 – 2 January 2027

Projects and the program in the PLC are read without TIA Portal, versions of a project are compared line by line, and
errors reported by customers are fixed.

- **Projects without TIA Portal (`tia_offline_project`):** reads a project, archive or global library from V19 to V21.1
  straight from its files, even if TIA Portal is not installed. Blocks, types, tags, hardware, screens, alarms and
  scripts, search, source export and pictures of screens, including the content of WinCC Unified faceplates. V15.1 to V18
  and STEP 7 V5.x projects can be read too, with a warning or as STL. The project is not changed.
- **Comparing two to twelve project versions** by content, not by time, in `tia_offline_project` and PNscope: blocks, start
  values, types, tags, hardware and screens drawn before and after the change. Reports in HTML, PDF and Excel.
- **PNscope: does the PLC match the backup?** Reads the program from an S7-1500 or S7-1200 and compares it with an archive
  or project, and shows the block code with live values. Nothing is written to the PLC. Tested on PLCSIM Advanced with a
  CPU 1513-1 PN, not yet on a real PLC.
- **PLC values against the start values in the project,** so you know what a download would overwrite.
- **HMI tags from a whole data block (`tia_hmi_tags_from_db`)** for WinCC Unified and Comfort, including structures, UDTs
  and arrays. It shows a preview first, and running it again adds only the new members. Tested in TIA Portal V21 and V21.1.
- **What to test again after a change (`tia_change_impact`):** unit tests, virtual FAT cases, HMI tests, FAT and SAT
  protocol lines and customer requirements, each with the reason and the last result.
- **FAT/SAT reports in the browser,** a new application: checklists and an I/O test pre-filled from the project, defects
  with photos, a signature and a PDF. Not yet tested on a real tablet.
- **HMI test against a reference:** `tia_hmi_test_run` with `save_references=True` stores screenshots, later runs show what
  moved or disappeared on the screens.
- **PNscope preview: network inventory and vulnerabilities.** Devices and modules with firmware versions compared with
  Siemens ProductCERT advisories and the CISA KEV catalogue. Not yet tested on a real network.
- **Importing into a WinCC Comfort panel:** when TIA Portal rejects the file, the error names the tag or element, the line
  and the fix, also inside a transaction and a plan. A file that is clearly broken is not sent to TIA Portal.
- **Fixed in `tia_edit_block`:** editing a data block or a UDT ended with an export error.
- **Fixed when exporting Comfort screens and tag tables:** after "Access to a disposed object" the export is repeated, and
  if that does not help, the error says what to close.
- **Fixed with WinCC Unified panels of an older version:** reading HMI tags or runtime settings of a panel older than
  TIA Portal itself closed TIA Portal. Tested in V19, V20 and V21.1.
- **Fixed in cross references and diagnostics:** variables in a global DB were reported as never written.
- **Fixed in the live Unified panel:** a denied access no longer looks like an empty result, acknowledging alarms works on
  PC Runtime, and `tia_hmi_runtime_control` stops the simulation.
- **PROFINET scan:** a station is queried only through the network adapter it answered on.

611 tools (2 new), 275 of them can change the project.

## 2.29.0 – 31 December 2026

Safeguards the AI cannot change, a small default tool set, SCL versions compared cycle by cycle, your own web pages in
the S7-1500, an automatic test on a running PLC, the Siemens Automation Framework, a preview of a STEP 7 V5.x
module and a larger PNscope that now also speaks English and German.

- **Project rules the AI cannot change:** protected objects such as F-blocks, forbidden tools and a ban on touching a
  real PLC, for one project or for all. Only a person can change them in the web interface, optionally with an
  administrator password. They apply to every client, to background jobs and to the separate modules.
- **Passwords stay out of the chat:** with `password_file="ask"` you type the password into a window on your computer.
- **Write log with a hash chain:** later edits, deleted, inserted or reordered lines are detected.
- **44 tools by default instead of all 609.** The model finds the others with `tia_find_tools` and runs them with
  `tia_call_tool`. The first prompt measured about 12,000 tokens instead of about 160,000. A profile you chose earlier
  does not change; the full set comes back with `TIA_MCP_PROFILE=full`.
- **`tia_scl_test(compare_with=…)`** runs the old and the new version of an SCL block side by side on the PC and reports
  every cycle in which they differ, before the change is imported into the project.
- **Your own web pages in the S7-1500** over the CPU Web API, at runtime and without TIA Portal: preview with checks,
  backup of the existing application, approval by a person (`tia_cpu_service_write`, action `webapp_deploy`).
- **`tia_plc_test`, automatic test on a running PLC:** writes values to DBs, bit memory and outputs, waits, checks how the
  program reacts and restores the original values, even after an error or a cancel. Runs in PLCSIM Advanced and on a real
  PLC over the Web API or S7+. A real PLC is off until the user turns it on, and every preview has to be confirmed.
- **Confirming a write to a running PLC** (`tia_plc_live_write`) now shows the address of the PLC next to its name.
- **`tia_saf`:** checks a PLC program against the Siemens Automation Framework V2.2 and V3.0 and prepares a skeleton of
  units and equipment modules as a plan for approval.
- **STEP 7 V5.x module, preview** (27 tools, separate server) for the S7-300 and S7-400: reads projects, exports programs,
  finds the use of addresses and blocks that are never called, changes blocks through STL sources and prepares the
  migration to TIA Portal. Writing to the project is previewed and backed up; access to the CPU is off by default.
  Tested on trial projects with STEP 7 V5.7 SP2.
- **Before you use the STEP 7 module:** importing an STL source makes STEP 7 rewrite its auxiliary `ApiLog` folder in
  every project on its list, not only in the open one. The module says so before the first import and backs the folders
  up. With the Claude app for Windows, start `STEP7_most.bat` first.
- **PNscope in English and German,** with up to 20 PLCs connected at once: signals of different PLCs in one chart, one
  list of alarms and a log of connection outages. Variables are picked from an expandable tree with live values.
- **PNscope previews:** reading PLCs of other brands (Beckhoff TwinCAT, OPC UA, Modbus TCP, Teco Tecomat, AMiT over
  Modbus TCP, Rockwell ControlLogix and CompactLogix, Mitsubishi MELSEC), data collection with downtime and program
  change tracking, a PROFINET network watchdog, and finding out why an output is off, also on a tablet. They have been
  tested only against simulators and test servers.
- **Machine software passport,** a new application installed with TIA MCP: for each machine it records the software
  versions, who changed them, when and why, compares blocks between versions and issues the passport as a PDF in Czech,
  English or German. It supports the work on Regulation (EU) 2023/1230 and is not an assessment or proof of conformity.
  Its screens are in Czech only for now.
- **TIA Portal V21.1, found in live tests:** `.ap21_1` projects and `.zap21_1` archives, WinCC Unified text and graphic
  lists, and clearer errors for the hardware import, which V21.1 allows only into an empty project.
- **SCL compile errors** now point to the right line, also in the VS Code extension 0.1.1. Named constants no longer
  disappear from the code that is read, and `tia_generate_state_machine` works with SCL blocks from TIA Portal.
- **Fixed when reading SCL blocks:** built-in functions such as `LIMIT`, `ABS` or `REAL_TO_INT` no longer lose their name.
- **Fixed with PLCSIM Advanced:** stepping runs exactly the number of cycles you ask for, and `tia_download_run_check` no
  longer promises a download without reinitialization when it cannot tell whether the block allows it.
- **Minimum cycle time of a CPU:** `tia_set_object_property` refuses to write it, because the write closed TIA Portal V21.
- **WinCC Comfort tags of the type `String`** are refused before the import, because TIA Portal closes itself after
  rejecting such a file and unsaved changes would be lost.
- **Batch import into a Comfort panel** (`tia_hmi_comfort_import_all`) stops at a file that TIA Portal rejects while closing
  itself, and names the file, the reason and the files that were not imported.
- **Breaking change:** `tia_drive_security` and `tia_hmi_unified_screenshots` no longer take `password`. Use
  `password_file` or `password_env`.
- **Drive migration:** `tia_drive_migrate` has a rule for every parameter of MICROMASTER 420, 430 and 440, reads real
  exports from STARTER 5.7 and checks values against the ranges of the G120. Tested on complete exports and by offline
  writes in TIA Portal V21, not on a real drive.
- **Writing drive parameters:** writing an integer such as `p1300` could close TIA Portal V21. Values are now sent in the
  type the parameter has, and `tia_drive_set_params` reports values that Startdrive did not accept.
- **Fixed in `tia_drive_migrate`:** the current limit P0640 of a MICROMASTER 4 is a percentage and is now converted to
  amps. If you migrated such a drive with an earlier version, check p0640 in the new drive.
- **Fixed in the firmware vulnerability check:** fixed firmware versions are no longer reported, and advisories issued
  only for a product family are found.
- **Importing HMI screens and tag tables:** when TIA Portal rejects the file, the error names the object, the property
  and the line. For an unknown data type of a WinCC Comfort tag it gives the right one (`WString` instead of `String`)
  and lists all tags with the same mistake.

The automatic test and PNscope with two PLCs were tested in PLCSIM Advanced V8.0. Not yet tested on real equipment: these
two, uploading web pages to a CPU and the connection of the STEP 7 module to a CPU. STEP 7 V5.5 and V5.6 are not tested
either.

609 tools (2 new), 274 of them can change the project.

## 2.28.1 – 23 December 2026

Bugfix release for 2.28.0.

- **WinCC Unified:** `tia_hmi_unified_screen_items` failed with "Collection was modified" when objects were added to or
  deleted from the screen in TIA Portal during the read. The list of objects is now taken first and their properties are
  read afterwards; objects deleted in the meantime are skipped and counted. The other Unified tools read screens, tags
  and alarms the same way.
- `tia_hmi_rules_apply` returns the full TIA Portal message when a widget cannot be created and says when the project
  has to be reopened.
- Importing a Unified screen from YAML is tried again when another process still holds the file ("Access is denied").
- **Security:** the web GUI is now built from exactly the library versions that passed the vulnerability check, including
  `es-toolkit` 1.54.0 (GHSA-mc5p-3gj7-h877).

## 2.28.0 – 22 December 2026

Functions that were missing in everyday work. The PLC and hardware tools were tested on trial projects in TIA Portal V20
and V21 and the WinCC Unified tools in V21.1, and the findings are fixed.

- **Change a DB without losing values:** `tia_download_run_check` lists the DBs whose structure a download changes and
  what happens to their values. `tia_db_snapshot` saves all values and compares them with an earlier snapshot, and a
  guided workflow restores the lost ones. A person approves every write to the PLC.
- **LAD and FBD in Git with their wiring:** diffs also show rewired elements. New repositories have it at once, existing
  ones are switched on once with `tia_git_commit(…, wiring=True)`. Update TIA MCP for the whole team first.
- `tia_git_commit(check="warn" | "block")` checks the company rules on the changed objects before the commit.
- **Who writes this variable:** `tia_where_used(symbol, deep=True)` also finds writes through a structure passed to a
  block, an FB instance or an assignment of the whole structure.
- **Offers and extra work** in `tia_requirements`: hours and hardware from your own norms and rates, and a comparison of
  a new specification with the offer. Missing norms are reported, not estimated.
- **Protocols** for the control cabinet, FAT, installation and SAT filled from the project
  (`tia_export_io_checklist(kind=…)`).
- **Machinery Regulation (EU) 2023/1230**, applicable from 20 January 2027: `tia_security_cra_check` with
  `regulation="machinery"` checks the software requirements and writes a protocol. It is not a conformity assessment.
- **`tia_mtp`:** Module Type Package files (VDI/VDE/NAMUR 2658) from PLC data blocks, check and comparison. Screens are
  not exported.
- **`tia_plc_tree`** (folders, moving, deleting and numbering of blocks, types and tables) and **`tia_device_manage`**
  (renaming and removing devices and modules, PROFINET device numbers).
- **Start values in Excel** with a type check, only changed cells are written back.
- **Slow WinCC Unified panel:** `tia_hmi_unified_lint(checks=["performance"])` compares screens with the limits of the
  panel and counts tag reads per second.
- `tia_explain_status` knows the `MC_` instructions of the S7-1500 and S7-1500T and the full Modbus TCP tables.
- **Fixed:** FB calls in LAD without a wired EN, removal of call parameters that the block still uses, moving M memory
  to a DB, DB numbers in the STEP 7 conversion, BICO sources of drives, incomplete snapshots of large DBs, Unified
  screens drawn through YAML according to real exports of TIA Portal V21.1. SVG widgets can be placed on a screen,
  `SetBit` from VBScript compiles, and formatted text that TIA rejects is written without formatting, with a warning.

Not yet tested on real equipment: restoring DB values after a download to a PLC, the protocols and the Machinery
Regulation check on a real project, measurements on a panel and loading an `.mtp` file into SIMATIC PCS neo,
and the tools for a running WinCC Unified simulation.

607 tools (3 new), 273 of them can change the project.

## 2.27.1 – 21 December 2026

Bugfix release for 2.27.0.

- **TIA Portal V20:** tools that use the hardware services of a CPU (for example PLC protection and access levels,
  `tia_plc_protection`) failed with a .NET error, because the Openness assembly `Siemens.Engineering.Contract` from the
  TIA Portal installation was not found. TIA MCP now also looks for Openness assemblies in `Bin\PublicAPI` of the
  TIA Portal installation, like the official Siemens resolver does.

604 tools, unchanged.

## 2.27.0 – 20 December 2026

PNscope can now diagnose a PLC without TIA Portal, runs in the background with a tray icon and has its own installer.

- **PNscope Data PLC** reads a CPU over S7CommPlus (S7+) with TLS, read only: CPU state and cycle times, blocks with
  the time of the last change, variables by name with live values (optimized and standard DBs, no PUT/GET), inputs and
  outputs by address with comments from the project, active alarms, the diagnostic buffer, value snapshots with
  comparison and a device report (XLSX). The CPU certificate is pinned by its fingerprint; the password is kept in
  memory only. The S7+ client is also published on its own as
  [s7plus-open](https://github.com/Tomoash/s7plus-open) (Python, C#, C and C++).
- **Analyzer** for logging chosen variables over time from 0.1 s: a large real-time chart (strips or one shared axis,
  full screen, zoom, pause), any number of cursors with value tables and differences, statistics of a section, edge
  and level search, times between events, derived signals, comparison with another recording, start on a condition
  with pre-trigger, daily files, saved variable sets, and export to XLSX, CSV or PNG.
- **PLC status page**: operating state and mode switch over the CPU Web API, or over classic S7 when the web server
  is off. RUN/STOP only by a named user with the right permission, after a confirmation, and logged.
- **Tray app and installer**: PNscope.exe starts without a console window, a click on the tray icon opens the app
  in the browser, a second start opens the running app. A separate PNscope-v2.27.0-Setup.exe installs it without
  admin rights. Npcap for the network scan is not bundled (its licence does not allow it): the installer checks for it
  and opens the official download page if it is missing.
- **PROFINET scan** shows on which PLC interface and port each device hangs and through how many switches.
- Preview, not yet checked on a real drive: reading SINAMICS drives directly (actual values, status word, faults),
  shown only when started with `--preview`.

604 tools, unchanged.
## 2.26.1 – 20 December 2026

The stand-alone PROFINET Tool app from 2.26.0 is now called **PNscope** and can also be bought on its own.

- **PNscope** scans a PROFINET network, compares it with the TIA Portal project, counts spare I/O and draws the
  network. It is included in every TIA MCP PRO and ENTERPRISE licence. Without TIA MCP it can be licensed separately:
  7-day free trial, then €3 per month or €30 per year per computer (<https://benesl-automation.cz/en/pnscope/>).
  A PNscope licence does not unlock TIA MCP.
- The app has a Licence page (status, hardware ID, activation with an order code or an offline licence key, renewal)
  and starts from `PNscope.bat` or the Start menu. `PROFINET_Tool.bat` still works and starts PNscope.
- Starting only PNscope on a PC does not start the TIA MCP trial; the trial starts with the first write to a project.

604 tools, unchanged.

## 2.26.0 – 19 December 2026

Two new MCP servers next to the TIA Portal server, SIMATIC AX and WinCC V8 (classic, preview), and 41 new tools for
PROFINET, card wiring, online CPU service, order and HMI generators, drives, data exchange, SIMIT, safety and company standards.
604 tools. The new tool groups are in the `full` profile only, so the smaller profiles keep their size.

- **PROFINET without PRONETA:** `tia_pn_scan` reads the real network (DCP, SNMP and LLDP neighbours) and flags
  duplicate names and IP addresses, `tia_pn_compare` compares it with the project and prepares a change plan,
  `tia_pn_generate` proposes IP addresses, PROFINET names and cabling, `tia_io_reserve` counts spare I/O per module and
  `tia_pn_diagram` draws the network as SVG, PDF, PNG, interactive HTML or an Excel hardware configuration. The scan can
  also read the real modules in each station (order number, firmware, serial number) and compare them slot by slot.
  Also available as the stand-alone PROFINET Tool app.
- **Card wiring from the project:** `tia_io_wiring` lists the settings of every I/O, safety and communication card
  channel by channel in plain words: measurement type and range (for example current, 2-wire transducer, 4–20 mA),
  1oo1 or 1oo2 evaluation and the channel pair, sensor supply, short-circuit test, discrepancy, ET 200SP potential
  group and the CM PtP port (interface, protocol, baud rate, parity). Parameter codes are translated with the Openness
  hardware parameter description installed with TIA Portal. A "check wiring" list flags, for example, a second channel
  of a 1oo2 pair with its own tag or wire-break diagnostics switched off on a 4–20 mA input. Export to Excel, HTML, PDF,
  CSV for EPLAN and a network drawing, with a link to the page of the downloaded manual. Read-only.
- **Online CPU service:** `tia_cpu_service` reads a real CPU over its Web API (overview, syslog, memory card, I&M, CPU
  backup, F-signature compared with the project), `tia_cpu_service_write` restores a backup, switches RUN/STOP, sets
  the time and manages files, `tia_proneta` runs PRONETA Professional without its GUI and `tia_sat` uses the SIMATIC
  Automation Tool SDK. Changes to a real device run only as a step of an approved plan.
- **Order and HMI generators:** an order (XLSX or chat) built from library modules becomes one plan with hardware, PLC
  tags, unit blocks with instances and the HMI (`tia_modules`, `tia_order_template`, `tia_order_preview`,
  `tia_order_plan`). `tia_hmi_rules_preview` and `tia_hmi_rules_apply` generate WinCC Unified screens from the PLC
  program by rules and regenerate them without overwriting manual changes. `tia_alarms_from_db_comments` creates
  Unified alarms from DB member comments.
- **Device manuals:** `tia_device_docs` shows the wiring page, the diagnostics table row and the cause and remedy of a
  drive fault from Siemens manuals that the user downloads to the PC. No Siemens documents are bundled.
- **Drive migration:** `tia_drive_migrate` converts parameters from STARTER, SCOUT, Drive ES and MICROMASTER 4 to
  Startdrive (MM4 to G120, G120 FW 3 to FW 4, S120 to S220) and finds the drive calls in the PLC program;
  `tia_drive_dcc_convert` converts a DCC chart for G220. SINAMICS G200 and G210 are supported.
- **Data and exchange:** `tia_format_benchmark` (SimaticML XML compared with SIMATIC SD), `tia_hw_lifecycle` (product
  lifecycle and successor), `tia_s7_1200_g2_check` (S7-1200 G1 to G2), `tia_tst_check` (AML from the TIA Selection
  Tool), `tia_eplan_exchange` (AML for EPLAN, I/O channel list, ECAD vs. TIA differences) and `tia_opcua_companion`
  (OPC UA companion specification to UDTs, DBs and a server interface, including the reference namespace).
- **SIMIT, backups and command line:** seven `tia_simit_*` tools control SIMIT, its snapshots and signals and run
  virtual commissioning scenarios with PLCSIM Advanced; `tia_vfat_run` can use the SIMIT plant model.
  `tia_backup_schedule` backs up the open project at an interval with archive rotation. The `tia-mcp` command line runs
  any tool or a batch file without chat. SIMIT support has not yet been tested against a real SIMIT installation.
- **Safety and security:** `tia_safety_ce_extract` extracts the cause and effect matrix from the F-program and compares
  it with the specified one, `tia_security_service_map` maps open services and encryption per PLC against IEC 62443-3-3
  and `tia_deadlock_review` finds deadlocks in CASE state machines, GRAPH sequences, handshakes and locks.
- **Company standard in layers** (company, customer, order): `tia_standard_manage`, `tia_standard_derive` (a standard
  derived from an existing project) and `tia_testsuite_export` (rules and test cases for the TIA Portal Test Suite).
  The standard can be checked on every write, with a warning or a block, and the AI cannot relax it.
- **Fixes:** LAD blocks with an upper-case box output such as `OUT1`, `tia_workspace` push after a rejected compile,
  TIA Portal V15.1 and V16, and `tia_call_tool` on an instance where someone else opened the project later.

- **SIMATIC AX module** (`ax_server.py`, 23 `ax_*` tools) for SIMATIC AX Logic Control Engineering: creates projects
  and adds dependencies, builds with `apax` and returns compiler errors as a list with file, line and source line, runs
  AxUnit tests on the PC with failed assertions and code coverage, generates Structured Text and AxUnit tests from a
  block interface, converts SCL and SIMATIC SD sources from TIA Portal to AX (timers, typed literals, OBs and DBs),
  reviews `.st` files with the TIA MCP SCL rules, and exports an AX library to a TIA Portal global library (hybrid
  projects); `ax_motion` adds Motion Control technology objects. Writes respect read-only mode and are logged. Loading to a PLC and RUN/STOP must be enabled by the PC
  administrator, need a preview with a one-time confirmation and the PLC IP address typed again. Tested with apax 4.5
  on SDK 2510 and 2610.
- **WinCC V8 module, preview** (`wincc_server.py`, 14 `wincc_*` tools) on top of the WinCC V8 REST API (Connectivity
  Pack): tag, logging and alarm configuration, runtime values, archived values and alarm lists, a JSON snapshot of the
  configuration with a diff, checks of alarms and tags, and a comparison of WinCC tags with the PLC in TIA Portal.
  Writing runtime values is off until the PC administrator enables it. Tested against a simulated REST service, not
  yet against a live WinCC V8.2.
- **WinCC Unified:** `tia_hmi_unified_graphics` lists, imports (single images or a whole folder), exports and deletes
  project graphics such as logos and icons. Bulk Unified tools now see screens in screen groups. Properties that
  TIA Portal Openness offers only as attributes (`WindowFlags`, `ToolBar.Visible`, alarm view header settings…) can be
  read and written. `tia_hmi_unified_set_faceplate_interface` binds the interface of a Custom Web Control to tags, and
  `tia_hmi_unified_set_properties_bulk` can change matching objects on all screens at once, with a dry run first.
- **System design:** `tia_architecture_plan` warns when the active TIA Portal version has no STEP 7 Professional
  licence key, and the design and hardware plan mention the password for the CPU's confidential configuration data.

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
