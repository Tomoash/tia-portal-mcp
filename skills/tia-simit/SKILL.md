---
name: tia-simit
description: "Use for virtual commissioning with SIMIT – simulation status and control, snapshots of the initial state, model signals over OPC UA, SIMIT + PLCSIM scenarios and a virtual FAT with the plant model from SIMIT."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# SIMIT and virtual commissioning

SIMIT simulates the plant (pumps, tanks, drives, I/O), PLCSIM Advanced runs as the PLC and SIMIT is connected to it
through its own coupling. TIA MCP controls both and checks the result.

1. `tia_simit_status` – is the Remote Control Interface installed, service address, simulation state (NoSimulation,
   Loaded, Running, Stopped), time and speed. If the license for external clients is missing, say so and stop.
2. Project and simulation: `tia_simit_control(action='open_project', project='…\\Line.simit')`, then `open` → `init` →
   `run` (speed 1.0 = real time). Stop with `stop`, single steps with `step`.
3. Initial state: `tia_simit_snapshot(action='list')`, save with `create`, load with `load` (only in state Loaded).
   Start every test from the same snapshot.
4. Model signals: the SIMIT project needs an OPC UA server coupling. `tia_simit_signals(action='browse', url='opc.tcp://…')`
   finds the signals (and remembers their names), read with `tia_simit_signals(action='read', names=[…])`, write a fault
   or a manual intervention with `tia_simit_write`.
5. Scenario: `tia_simit_scenario_template` → adjust signal names (prefix `simit:` for the model, `plc:` for PLCSIM tags)
   → `tia_simit_scenario(scenario_path=…, instance=…)` in the background, result via `tia_job_status` (JSON + Markdown
   protocol).
6. Virtual FAT with the SIMIT model: `tia_vfat_plan` → `tia_vfat_run(instance=…, plant='simit', simit_snapshot='Start')`
   – the built-in TIA MCP models are switched off, SIMIT is prepared before the test and stopped afterwards.

Change the SIMIT simulation only when the user asks (someone else may be using the running model). Do not invent model
values (flows, volumes, times) – take them from SIMIT or from the user. A real PLC is never controlled here.
