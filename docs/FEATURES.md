# What TIA MCP can do

TIA MCP 2.22.1 gives an AI assistant 492 tools for a live Siemens TIA Portal project. Below are the tasks people use it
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

## Your projects and company standard

An overview of all your projects, the earlier job most similar to a new assignment, a check against your company standard
and ready-made playbooks for Claude Code, Codex, Copilot and Cursor.

![Playbooks](images/playbooky.webp)

## Test in PLCSIM Advanced

Unit tests with given inputs and expected outputs and a virtual FAT with test scenarios, run on the simulator only.

## SCADA from the TIA project

Tags, alarms and screens exported to BAVIS, a web SCADA by Benešl Automation, which then runs against PLCSIM or a real PLC.

![SCADA generated from a TIA project](images/tia-bavis-demo.webp)

## Works with your AI, or without the cloud

Claude, ChatGPT, Gemini, GitHub Copilot, Cursor and others, or the copilot in the built-in web interface with a local
model through Ollama or LM Studio, so the project never leaves the computer.

![The copilot with a local model](images/gui-local-ai.webp)

![The web interface Dashboard: connection, write mode, backups and audit](images/gui-dashboard.webp)
