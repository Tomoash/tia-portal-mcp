---
name: tia-network-opcua
description: "Use for IP addresses and PROFINET names (IP plan in Excel), network topology, connecting devices to PROFINET and the OPC UA server interface for MES or SCADA."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Network, IP plan and OPC UA

**IP plan:**
1. `tia_ip_plan_export(out_path)` – Excel with IPs, masks, PROFINET names and topology; summarise the problems found
   (duplicate IPs, invalid names).
2. The user edits the file. `tia_ip_plan_check(plan_path)` shows what would change and errors in the plan.
3. After consent `tia_ip_plan_apply(plan_path)`. A plan with errors is not written.

**Topology and connections:** overview `tia_network_topology(save_to="auto")`; a new IO device on PROFINET
`tia_connect_profinet(controller_device, controller_interface_path, io_device, io_interface_path, io_device_ip=…)`.

**OPC UA for MES / SCADA:**
1. Show the structure of the selected DBs `tia_read_db_structure(device_name, block_name)` and propose what is
   read-only and what is writable.
2. After consent `tia_opcua_generate(device_name, interface, dbs=[…], writable=False)`, compile the PLC
   (`tia_compile_device`) and `tia_opcua_export(device_name, interface, out_path)` for the MES supplier.
3. Roles and access restrictions (TIA V21): `tia_opcua_access_control(device_name)` – read only.
