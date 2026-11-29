# Changelog

Main new features only. Full release notes: <https://benesl-automation.cz/en/tia-mcp/novinky/>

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
