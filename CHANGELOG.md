# Changelog

Main new features only. Full release notes: <https://benesl-automation.cz/en/tia-mcp/novinky/>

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
