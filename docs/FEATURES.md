# What TIA MCP can do

TIA MCP 2.30.0 gives an AI assistant 611 tools for a live Siemens TIA Portal project. Below are the tasks people use it
for most, with screenshots from real demo projects. Screenshots of the TIA MCP web interface show the Czech interface;
it is also available in English, German and Polish.

User guide with installation and first steps: [PDF, English](TIA-MCP-User-Guide-2.22.0-en.pdf) ·
[PDF, Czech](TIA-MCP-Navod-2.22.0-cs.pdf). Every tool: [TOOLS.md](TOOLS.md).

## The AI next to TIA Portal

TIA Portal and the AI client run side by side. The AI reads the block you are working on, its cross references and the
lint check, explains what it does and proposes changes. Nothing is written until you agree.

![TIA Portal with FB_Motor open and Claude explaining the block through TIA MCP](images/tia-and-claude.webp)

## TIA-MCP Copilot add-in

Right-click a block in the TIA Portal project tree and choose TIA-MCP Copilot: explain the block, code review, suggest
comments and documentation, create block help (Shift+F1), open the block in TIA MCP as a diagram, SCL or structure, or
ask the copilot.

![The TIA-MCP Copilot menu on a block in the project tree (Czech interface)](images/addin-tia-menu.webp)

## Write PLC code from a description

The AI reads the project conventions, writes FBs, FCs, DBs and UDTs in SCL, generates LAD and FBD networks, compiles the
block and fixes errors until it compiles. A snapshot is taken before every write.

![The AI writes an FB in SCL, compiles it and draws the call in LAD](images/ai-demo-en.webp)

## Find out why the machine stopped

The AI traces the PLC logic backwards from the symptom to the blocking condition, adds live values (OPC UA, CPU web
server, S7, PLCSIM) and finds the device and terminal in the EPLAN PDF. It writes nothing to the PLC.

![Service diagnostics: from the missing signal to the safety guard and terminal X2:14](images/diag-demo-en.webp)

## Read and explain any block

LAD, FBD, GRAPH and SCL are read as logic the AI can explain. Block help is generated from the interface and the code.

| LAD networks | GRAPH sequence |
|---|---|
| ![LAD](images/gui-ladder.webp) | ![GRAPH](images/gui-graph.webp) |

![Block help](images/gui-block-help.webp)

## Hardware, networks and IP plan

Hardware inventory with article numbers and firmware, PROFINET topology, IP plan with a conflict check, adding devices
and modules, SINAMICS drives in Startdrive, technology objects and Motion.

![Network topology](images/gui-topology.webp)

## WinCC Unified and Comfort

Screens, items, faceplates, scripts, HMI tags, alarms from CSV, migration from Comfort to Unified and screenshots for
manuals.

## Review, documentation and handover

Program review with findings sorted by severity, unused objects, safety program review, handover documentation and
operator manuals as PDF, change reports and Git export of the project.

## Plans you approve

Larger changes are prepared as a plan. You see every step and approve it before it runs; you can take approval away from
the AI so that only a person approves.

![A plan waiting for approval](images/gui-workplans.webp)

## Project rules the AI cannot change

You choose protected objects such as F-blocks, tools the AI must not use and whether a real PLC may be touched at all.
Only a person can change these rules in the web interface, optionally with an administrator password. When a tool needs
a password, you type it into a window on your computer, so it never appears in the chat.

## Read a project without TIA Portal

A project, archive or global library is read straight from its files, even on a computer without TIA Portal: blocks,
types, tags, hardware, screens, alarms and scripts, with search and source export. Two to twelve versions are compared
by content, line by line, and changed screens are drawn before and after the change. The project is never changed and
know-how protected blocks stay closed. Verified on V19 to V21.1; V15.1 to V18 can be read with a warning.

## What to test again after a change

For a changed block the AI lists the affected unit tests, virtual FAT cases, HMI tests, FAT and SAT protocol lines and
customer requirements, each with the reason and the last result, and marks requirements that no test covers.

## FAT and SAT reports

Checklists and an I/O test pre-filled from the project, defects with photos, a signature and a PDF, on the computer or in
the browser of a tablet on the same network. A person always enters the result. Not yet tested on a real tablet.

## Your projects and company standard

An overview of all your projects, the earlier job most similar to a new assignment, a check against your company standard
and ready-made playbooks for Claude Code, Codex, Copilot and Cursor.

![Playbooks](images/playbooky.webp)

## Test in PLCSIM Advanced

Unit tests with given inputs and expected outputs and a virtual FAT with test scenarios, run on the simulator only.

## Automatic test on a running PLC

The AI writes values to DBs, bit memory and outputs, waits, checks how the program reacts and puts the original values
back, even when the test fails or is cancelled. The same scenario runs in PLCSIM Advanced and on a real PLC. Writing to
a real PLC is off until you turn it on, and you confirm a preview with every variable and value. So far tested only
against simulated CPU responses.

## Compare two versions of an SCL block

The old and the new version of a block run side by side on the PC with the same inputs and clock. You see every cycle in
which the outputs differ, even for a single cycle, before the change is imported into the project.

## SCADA from the TIA project

Tags, alarms and screens exported to BAVIS, a web SCADA by Benešl Automation, which then runs against PLCSIM or a real PLC.

![SCADA generated from a TIA project](images/tia-bavis-demo.webp)

## PROFINET network and spare I/O

The AI scans the real PROFINET network without PRONETA, compares it with the project (missing and extra devices,
names, IP addresses, firmware, cabling) and prepares the changes for approval. It proposes IP addresses, device names
and cabling for a new line, counts spare I/O per module and draws the network as PDF or interactive HTML. The same
functions are in the stand-alone PNscope app, included in the TIA MCP licence or sold on its own.

## Card wiring from the project

For every I/O, safety and communication card the AI lists the channel settings from the project in plain words:
measurement type and range, 2- or 4-wire connection, 1oo1 or 1oo2 evaluation, sensor supply, short-circuit test and
the CM PtP port settings. It flags likely wiring mistakes, such as a second channel of a 1oo2 pair with its own signal
or wire-break diagnostics switched off on a 4–20 mA input, and exports everything to Excel, PDF and EPLAN with a link
to the wiring page of the module manual.

## From an order to a project

An order in a spreadsheet, or described in the chat, is built from library modules (for example motors, valves and
analog inputs) into one plan: hardware, PLC tags, blocks of the process units and the WinCC Unified screens. Screens
generated by rules from the PLC program can be regenerated later without losing manual changes.

## Company standard checked on every write

The naming and programming standard is stored in layers for the company, the customer and the order. TIA MCP can
derive it from an existing project, checks it when the AI writes a block or tags, and exports the rules for the TIA
Portal Test Suite.

## Change a DB without losing its values

Before a download the AI lists the data blocks whose structure changes and what happens to their values. A guided
workflow saves the values, compares them after the download and restores the lost ones. A person approves every write to
the PLC. Not yet tested on a real download.

## LAD and FBD in Git with their wiring

The Git export keeps the connections inside LAD and FBD networks, so a diff shows a rewired contact as well. The company
rules can be checked before each commit, only on the objects that changed.

## Offers, extra work and protocols

From an I/O list or a specification the AI calculates hours and hardware with your own norms and rates, and a new
version of the specification is compared with the offer to list the extra work. Missing norms are reported, never
estimated. Check lists for the control cabinet, FAT, installation and SAT are filled from the project in Excel; the
results are entered by a person.

## Machinery Regulation and MTP

A check of the project against the software requirements of Regulation (EU) 2023/1230 with a protocol for the technical
file (a working document, not a conformity assessment), and Module Type Package files (VDI/VDE/NAMUR 2658) created from
the data blocks of a module, checked and compared. Loading into SIMATIC PCS neo is not tested yet.

## Service, drives and safety

Online CPU service over the Web API with backups and the F-signature, wiring pages and fault remedies from the device
manuals, drive parameters migrated from STARTER and MICROMASTER 4 to Startdrive, the cause and effect matrix extracted
from the F-program, a map of open services against IEC 62443, and a check for deadlocks in state machines.

## SIMATIC AX

A separate MCP server for SIMATIC AX: the AI creates a project, writes Structured Text, builds it with `apax` and fixes
the compiler errors itself, runs AxUnit tests on the PC with code coverage, converts SCL blocks from TIA Portal to AX
and exports an AX library back to a TIA Portal global library. Loading to a PLC uses the same safeguards as a download
from TIA Portal.

## WinCC V8 (classic, preview)

A separate MCP server on top of the WinCC V8 REST API: tags, logging and alarms, runtime and archived values, a
configuration snapshot you can keep in git and compare, checks of alarms and tags, and WinCC tags compared with the PLC
program in TIA Portal. Preview: not yet tested against a live WinCC V8.2.

## Works with your AI, or without the cloud

Claude, ChatGPT, Gemini, GitHub Copilot, Cursor and others, or the copilot in the built-in web interface with a local
model through Ollama or LM Studio, so the project never leaves the computer.

![The copilot with a local model](images/gui-local-ai.webp)

![The web interface Dashboard: connection, write mode, backups and audit](images/gui-dashboard.webp)

## Siemens Automation Framework

A PLC program is checked against the rules of the Automation Framework V2.2 and V3.0: units, names and numbers,
namespaces, relations, OB numbers and constants. A skeleton of units and equipment modules is prepared as a plan for
approval. Tested in TIA Portal V20, V21 and V21.1 with an S7-1500 CPU, firmware 4.

## Your own web pages in the S7-1500

A folder of web pages is uploaded to the web server of the CPU at runtime and without TIA Portal. The preview reports
what would not work in the CPU, the existing application is backed up and a person approves the upload. Not yet tested on
a real CPU.

## STEP 7 V5.x, preview

A separate module for the S7-300 and S7-400 reads STEP 7 V5.x projects: blocks as STL, symbols, sources and hardware. It
exports whole programs, finds where an address is used and which blocks are never called, changes a block through its STL
source and prepares the migration to TIA Portal. The project is backed up before the first write.

- Tested on trial projects with STEP 7 V5.7 SP2. V5.5, V5.6 and the connection to a CPU are not tested yet.
- Importing an STL source makes STEP 7 rewrite its auxiliary `ApiLog` folder in every project on its list, not only in
  the open one. The module says so before the first import and backs the folders up.
- With the Claude app for Windows, start `STEP7_most.bat` first and leave its window open.
