# TIA MCP tool reference

Version 2.30.0: 611 tools, 275 of them can change the project (marked **W**). Every other tool only reads.
The separate SIMATIC AX (23), WinCC V8 (14, preview) and STEP 7 V5.x (27, preview) modules are listed at the end.

Generated from the product's own tool list. A searchable version is at <https://benesl-automation.cz/en/tia-mcp/nastroje/>.


## Service diagnostics – why the machine stopped (8)

The PLC program traced back from the symptom, live values (OPC UA, Web API, S7, PLCSIM), device and terminal from the EPLAN PDF, the manual chapter, meaning of STATUS / ErrorID codes of instructions, fault recording and a service report. Writes nothing to the PLC.

| Tool | | Description |
|---|---|---|
| `tia_diag_index_docs` |  | Indexes the EPLAN schematic PDF (devices, terminals, PLC addresses, pages) and the operating manual PDF (chapters) for the diagnostics. |
| `tia_diag_record` |  | Records an intermittent fault: reads signals (without signals = the conditions from diagnostics session_id) and waits for a trigger ('"Drive" falls', '"Auto" rises', '"DB_Fill".Step == 40'); keeps pre_s seconds before the trigger and… |
| `tia_diag_report` |  | Saves a diagnostic result as an HTML/PDF service report with the Benešl Automation logo. |
| `tia_diag_sources` |  | Service diagnostics: which live-value sources work for this PLC (OPC UA, Web API, S7 PUT/GET, PLCSIM) and why the others do not. |
| `tia_diag_trace_import` |  | Evaluates an exported TIA Trace measurement (CSV): order of the last changes before the stop. |
| `tia_diag_values` |  | Adds values from the watch table _MCP_Diag (copied rows or 'name = value' lines) to a diagnostic session and re-evaluates the cause. |
| `tia_diag_why` |  | WHY IS THE MACHINE STOPPED – service diagnostics: walks the PLC logic back from the symptom, reads live values (OPC UA → Web API → S7 PUT/GET → PLCSIM) and names the blocking condition with device, terminal, cabinet and page from the… |
| `tia_explain_status` |  | Meaning of the STATUS / ErrorID code of a system instruction: TSEND_C, TRCV_C, TCON, TDISCON, TSEND, TRCV, PUT, GET, MB_CLIENT, MB_SERVER, RDREC, WRREC, Get_IM_Data, MC_* (ErrorID of S7-1200 and S7-1500) and TO_ALARM (number of an S7-1500… |

## Guided workflows (3)

Project handover, finishing the Unified migration, HMI test, project from a specification, virtual FAT, pre-download check and service. Tools run one after another on their own; writes wait for approval.

| Tool | | Description |
|---|---|---|
| `tia_workflow_continue` |  | Controls a running guide: action = status (state only) \| approve (approve a writing step – only after the user agreed) \| done (the manual step is finished) \| skip (skip the step) \| retry (repeat the step after an error) \| cancel. |
| `tia_workflow_start` |  | Starts a guide (list and inputs: tia_workflows). |
| `tia_workflows` |  | Guides – prepared procedures that run TIA-MCP tools in the right order, pass results between them and stop where a human decides: predani (project handover: compile, review, audit, Safety fingerprint, I/O checklist, alarm table, handover… |

## PLC – programming (43)

SCL, LAD, FBD, DBs and UDTs, block interfaces, tags, libraries, compile and download.

| Tool | | Description |
|---|---|---|
| `tia_add_modbus_library` | **W** | Inserts the universal Benešl Automation Modbus blocks into a PLC (SCL, S7-1500 and S7-1200/G2): typBaMbJob (job: unit ID, function 1/2/3/4/5/6/15/16, 0-based address, length, data index, period, status, counters), fbBaMbTcpClient… |
| `tia_compare_blocks` |  | Unified diff of two blocks (even across PLCs) after normalizing the XML. |
| `tia_compile_block` |  | Compiles a single block (faster than compiling the whole PLC). |
| `tia_compile_device` |  | Compiles a device (PLC/HMI). structured=True: messages as {path:[device, Screens, screen, object], state, description} + a summary by error type (summary); only_errors omits warnings; path_filter restricts to a part of the tree (e.g. |
| `tia_copy_block_between_projects` | **W** | Copies blocks (and optionally the UDTs they need) from a PLC in one running TIA instance to a PLC in another (export → import Override). |
| `tia_create_block_from_xml` | **W** | Creates/overwrites a block from an XML string. |
| `tia_create_db_from_struct` | **W** | Creates a global DB or UDT from JSON: {name, kind: DB\|UDT, members: [{name, datatype, start_value?, comment?, members?: [...] (nested STRUCT)}]} (via an SCL external source). |
| `tia_create_lad_fbd_block` | **W** | Creates (or overwrites) an FB/FC/OB in LAD/FBD (including F_LAD/F_FBD – safety untested) from a JSON specification: {name, type: FB\|FC\|OB, language: LAD\|FBD, number?, comment?, interface: {Input:[{name,datatype,comment?,start_value?}],… |
| `tia_create_plc_tags` | **W** | Creates PLC tags: tags=[{name, datatype, address ('%I0.0', '%MW10'), comment?, update?: true (overwrites existing)}]. |
| `tia_create_scl_block` | **W** | Creates block(s)/UDT/DB directly from SCL source text (FUNCTION_BLOCK, FUNCTION, DATA_BLOCK, TYPE). |
| `tia_delete_block` | **W** | Deletes a block (a snapshot is taken before deletion – can be restored with tia_restore_snapshot). |
| `tia_delete_plc_tags` | **W** | Deletes PLC tags by name (names = list) from the device's tag tables; returns deleted and missing. |
| `tia_edit_block` | **W** | Targeted edit of an existing block without rewriting the whole block (saves tokens, the rest of the block stays unchanged). |
| `tia_export_block` |  | Exports a PLC block to a SimaticML (XML) file at export_path – for archiving, comparison or transfer to another project (tia_import_block). |
| `tia_export_data_type` |  | Exports a PLC data type (UDT) to a SimaticML (XML) file at export_path – for archiving or transfer to another project (tia_import_data_type). |
| `tia_export_tag_table` |  | Exports a PLC tag table to a SimaticML (XML) file at export_path – for archiving or transfer to another project (tia_import_tag_table). |
| `tia_get_start_values` |  | StartValues (factory parameters) of a DB including UDT members and array elements; block_name may be a list. |
| `tia_global_library_infos` |  | Known global libraries (without opening them): name, path. |
| `tia_import_block` | **W** | Imports a block from an XML file (Override). |
| `tia_import_data_type` | **W** | Imports a UDT from XML. ignore = ['missing_references'] (UDT refers to a missing type – imported inconsistent), 'structural_changes', 'unit_attributes'; cultures = 'activate' \| 'skip' (TIA V20+). |
| `tia_import_scl_source` | **W** | Imports an SCL file as an external source + generates blocks. |
| `tia_import_tag_table` | **W** | Imports a tag table from XML. cultures = 'activate' \| 'skip' (comments in languages that are not active in the project). |
| `tia_instantiate_library_element` | **W** | Instantiates a MasterCopy from the library into a PLC/HMI. |
| `tia_io_list_import` | **W** | Create PLC tags from an I/O list (after the preview). |
| `tia_io_list_preview` |  | Preview of an I/O list import (XLSX/CSV from EPLAN/Excel): header detection, address normalisation (E/A and %I/%Q), data type, DI/DO/AI/AO, names by convention, duplicates and conflicts. |
| `tia_library_check_versions` |  | For each library type, finds instances in the PLC/HMI and flags those that are not using the latest version (outdated). |
| `tia_library_types` |  | Types and master copies in the library: library=None → project library, otherwise the name of an open global library. |
| `tia_library_update_project` | **W** | Updates instances of types in the project to the latest version from the library (LibraryType.UpdateProject) – a write! |
| `tia_lint_and_correct_block` | **W** | Checks and fixes variable naming in a block according to the conventions (writes!). |
| `tia_lint_block` |  | Checks a block without writing: prefixes against conventions (or prefixes={section: prefix}), missing comments on parameters, unused Static/Temp. |
| `tia_list_libraries` |  | Open global libraries + summary of the project library. |
| `tia_list_project_library` |  | Types in the project library (Unified faceplates = LibraryType, HMI UDT, blocks) with versions and state, plus master copies. |
| `tia_migrate_blocks` | **W** | Run the migration: rename, import into the target PLC (UDTs first) and compile. |
| `tia_migrate_blocks_preview` |  | Preview of migrating blocks from old projects/libraries (XML exports of any TIA version or SCL sources): convention-based renames, collisions, code review. |
| `tia_open_global_library` | **W** | Opens a global library (.al21/.al20…) in the running TIA instance (read-only by default). |
| `tia_protect_block` | **W** | Know-how protection of a block (unprotect=True removes it). |
| `tia_read_block` |  | Openness XML of a block (the name can also be a path 'Folder/Sub/Block'). |
| `tia_read_tag_table` |  | Content of a PLC tag table as SimaticML (XML) – table_name is a name or path from tia_list_tag_tables. |
| `tia_rename_block_variable` | **W** | Renames a block interface variable including all usages in the code (both SCL and LAD/FBD). |
| `tia_rename_plc_tag` | **W** | Renames a PLC tag (updates usages in TIA blocks symbolically). |
| `tia_set_start_values` | **W** | Sets the StartValue of DB/FB/UDT members by path: {"Pamet.MaxVal": "6.0", "Arr[2]": "7"}. |
| `tia_update_block_interface` | **W** | Modifies the interface of an existing block (export → XML → import): add=[{section, name, datatype, comment?, start_value?}] or {section: [...]}, remove=[names], change={name: {datatype?, comment?, start_value?}}. |
| `tia_write_block_source` | **W** | Overwrites an existing block's XML content (a snapshot of the original state is saved automatically). |

## Project from a specification (4)

An Excel specification, a check and a plan for approval: PLC tags, data types, function blocks, DBs and translation.

| Tool | | Description |
|---|---|---|
| `tia_spec_machine_template` |  | Machine template = a filled-in specification (XLSX) of a typical machine as a starting point for the project skeleton: dopravnik (conveyor line), cerpaci_stanice (pump station), michaci_nadrz (mixing tank), plnici_stanice (filling… |
| `tia_spec_plan` |  | Prepares a PLAN of the project skeleton from a specification (Excel) – nothing is written to TIA until the user approves it: tags from the IO sheet → device data types → FBs for motor/valve/analog → station DBs → station FBs + instance… |
| `tia_spec_preview` |  | Preview of the project skeleton from a specification (read only, nothing is written): checks the Excel (unknown types, duplicates, missing links), lists the data types, blocks and PLC tags that will be created from the IO sheet, the input… |
| `tia_spec_template` |  | Specification template (XLSX) for the project skeleton: sheets Projekt, Zařízení (tag, type motor/valve/analog/pid, station, I/O links, ranges, time limits), IO (I/O list) and Návod; example=True adds a filled-in example. |

## PLC – reading and analysis (13)

Reading blocks and DBs, cross references, call hierarchy, comparison.

| Tool | | Description |
|---|---|---|
| `tia_block_diagram` |  | LAD/FBD networks of a block as an SVG image (as in TIA: contacts, coils, boxes, parallel branches; read-only). |
| `tia_block_interface` |  | Block/DB/UDT interface as a tree {section: [members]} (flat=True: a flat list with path, type, start value). |
| `tia_block_networks` |  | LAD/FBD networks of the block → [{index, title, comment, language, logic[]}]; full=True adds parts (operands, instance) and wires for precise analysis. |
| `tia_check_scl_instructions` |  | SCL check without writing: finds calls that are neither a system instruction, a project block nor a <TYPE>_TO_<TYPE> conversion (typically invented functions), with 'did_you_mean' suggestions; with device_name it also knows project… |
| `tia_get_cross_references` |  | Cross references of a block or PLC tag (Openness CrossReferenceService), also of a DB member ('"DB".Motor.Run'). |
| `tia_list_blocks` |  | PLC block list (name, type, folder path). |
| `tia_list_data_types` |  | List of the PLC data types (UDTs) of a device. |
| `tia_list_tag_tables` |  | List of the PLC tag tables of a device, including those in groups (path 'Group/Table'). |
| `tia_lookup_instruction` |  | Reference of S7-1200/1500 system instructions (timers, counters, conversions, strings, OUC/S7/Modbus communication, PID, Motion, diagnostics, data logging…): name, kind (FB with instance / function), parameters, availability per CPU. |
| `tia_plc_tags` |  | PLC tags (name, type, address, comment) from all or one table; pattern = regex on name/address. |
| `tia_read_block_scl` |  | Readable content of a block without XML: for SCL blocks the reconstructed SCL text, for LAD/FBD networks with pseudologic ('#oRun := (RISING(#iStart) OR #oRun) AND NOT #iStop'), + interface and metadata. |
| `tia_read_data_type` |  | Definition of a PLC data type (UDT) as SimaticML (XML): members, types, default values and comments. |
| `tia_read_db_structure` |  | Structure of a DB/instance DB/UDT: flat list of members (path, datatype, start_value, comment) + tree. |

## HMI – WinCC Unified and Comfort (52)

Screens, items, faceplates, scripts, tags, Comfort → Unified migration, screenshots.

| Tool | | Description |
|---|---|---|
| `tia_describe_hmi_screen` |  | Textual description of a screen (buttons, texts) – for the 'Operation' chapter of the operating manual. |
| `tia_export_hmi_screen` |  | Exports an HMI screen to XML (Comfort/Advanced). |
| `tia_export_hmi_tag_table` |  | Exports an HMI tag table to XML (Comfort/Advanced). |
| `tia_get_alarms` |  | HMI / ProDiag alarms – a basis for a fault table. |
| `tia_hmi_comfort_export_all` |  | Complete export of classic WinCC (Comfort/Advanced) to out_dir plus manifest.json for re-import (tia_hmi_comfort_import_all): screens, tag tables and kinds = text_lists, graphic_lists, connections, cycles, templates, popups, slideins,… |
| `tia_hmi_comfort_screen_items` |  | Parsed overview of a Comfort screen (instead of XML): faceplate instances with their interface (tags/texts), objects with position, text, events (function+parameters) and dynamizations. |
| `tia_hmi_migrate_faceplates` | **W** | Completes faceplates after a Comfort→Unified migration: for each Comfort instance, finds an empty container at the same position (or creates a new one), sets its type to '<type><suffix>' (latest version), names it after the Comfort one… |
| `tia_hmi_migrate_udt_tags` | **W** | Fixes HMI UDT tags broken by the migration: for tags that were of type UDT_X in Comfort, sets them in Unified to 'UDT_X<suffix> V <version>' (HMI UDT from the project library) and restores their address from Comfort. |
| `tia_hmi_unified_add_color_dynamization` | **W** | Bit-based color dynamization (indicator light): tag bit==1 → on_color, otherwise off_color. |
| `tia_hmi_unified_add_tag_dynamization` | **W** | Direct dynamization of a property by a tag (ProcessValue, Visible, …) without a mapping table. |
| `tia_hmi_unified_create_item` | **W** | Creates an object (Circle, Rectangle, TextBox, Button, Line, Polyline, IOField, FaceplateContainer, AlarmControl, AlarmLine = HmiAlarmLineControl, AlarmIndicator – both from V21, …) and sets its properties (for alarm objects e.g. |
| `tia_hmi_unified_delete_items` | **W** | Deletes objects by a list of names / regex / type (at least one filter is required). |
| `tia_hmi_unified_draw` | **W** | Draws objects from JSON on a WinCC Unified screen (rectangles, texts, circles, IO fields, buttons…) with properties, color/tag dynamizations and scripts – design of a symbol, faceplate or a whole screen. |
| `tia_hmi_unified_dump` |  | JSON snapshot of Unified screens (objects, properties, dynamizations, scripts) – backup/diff; Unified screens cannot be exported to XML. |
| `tia_hmi_unified_export_alarms_csv` |  | Exports both discrete and analog Unified alarms to CSV (kind;Name;AlarmClass;EventText;Tag;TriggerBit;Limit…). |
| `tia_hmi_unified_export_tags_csv` |  | Exports Unified HMI tags to CSV (';', UTF-8 BOM – opens in Excel): name;DataType;Connection;PlcTag;Address;… |
| `tia_hmi_unified_faceplate_instances` |  | All faceplate containers: screen, type+version, position, interface values, flags (no_type = empty container after migration, empty:<properties> = unbound). |
| `tia_hmi_unified_faceplate_types` |  | Faceplate types in the project library with versions, native size and interface property names (determined using a temporary container on the helper screen '__mcp_probe', which is then deleted). |
| `tia_hmi_unified_find_items` |  | Finds objects across screens by name / type / text regex. |
| `tia_hmi_unified_fix_migration` | **W** | Automatic fixes after a Comfort→Unified migration: screen names with '\' (+ scripts), nonexistent tags with commas/dots. |
| `tia_hmi_unified_import_alarms_csv` | **W** | Bulk create / update of WinCC Unified discrete and analog alarms from a CSV in the export format (tia_hmi_unified_export_alarms_csv:… |
| `tia_hmi_unified_import_tags_csv` | **W** | Bulk creation/update of HMI tags from CSV (header as in the export; name is required, other columns are set via set_tag – DataType, Connection, PlcTag, Address, AcquisitionCycle, InitialValue…). |
| `tia_hmi_unified_lint` |  | Checks a Unified HMI without compiling, including a check against the PLC. |
| `tia_hmi_unified_place_faceplate` | **W** | Places a faceplate container of a type from the project library (default latest version) and maps the interface {"Ventil": "DB_Ventily\SO_1_S_011", "Jmeno": "SO1S04"}. |
| `tia_hmi_unified_probe` |  | Debugging screenshot of the runtime + visible texts (visible_texts – Unified draws screens as SVG) for building 'click' in tia_hmi_unified_screenshots; runtime_down = the web client reports that the runtime is not running. |
| `tia_hmi_unified_rename_screen` | **W** | Renames a screen and fixes ChangeScreen("…") in scripts. |
| `tia_hmi_unified_render_svg` |  | Schematic SVG preview of a screen (rectangles/circles/lines/texts, faceplates as dashed frames with their type) – a quick visual check of the layout without runtime. |
| `tia_hmi_unified_replace_in_scripts` | **W** | Bulk replacement in all scripts (regex or plain text). |
| `tia_hmi_unified_replace_tag_refs` | **W** | Redirects tag references in dynamizations and faceplate interfaces: mapping {old: new}; auto_fix fixes nonexistent tags according to migration rules ('DB_x,y,z' → 'DB_x_y_z', '"DB_x.y"' → 'DB_x_y'). |
| `tia_hmi_unified_restore` | **W** | Restores screens from a dump (tia_hmi_unified_dump): properties (geometry, colors, texts, ContainedType, faceplate interfaces), creates missing objects, delete_extra deletes objects not in the dump, re-creates tag dynamizations and event… |
| `tia_hmi_unified_screen_items` |  | Objects of a Unified screen: type, position/size, text, style, faceplate interface, dynamization (tag, mapping table), optionally event scripts. |
| `tia_hmi_unified_screens` |  | List of WinCC Unified HMI screens (objects, not XML). |
| `tia_hmi_unified_screens_overview` |  | Overview of Unified screens: size, background color, number of objects by type. |
| `tia_hmi_unified_screenshots` |  | Screenshots of WinCC Unified Runtime screens via the web client (Playwright). |
| `tia_hmi_unified_scripts` |  | Scripts of event handlers and script dynamizations (screen, object, event, code) + known issues (not-found tag, octal escape, '\' in screen name). |
| `tia_hmi_unified_set_all_screens` | **W** | Same properties for all screens (e.g. white background: {"BackColor": "#FFFFFF"}). |
| `tia_hmi_unified_set_faceplate_interface` | **W** | Sets the interface properties of an existing faceplate container or Custom Web Control container (tag binding or static value). |
| `tia_hmi_unified_set_properties` | **W** | Sets properties of a screen object: {"Left": 10, "BackColor": "#FF0000", "Visible": false, "HorizontalTextAlignment": "Center", "Font.Size": 30, "Text": "Nový text", "Name": "NovyNazev"}. |
| `tia_hmi_unified_set_properties_bulk` | **W** | Same properties for all objects matching a filter (name regex or '*' / one or more types) on one screen or, with screen_name='*', on all screens including screen groups; dry_run lists them first. |
| `tia_hmi_unified_set_screen` | **W** | Screen properties: {"BackColor": "#FFFFFF", "Name": "nova", "Width": 1920, ...}. |
| `tia_hmi_unified_set_script` | **W** | Sets the JS script of an object's event handler (e.g. |
| `tia_hmi_unified_set_tag` | **W** | Sets/creates an HMI tag: {"Connection": "Connection_2", "Address": "%DB1.DBX32.0", "DataType": "UDT_Ventily_UP V 0.0.1", "AcquisitionCycle": "T1s", "InitialValue": "0"}. |
| `tia_hmi_unified_stretch_header` | **W** | Stretches the header (rectangle with Top<=max_top + the title text field) across the full width and centers the text. |
| `tia_hmi_unified_tags` |  | WinCC Unified HMI tags (name, type, PLC tag, connection). |
| `tia_hmi_unified_tags_ex` |  | Unified HMI tags with type, address, connection, TagType (Simple/UDT/Array), optionally UDT members. |
| `tia_hmi_unified_transform` | **W** | Bulk movement of objects: mode 'shift' (by dx,dy) \| 'center_h' \| 'center_v' \| 'center' (center the content's bounding box on the screen). |
| `tia_hmi_unified_update_faceplate_versions` | **W** | Switches containers of a given type (or all) to version to_version (default latest released); the interface is preserved. |
| `tia_import_hmi_screen` | **W** | Imports a WinCC Comfort / Advanced screen from XML (format of tia_export_hmi_screen). |
| `tia_import_hmi_tag_table` | **W** | Imports a WinCC Comfort / Advanced HMI tag table from XML (format of tia_export_hmi_tag_table); an existing table with the same name is overwritten (snapshot first). |
| `tia_list_hmi_screens` |  | List of the screens of a WinCC Comfort / Advanced panel (classic HMI), including folders. |
| `tia_list_hmi_tag_tables` |  | List of the HMI tag tables of a WinCC Comfort / Advanced panel (name and folder path). |
| `tia_read_hmi_screen` |  | A WinCC Comfort / Advanced screen as export XML (items, properties, tag bindings). |

## Unified faceplates (2)

Faceplate templates for a motor, valve, analog value and PID, mapping UDTs and DBs to signals and screen generation.

| Tool | | Description |
|---|---|---|
| `tia_hmi_unified_faceplate_templates` |  | Faceplate / object screen templates for WinCC Unified (motor, valve, analog, pid) – read-only, no TIA needed. |
| `tia_hmi_unified_generate_faceplate` | **W** | WinCC Unified faceplate generator from a PLC library (UDT / DB): maps UDT members to the template signals and creates a screen according to `mode`. |

## Hardware and networks (25)

Devices, modules, addresses, IP, PROFINET, subnets, topology.

| Tool | | Description |
|---|---|---|
| `create_device` | **W** | Creates a device from a TypeIdentifier (e.g. |
| `get_hardware_details` |  | HW tree of the device including MLFB (TypeIdentifier). |
| `get_networks` |  | Project subnets (PROFINET/Ethernet, PROFIBUS, MPI) and their nodes: device, node type, IP address and mask or bus address. |
| `list_devices` |  | List of devices (PLC, HMI, …) in the project including groups. |
| `list_technology_objects` |  | Technology objects of the PLC (axes, cams, PID…) with type and version. |
| `tia_compare_devices` |  | Compares two PLCs: blocks present in only one, differing, matching (offline, via XML hash). |
| `tia_connect_axis_drive` | **W** | Axis TO → SINAMICS drive: connects actuator and encoder to the PROFIdrive telegram of the drive object (main telegram or a given number, e.g. |
| `tia_connect_ports` | **W** | Connects two Ethernet/PROFINET ports (topology). |
| `tia_connect_profinet` | **W** | Connects an IO device (ET 200SP IM, drive, HMI...) to the controller CPU's PROFINET IO system. |
| `tia_connect_subnet` | **W** | Connects a device's network interface (HMI, PLC, switch...) to an Ethernet subnet without an IO system; the subnet is created if it does not exist. |
| `tia_disconnect_port` | **W** | Removes all connections of the given port (topology). |
| `tia_export_cax` |  | Exports the whole project to AutomationML (CAx, .aml) for EPLAN and other ECAD tools – hardware, networks and addresses; returns the path and the export log. |
| `tia_find_types` |  | Openness API diagnostics: lists .NET types (including enum values) whose name contains the pattern. |
| `tia_get_all_profinet_info` |  | Table of Profinet names, IPs and devices across the project. |
| `tia_get_device_ip_addresses` |  | Addresses of all network interfaces of a device: interface path (usable in tia_set_device_ip_address), IP and mask for Ethernet, bus address for PROFIBUS/MPI. |
| `tia_get_object_properties` |  | Introspection: properties of an object in the Openness tree (path e.g. |
| `tia_hw_inventory` |  | HW inventory of the whole project (read-only): all MLFBs with FW and quantities (bill of materials), devices with their kind (PLC/HMI/drive/I/O station/switch), main MLFB, FW, number of modules, IP addresses and PROFINET names, an IP… |
| `tia_import_cax` | **W** | Imports AutomationML (CAx) from EPLAN. mode = RetainTiaDevice (default – keeps existing devices in TIA) \| OverwriteTiaDevice \| MoveToParkingLot. |
| `tia_invoke_object_method` | **W** | Calls a method of an object in the Openness tree (generic – use with caution). |
| `tia_plc_protection` | **W** | CPU protection (V20/V21): without parameters only reads the state. |
| `tia_plug_module` | **W** | Plugs a module into the device's rack (ET 200SP / S7-1500) at the given slot. |
| `tia_read_hw_addresses` |  | I/O addresses of a device's modules: module path (item, usable in tia_set_hw_address), type (Input/Output), start address and length in bytes. |
| `tia_set_device_ip_address` | **W** | Sets the IP address (and optionally the mask) of a device interface in the project; interface_path from tia_get_device_ip_addresses. |
| `tia_set_hw_address` | **W** | Sets the I/O start address (0–65535) of a module; item_path = module path from tia_read_hw_addresses. |
| `tia_set_object_property` | **W** | Sets a property of an object (generic write – use with caution). |

## Commissioning (18)

Watch and force tables, user constants, instruction reference.

| Tool | | Description |
|---|---|---|
| `tia_accessible_devices` |  | Devices reachable on the network via a PC interface (name, IP, series, MAC), like 'Accessible devices' in TIA. |
| `tia_compare_online` |  | Compares the offline program with the PLC online (real PLC or PLCSIM) without writing: what differs, what is missing in the PLC and what is missing in the project. |
| `tia_create_user_constants` | **W** | Creates user constants: name, data type, value, comment; update=True overwrites existing ones. |
| `tia_delete_user_constants` | **W** | Deletes user constants by name (optionally only from one tag table). |
| `tia_delete_watch_table` | **W** | Deletes a watch table (a snapshot is saved – tia_restore_snapshot brings it back). |
| `tia_download_to_plc` | **W** | Download to a REAL PLC – disabled for the agent until the user turns on the switch "Agent may download to a real PLC" in the web GUI (Dashboard; the default without the switch comes from TIA_MCP_ALLOW_PLC_DOWNLOAD=1 in .env). |
| `tia_export_watch_table` |  | Exports a watch or force table to XML (SimaticML). |
| `tia_import_watch_table` | **W** | Imports a watch or force table from XML (override). |
| `tia_list_constants` |  | PLC user constants (name, type, value, comment); include_system=True adds system constants (HW identifiers, OB numbers – useful for LADDR, DeviceStates etc.). |
| `tia_list_watch_tables` |  | Watch tables (including groups) and the PLC force table with the number of entries. |
| `tia_online_fingerprint` |  | Fingerprints of the program in the online PLC – a quick check whether the PLC has changed (address defaults to the PLC IP from the project). |
| `tia_online_status` |  | Online state of the CPU, configured connection and available PC interfaces; optionally a short probe connection. |
| `tia_plc_confirm` | **W** | Human confirmation of an action on a REAL PLC directly in the MCP client: download (tia_download_to_plc), DB value load (tia_db_load_values) or live write (tia_plc_live_write). |
| `tia_prodiag` |  | ProDiag: supervision blocks and their supervisions (type, text, alarm class) from the export. |
| `tia_read_watch_table` |  | Entries of a watch or force table: symbol/address, display format, modify/force value, triggers, comment. |
| `tia_upload_station` | **W** | Uploads a station from a PLC (IP address) into the project as a new device – hardware and program. |
| `tia_write_force_table` | **W** | Writes entries of the PLC force table (offline table content only – forcing itself is activated online in TIA). |
| `tia_write_watch_table` | **W** | Creates or extends a watch table. entries = [{name: "Tag" / "DB".x or address: "%MW10", display_format?: "DEC_signed"\|"Hex"\|"Bool"\|"Float"\|… (short forms dec/hex/bin/bool/real), modify_value?: "5", monitor_trigger?, modify_trigger?,… |

## Simulation and virtual FAT (10)

PLCSIM Advanced: instance control, tag read/write, trace, test scenarios.

| Tool | | Description |
|---|---|---|
| `tia_download_to_plcsim` | **W** | Compiles the PLC and downloads it from the open project into the SIMULATOR (S7-PLCSIM / PLCSIM Advanced) via Openness. |
| `tia_plcsim_control` | **W** | Controls a PLCSIM Advanced instance: action = register \| power_on \| power_off \| power_cycle (off, on, RUN – retain test) \| run \| stop \| memory_reset \| step (N cycles in single-step mode, cycles) \| free_run \| unregister \| time_scale (PLC… |
| `tia_plcsim_read` |  | Reads current tag values from the simulated PLC. |
| `tia_plcsim_scenario_template` |  | XLSX test scenario template (Step \| Set \| Wait \| Cycles \| Expect \| Within [ms] \| Tolerance \| Note) with logo and examples; if a PLCSIM Advanced instance is running, adds a sheet with all tags. |
| `tia_plcsim_snapshot` | **W** | Snapshot of a simulated PLC (PLCSIM Advanced): the whole virtual memory card – program, data, retentive values – as a .zip (ArchiveStorage / RetrieveStorage). |
| `tia_plcsim_status` |  | S7-PLCSIM Advanced: is the API installed (api_version), is the Runtime Manager running, network mode, which instances exist (state, CPU, IP) and whether the PLCSIM version matches the TIA version (tia_compat). |
| `tia_plcsim_tags` |  | Tags of the simulated PLC (I/Q/M/DB from the instance tag list) with type and area; contains = name filter. |
| `tia_plcsim_test` | **W** | Virtual FAT: runs a scenario (set / wait or cycles / expect with timeout and tolerance) on the simulated PLC, optional XLSX protocol with logo; or scenario_xlsx (template: tia_plcsim_scenario_template). |
| `tia_plcsim_trace` |  | Records tag values from the simulated PLC (control loops, ramps, sequences): periodic reads every interval_ms for duration_ms; returns min/max/last value and number of changes, optionally a CSV (';' separator). |
| `tia_plcsim_write` | **W** | Writes tag values to the simulated PLC (type from the tag list). |

## Virtual FAT – scenarios (2)

Test scenarios from DBs, alarms, an I/O list and a state machine, executed in PLCSIM Advanced with tag recording to CSV.

| Tool | | Description |
|---|---|---|
| `tia_vfat_plan` |  | Virtual FAT, step 1 – test plan from the project (read only): recognizes motors, valves, analog measurements and PIDs in the global DBs (as TIA → BAVIS), assigns roles (command, PLC output, feedback, fault, reset) and generates test… |
| `tia_vfat_run` | **W** | Virtual FAT, step 2 – executes the plan (from tia_vfat_plan, optionally edited) against a SIMULATED PLC: process models (motor, valve, analog, PID) in a closed loop read the PLC outputs and write the responses, test cases issue commands… |

## Documentation, review and reports (28)

Code review, safety report, change report, I/O checklist, operator manuals, translations.

| Tool | | Description |
|---|---|---|
| `tia_block_doc_context` |  | Everything needed to document a block in one call: interface, code (SCL / LAD-FBD pseudo logic), existing titles and comments, what is missing, callers, suggested language. |
| `tia_change_report` |  | Readable change report between project versions (git repo from tia_export_project_to_text): blocks (interface, network diffs), safety blocks, UDTs, tags, hardware – as Markdown. |
| `tia_dump_all` |  | Export the whole project (JSON + XML) to a folder; git_commit=True commits the result. |
| `tia_export_io_checklist` |  | Checklists and protocols as XLSX filled from the project. |
| `tia_export_project_texts` |  | Exports project texts to XLSX (translations): source language (default reference language) and target language (must be active). |
| `tia_export_project_to_text` |  | Deterministic text export of the project (blocks, UDT, tags, HW) for git diff/commit. |
| `tia_generate_call_hierarchy` |  | Call hierarchy of the PLC blocks as a Mermaid graph (OB → FB/FC → …) – for documentation or to understand the program structure. |
| `tia_generate_io_checklist` |  | List of physical I/O (%I/%Q) with comments – a basis for an FAT/SAT checklist. |
| `tia_generate_network_topology` |  | Mermaid graph of network topology based on IP addresses. |
| `tia_generate_scl_from_csv` |  | Generates an SCL DATA_BLOCK from a CSV 'Name,Type' (without writing to the project). |
| `tia_generate_state_machine` |  | Structure of a sequential block (CASE) for a Mermaid state diagram. |
| `tia_get_project_languages` |  | Active project languages (culture, e.g. cs-CZ, en-US) – before translating texts (tia_export_project_texts) or adding a language (tia_project_add_language). |
| `tia_git_commit` | **W** | Exports the project to repo_dir and commits it (git init on first use). |
| `tia_git_diff` |  | What has changed in the project since the last commit (after a fresh export). |
| `tia_import_project_texts` | **W** | Imports project texts from XLSX (Project.ImportProjectTexts). |
| `tia_list_vci_workspaces` |  | VCI workspaces of the project (listing only). |
| `tia_manual_collect` |  | Gathers material for the operating manual into JSON: BOM (MLFB), network, blocks + call hierarchy + comments/interface, StartValues of the specified DBs, physical I/O, HMI screens (Comfort XML / Unified), alarms (Unified), F-signature. |
| `tia_manual_render` |  | Fills the Benešl Automation LaTeX template with data (data.json from tia_manual_collect) and texts (content.json from the agent), matches screenshots (<screen name>.png in screenshots_dir) and compiles the PDF (pdflatex). |
| `tia_manual_schema` |  | Schema of content.json for the manual generator – what the agent should write and in what format. |
| `tia_project_add_language` | **W** | Add a language to the project's active languages (e.g. |
| `tia_read_text_file` |  | Reads a text file (JSON/XML/SCL/log) from disk – for the manual's data.json, exports, snapshots. |
| `tia_review_block` |  | Code review of a block (deterministic checks, no changes): double coils/writes, unused variables, unwritten outputs, temp read before write, CASE without ELSE, division by variable, conditionally called timers/edges, unchecked… |
| `tia_review_cross_plc` |  | Cross-PLC and network check: duplicate IP addresses / PROFINET names, communication instances per PLC (PUT/GET, TSEND_C, MB_CLIENT…), same-named global DBs and UDTs with different structure (communication DBs that drifted apart) and DBs… |
| `tia_review_program` |  | Code review of all FB/FC/OB in a PLC (or folder): totals by severity, worst blocks, findings, global operands written from several blocks, metrics. |
| `tia_set_block_documentation` | **W** | Write documentation into a block without changing code: block title/comment, network titles/comments, variable comments. |
| `tia_texts_apply_translations` |  | Write translations into the XLSX (file only): fills all rows with the same source text, applies the glossary, rejects translations with broken placeholders. |
| `tia_texts_stats` |  | Statistics of a project text export: source/target languages, missing translations, categories. |
| `tia_texts_translation_batch` |  | Batch of UNIQUE texts to translate from the export with matching glossary terms. |

## Project audit (4)

Review of all PLCs, a check across PLCs and the network, unused blocks, UDTs and tags; one verdict and a report.

| Tool | | Description |
|---|---|---|
| `tia_change_impact` |  | Impact of a change BEFORE it is made: what a change to block, DB, UDT or PLC tag `target` affects. |
| `tia_export_analyze` |  | Analyzes a folder with a project export WITHOUT TIA Portal and without the Openness lock – Openness XML of blocks, UDTs and tag tables from tia_export_project_to_text / tia_git_commit, tia_dump_all, tia_export_block or a manual export (a… |
| `tia_find_unused` |  | Unused blocks / DBs, UDTs and PLC tags (project clean-up): a reference is a name appearing in the text of another block (SCL, LAD/FBD operands, interface) from the index; OBs are entry points, an FB is paired with its instance DB, blocks… |
| `tia_project_audit` |  | One-shot read-only AUDIT of the project: code review of all PLCs (errors/warnings/recommendations, worst blocks), cross-PLC and network checks (duplicate IPs / PROFINET names, connection IDs, communication, drifted shared DBs/UDTs) and… |

## Manual update (1)

Comparing the source data with the previous manual version, mapping changes to chapters and applying edits with a document revision.

| Tool | | Description |
|---|---|---|
| `tia_manual_update` |  | Updates a finished operator manual after project changes; only what the change affects is rewritten. |

## Alarms (4)

PLC alarm export and import, alarm tables, alarms from a list.

| Tool | | Description |
|---|---|---|
| `tia_alarm_table` |  | Fault table XLSX: WinCC Unified alarms + Program_Alarm/ProDiag (source, name, text, class, trigger, info; ProDiag also supervision type and block) with cause / remedy columns to fill in for the operator manual. |
| `tia_alarms_from_list` | **W** | Bit alarms from a list: PLC DB with a Word array (bit = alarm), HMI tags and WinCC Unified discrete alarms (trigger tag + bit, class, text). |
| `tia_plc_alarms_export` |  | Export PLC alarms to XLSX: Program_Alarm instance texts, alarm text lists, ProDiag supervisions (S7-1500), alarm classes. |
| `tia_plc_alarms_import` | **W** | Import PLC alarms from XLSX (texts \| textlists \| supervisions \| classes). |

## Alarm review (1)

Static review of WinCC Unified alarms and PLC messages per ISA-18.2 and EEMUA 191 with a score and a report.

| Tool | | Description |
|---|---|---|
| `tia_alarm_review` |  | Review of the alarm database against ISA-18.2 / EEMUA 191 (read only): priority distribution against the recommended one (5 % high / 15 % medium / 80 % low), missing or duplicate texts, alarms without a class, medium/high priority without… |

## Hardware as SIMATIC SD (2)

Export and import of the whole project's hardware as readable YAML with a diff preview and a backup (TIA Portal V21.1).

| Tool | | Description |
|---|---|---|
| `tia_export_hw_documents` |  | Hardware of the whole project as SIMATIC SD documents (<project>.yml – devices, modules, addresses, networks, parameters) via HwdProvider, TIA Portal V21.1+. |
| `tia_import_hw_documents` | **W** | Import hardware from SIMATIC SD documents (<name>.yml + <name>.tia.lock.json from tia_export_hw_documents or hardware_sd/ in a git repo), TIA Portal V21.1+. |

## SIMATIC SD documents (3)

Export/import of blocks as readable text (.s7dcl) and import preview with diff.

| Tool | | Description |
|---|---|---|
| `tia_export_documents` |  | Exports blocks (SCL, LAD, FBD, DB, OB…) and UDTs as SIMATIC SD documents (.s7dcl, texts in .s7res) – readable text ideal for git diff and code review. |
| `tia_import_documents` | **W** | Imports SIMATIC SD documents (.s7dcl/.s7res) from a folder (recursively) – UDTs first. |
| `tia_preview_import` |  | Import preview without writing: what will be created, overwritten or stay unchanged, with a unified diff against the current project. |

## Safety (2)

F-signature and safety report.

| Tool | | Description |
|---|---|---|
| `tia_get_f_signature` |  | Offline F-signatures of all F-blocks plus the safety program signatures. |
| `tia_safety_report` |  | Safety program overview of an F-CPU: F-runtime groups (F-OB, cycle, max. |

## F-program review (1)

Extended review of an S7-1500F F-program: F-I/O, signatures and baseline, cycles and watchdog, structure. An aid, not a validation.

| Tool | | Description |
|---|---|---|
| `tia_safety_review` |  | Extended review of the F-program of an F-CPU (S7-1500F). |

## Migration from other platforms (6)

Beckhoff, B&R, CODESYS/WAGO and Schneider → Siemens: SCL, LAD, data types, I/O, Unified HMI, axes, report; STL → SCL, GRAPH reading.

| Tool | | Description |
|---|---|---|
| `tia_convert_stl_to_scl` |  | STL (AWL) → SCL migration without writing: bit logic (AND before OR, brackets, S/R, edges), accumulator and arithmetic, comparisons, jumps, CALL. |
| `tia_create_graph_block` | **W** | Creates (or overwrites) an S7-GRAPH FB from a spec: {name, number?, comment?, interface? |
| `tia_migrate_apply` | **W** | Migration to Siemens – imports the converted result into the open TIA project: constants, tags, technology objects, SCL blocks, STL blocks kept from STEP 7 (step "stl", S7-1500), LAD/GRAPH blocks, OB1, HMI tags and screens, alarms and… |
| `tia_migrate_convert` |  | Migration to Siemens – converts the source project into TIA sources: ST → SCL, LD → LAD, SFC → SCL, UDTs, DBs, PLC tags, constants, axes → technology objects, alarms, WinCC Unified screens and an HTML report with effort estimate. |
| `tia_migrate_scan` |  | Migration to Siemens – survey of a source project (Beckhoff TwinCAT 3, B&R Automation Studio, PLCopen XML from CODESYS/WAGO/Schneider Machine Expert, Schneider Control Expert, Rockwell *.L5X, STEP 7 V5.x *.awl + symbols… |
| `tia_read_graph` |  | GRAPH blocks: steps (number, name, initial, actions with qualifiers), transitions with operands, branches and links – a readable overview of the sequence without XML. |

## Technology objects (5)

Axes, cams, measuring inputs and PID: creation, parameters, leading axes; users and roles (UMAC).

| Tool | | Description |
|---|---|---|
| `tia_axis_configure` | **W** | Parameterizes an axis (TO) with readable keys: max_velocity, max_acceleration, max_deceleration, max_jerk, velocity, acceleration, deceleration, jerk, emergency_deceleration, sw_limits_enable, sw_limit_min/max, hw_limits_enable,… |
| `tia_create_technology_object` | **W** | Creates a technology object: to_type 'TO_PositioningAxis' \| 'TO_SpeedAxis' \| 'TO_SynchronousAxis' \| 'TO_ExternalEncoder' \| 'TO_Cam' \| 'PID_Compact' …; the version must match the CPU firmware. |
| `tia_set_to_masters` | **W** | Synchronous axis (TO_SynchronousAxis) or kinematics (TO_Kinematics – conveyor tracking): adds leading axes/encoders – setpoint or actual value coupling. |
| `tia_set_to_parameters` | **W** | Sets technology object parameters; also returns the previous values – calling again with them undoes the change. |
| `tia_to_parameters` |  | Parameters of a technology object (axis, PID…) with values; pattern = regex on the parameter name. |

## Software Units (7)

Units, namespaces, relations, published blocks, moving blocks into units and checks.

| Tool | | Description |
|---|---|---|
| `tia_unit_check` |  | Checks Software Units: empty units, relations to missing units or DBs, published objects without a namespace. |
| `tia_unit_create` | **W** | Creates (or updates) a Software Unit with a namespace preset and author. |
| `tia_unit_create_scl` | **W** | Creates blocks, UDTs and DBs from SCL source directly inside a Software Unit. |
| `tia_unit_move_blocks` | **W** | Blocks from the main program into a Software Unit via SimaticML. |
| `tia_unit_relation` | **W** | Software Unit relation to another unit, a global DB outside units or a technology object; can also remove it. |
| `tia_unit_set_access` | **W** | Sets Published/Unpublished access and/or namespace of blocks and types in a unit; returns previous values. |
| `tia_units` |  | PLC Software Units (V18+): units, namespace preset, relations, blocks and types with namespace and Published/Unpublished access. |

## SINAMICS drives (7)

Startdrive: drive creation, parameters, telegrams, drive comparison and Excel export.

| Tool | | Description |
|---|---|---|
| `tia_drive_compare` |  | Compares the parameters of two drives (series machines, drive replacement). |
| `tia_drive_create` | **W** | Creates a SINAMICS drive (G120, G120C, S210 …) by order number; version from the HW catalog (the highest, or the given one; the family can be appended as '5.2.3/MV', otherwise the MV variant is used only when there is no other option). |
| `tia_drive_export_params` |  | Exports drive parameters to Excel or CSV. |
| `tia_drive_params` |  | Reads SINAMICS drive parameters by number, range or text search, optionally with enumeration values. |
| `tia_drive_set_params` | **W** | Writes drive parameters offline in the project and returns the previous values for rollback. |
| `tia_drive_telegram` | **W** | Sets the PROFIdrive telegram of a drive object (main, supplementary, safety, torque). |
| `tia_drives` |  | SINAMICS drives in the project (Startdrive): drive objects, telegrams and key data. |

## OPC UA (11)

PLC server interfaces: generation from DBs, UANodeSet import and export.

| Tool | | Description |
|---|---|---|
| `tia_opcua_access_control` |  | OPC UA server access control of a PLC (TIA V21, CPU FW 3.1+): roles (with the mapped project role and Browse/Read/Write/Call/ReceiveEvents/ReadRolePermissions per namespace) and namespace access restrictions (signing, encryption, session). |
| `tia_opcua_export` |  | Exports an OPC UA server interface as UANodeSet XML (for MES/SCADA or editing and re-import); also reference namespaces (companion specifications) and SIMATIC interfaces. |
| `tia_opcua_export_server` |  | Exports the complete OPC UA server address space of a CPU as UANodeSet XML (like 'Export OPC UA XML' in the CPU properties) – for offline configuration of OPC UA clients / SCADA. |
| `tia_opcua_generate` | **W** | Creates an OPC UA server interface from global DBs: DB = object, structures = sub-objects, variables mapped to the DB members (arrays of elementary types as arrays). |
| `tia_opcua_import` | **W** | Imports an OPC UA server interface from UANodeSet XML with variable mappings to DB members. |
| `tia_opcua_interface_set` | **W** | Settings of a PLC OPC UA server interface: Enabled / Author (writability checked), for reference namespaces GenerateNodes and UseStringNodeIds (V21), for SIMATIC interfaces UseStringNodeIds. |
| `tia_opcua_interfaces` |  | Lists the PLC's OPC UA server interfaces, reference namespaces and SIMATIC interfaces. |
| `tia_opcua_namespace_restriction` | **W** | Access restriction of an OPC UA server namespace (TIA V21): values = {"SigningRequired": true, "EncryptionRequired": true, "SessionRequired": true, "ApplyRestrictionsToBrowse": false}. |
| `tia_opcua_role` | **W** | OPC UA server role of a PLC (TIA V21, CPU FW 3.1+, OpcUaAccessControl on): standard=True adds a standard role (Anonymous, AuthenticatedUser, Observer, Operator, Engineer, Supervisor, ConfigureAdmin, SecurityAdmin), permissions = {"Read":… |
| `tia_opcua_server_settings` | **W** | OPC UA server/client settings of a CPU (attributes of the OPC UA item): without values reads everything (OpcUaServer, OpcUaPort, OpcUaAccessControl, OpcUaGuestAuthentication, OpcUaPasswordAuthentication, OpcUaMaxSessions, …) and lists the… |
| `tia_opcua_users` | **W** | OPC UA server users of a CPU without UMAC (FW < 3.1; user name + password): list without parameters; create / set_password with the password only from password_file or password_env – never returned or logged; delete removes. |

## IP plan and PROFINET (13)

IP addresses and PROFINET names via Excel: export, check, apply, topology comparison.

| Tool | | Description |
|---|---|---|
| `tia_connection_create` | **W** | Creates a communication connection PLC↔PLC or PLC↔third-party device (TIA Portal V21+). |
| `tia_connection_delete` | **W** | Deletes a communication connection (TIA Portal V21+). |
| `tia_connection_set` | **W** | Changes connection properties (TIA Portal V21+) – ID (hex text), ports, TSAP, active connection establishment, names, the address of an unspecified partner, AccessPoint/Online for HMI connections. |
| `tia_connections` |  | Communication connections of the project (TIA Portal V21+): S7, TCP, ISO-on-TCP, UDP, ISO, FDL and HMI connections. |
| `tia_gsd_export` |  | Exports the GSDML file of an I-device (TIA Portal V21+) – for a higher-level controller in another project or system. |
| `tia_idevice_configure` | **W** | I-device: enables/disables I-device mode on the CPU's PROFINET interface (the IO controller remains), assigns it to the higher-level IO system (higher_level = name of the IO system or of the higher-level controller's device) and creates /… |
| `tia_ip_plan_apply` | **W** | Applies IP addresses and PROFINET names from the Excel IP plan to the project (only if the plan has no errors). |
| `tia_ip_plan_check` |  | Compares an edited IP plan with the project: changes, unknown interfaces, plan errors, topology differences. |
| `tia_ip_plan_export` |  | Project IP plan to Excel: sheet "IP plan" (device, interface, subnet, IP, mask, PROFINET name, automatic name, IO system) and "Topology" (port → partner port). |
| `tia_mrp_configure` | **W** | MRP (PROFINET ring redundancy): creates an MRP domain in the subnet (or uses an existing one), assigns the members' interfaces to it and sets the role. |
| `tia_network_topology` |  | Network topology of the whole project (read-only): devices with type/MLFB, interfaces with IP, mask and PROFINET name, subnets, IO systems (controller → devices), port connections (PLC_1 X1 P2 ↔ ET1 X1 P1), free ports and a check… |
| `tia_profinet_overview` |  | PROFINET configuration (read only): subnets with MRP domains and sync domains (participants, send clock), IO systems with IO devices (RT class, sync role, update time, watchdog), I-device interfaces of CPUs with transfer areas (direction,… |
| `tia_sync_domain_configure` | **W** | Sync domain (IRT / isochronous PROFINET): creates a domain in the subnet, assigns the members' interfaces and sets the synchronization role and RT class. |

## Multiuser Engineering (6)

Project servers, local sessions, object marking and check-in.

| Tool | | Description |
|---|---|---|
| `tia_mu_commit` | **W** | Multiuser check-in: commits the marked changes of the local session to the server with a comment. |
| `tia_mu_create_session` | **W** | Multiuser: creates a local session for a server project. |
| `tia_mu_mark` | **W** | Multiuser: marks or unmarks PLC blocks in the local session before editing. |
| `tia_mu_markings` |  | Multiuser: objects marked in the local session, conflicts and up-to-date state. |
| `tia_mu_open_session` |  | Multiuser: opens a local session file. |
| `tia_mu_servers` |  | Multiuser Engineering: configured project servers, server projects and open local sessions. |

## Engineering tools (9)

HW catalog, EPLAN ↔ TIA (AML), library upgrade, safety from C&E matrix, unit tests, Test Suite.

| Tool | | Description |
|---|---|---|
| `tia_cax_compare` |  | EPLAN ↔ TIA: compares AutomationML from EPLAN with the project (without project_aml the project is exported). |
| `tia_hw_catalog` |  | Searches the TIA hardware catalog by order number or text and returns type identifiers and versions. |
| `tia_library_upgrade` | **W** | Upgrades a global library from an older TIA version (.al1x or archive) to the current version; the original stays unchanged. |
| `tia_safety_ce_generate` | **W** | Safety: cause & effect (C&E) matrix → F-block (F_LAD/F_FBD), one network per effect (closed-circuit principle: output = AND of the causes being "OK"). |
| `tia_scl_test` |  | Unit tests of SCL FBs/FCs WITHOUT PLCSIM – own SCL interpreter on the PC (milliseconds, also in CI without TIA). |
| `tia_testsuite` | **W** | TIA Test Suite via Openness: status (rule sets, test cases with scope, test sets, system tests), export rule sets / test cases / system tests to a file, run style guide, load and run application tests. |
| `tia_testsuite_manage` | **W** | Test Suite changes and runs: load rule sets / test cases / test sets / system tests, create from library master copies, copy rule set scope, set the OPC UA scope of a system test, run test sets and system tests, delete. |
| `tia_unit_test_generate` | **W** | Unit test of an FB/FC: generates a test FB "UT_<block>" (+ instance DB) from the given cases [{name, inputs: {param: value}, expect: {output: value}, cycles?: N, tolerance?}] or with scenario steps {name, steps: [{set}, {cycles: N},… |
| `tia_unit_test_run` | **W** | Runs a block's unit tests in PLCSIM Advanced: download (download=True), RUN, waits wait_s, reads "UT_<block>_DB" (iPassed, iFailed, xDone, arResult[]). |

## Tracing and comparison (1)

Signal path from the PLC to the HMI screens (tags, blocks, screens, scripts).

| Tool | | Description |
|---|---|---|
| `tia_trace_signal` |  | Traces a signal across the project: PLC tag → usage in the program (cross references) → WinCC Unified HMI tags pointing to it → screens and items with a dynamization, faceplate interface or event script → alarms. |

## Security and users (15)

UMAC users and roles, project and PLC protection, password policy, certificates.

| Tool | | Description |
|---|---|---|
| `tia_certificates` |  | Certificates in a device's certificate store (Id, CN, validity, private key yes/no) – never the private keys; without device_name for all PLCs of the project. |
| `tia_plc_access_control` | **W** | PLC access control via users (CPU FW 3.1+): sets the mode and returns the previous one. |
| `tia_protect_project` | **W** | Enables project protection and user management (UMAC) with an administrator account; password only from a file or environment variable, requires confirm=True. |
| `tia_security_certificate` | **W** | Certificates in a device's store (device_name = CPU / HMI): action=create (usage OpcUaServer \| OpcUaClient \| OpcUaClientServer \| WebServer \| Tls, common_name, validity, subject alternative names, signature), action=import (.cer/.crt/.der,… |
| `tia_security_certificate_export` |  | Exports the public part of a certificate (Id or CN) from a device's store to a file (.cer/.crt/.der) – without the private key. |
| `tia_security_master_secret` | **W** | Protection of confidential PLC configuration data (Master Secret): action = protect \| protect_all (V21 – also all other downloadable configuration data) \| unprotect_all (V21) \| change_password \| unprotect \| reset. |
| `tia_security_overview` |  | Project and PLC security in one place: users, roles, password policy and, per PLC, access level, access control, confidential data protection, certificates, Syslog and web server users. |
| `tia_security_syslog` | **W** | Syslog. With device_name the CPU settings (S7-1500 FW 3.1+): EnableSystemLogging, TransportProtocol (UDP / TLS), target servers address + port (add / delete). |
| `tia_security_webserver_users` | **W** | Web server users of a CPU (without UMAC): list without parameters; create with permissions (ReadTag, ModifyTag, DoDiagnosis, …) and a password via password_file / password_env; permissions without create change the permissions; delete… |
| `tia_umac_device_rights` |  | Device function rights (PLC/HMI) that can be assigned to a custom role. |
| `tia_umac_password_policy` | **W** | Project password policy: without values only reads it. |
| `tia_umac_role` | **W** | Custom UMAC role: create, comment, engineering rights, device rights, delete. |
| `tia_umac_umc` | **W** | UMC (central user management) in a protected project: action = list \| create_user (offline UMC user without a UMC server) \| create_group (offline group) \| update (roles, activation) \| delete \| check / sync (consistency / synchronisation… |
| `tia_umac_user` | **W** | Project user (UMAC): create (password only from a file or environment variable), roles, comment, alias, activation, password change, delete. |
| `tia_umac_users` |  | Project users, roles and rights (UMAC, TIA V17+) – read only. |

## Safety validation and F-parameters (5)

Safety Validation Assistant (V21), activation tests, F-parameters of fail-safe modules.

| Tool | | Description |
|---|---|---|
| `tia_f_io_parameters` |  | F-parameters (Failsafe_*) of fail-safe modules of a device or the whole project – consistency check with the F-CPU. |
| `tia_safety_activation_test` | **W** | Prepares an activation test (V21) from a spec: functions = [{"test_name", "description", "conditions": [{"device", "signal", "usage": "InputCondition\|OperatingMode\|Response", "initial": true\|false\|null, "executed": …, "response": …,… |
| `tia_safety_validation` |  | Safety Validation Assistant (V21): activation tests, safety functions with conditions, test states, validity check. |
| `tia_safety_validation_printout` |  | Printout of a Safety Validation activation test to a PDF file. |
| `tia_set_f_io_parameters` | **W** | Sets the F-parameters of a module (only Failsafe_* attributes), item_path from tia_f_io_parameters. |

## HMI – connections, alarms and logging (5)

WinCC Unified: HMI connections to PLCs, alarms, classes, logs, logging tags, runtime settings.

| Tool | | Description |
|---|---|---|
| `tia_hmi_unified_config` |  | WinCC Unified beyond screens: HMI connections (incl. |
| `tia_hmi_unified_config_set` | **W** | Creates, changes or deletes a WinCC Unified object (connection, alarm, alarm class, log, logging tag, alarm audit class, OPC UA alarm type) with dotted property paths (connection driver properties as 'DriverProperties.<name>'); returns… |
| `tia_hmi_unified_connect_plc` | **W** | Creates an HMI connection to a PLC in the project. |
| `tia_hmi_unified_logging_tags` |  | WinCC Unified logging tags (HMI tag → data log, mode, cycle, limits, smoothing). |
| `tia_hmi_unified_runtime_settings` | **W** | WinCC Unified runtime settings: read, or set with dotted paths; returns previous values. |

## Fingerprints and version control (5)

Content fingerprints of blocks, VCI workspaces, export and synchronisation with files for Git.

| Tool | | Description |
|---|---|---|
| `tia_fingerprints` |  | Content fingerprints of PLC blocks, UDTs and tag tables (TIA V19+, by parts: Interface, ProgramCode, Comments, Texts, Alarms…). |
| `tia_vci_export` | **W** | Maps PLC objects into a VCI workspace and writes them as files (SCL/DB/UDT, otherwise SIMATIC ML). |
| `tia_vci_status` |  | State of mapped objects of a VCI workspace: equal / unequal / file missing and where the change is. |
| `tia_vci_sync` | **W** | VCI synchronisation: project → files or files → project (changes the project). |
| `tia_vci_workspace` | **W** | VCI workspace in the project: create (root folder e.g. |

## Git (1)

Status, history, branches, merge, tags and push with a preview; never force, reset or rebase.

| Tool | | Description |
|---|---|---|
| `tia_git` | **W** | Safe git operations on the repository with the project export (repo_dir = repo root from tia_git_commit). |

## Block help (1)

User-defined help for your own blocks (Shift+F1 in TIA) generated from code and an AI description.

| Tool | | Description |
|---|---|---|
| `tia_block_help` |  | User-defined help for blocks (Shift+F1 in TIA): an HTML page per block in UserFiles/UserDocumentation with interface, networks, call example and AI-written description; regenerates only changed blocks. |

## TIA → BAVIS (web SCADA) (1)

Generates a ready BAVIS web SCADA project from TIA data blocks, UDTs and alarms: connections, addressed tags, objects, alarms and screens.

| Tool | | Description |
|---|---|---|
| `tia_bavis_export` |  | TIA → BAVIS (web based SCADA): generates a BAVIS project (JSON for Configuration → Project → Import) from the PLC: S7 connection for non-optimized DBs and I/Q/M tags with addresses computed from the DB layout, OPC UA for optimized DBs,… |

## Handover documentation (1)

Handover PDF: architecture, blocks, I/O, alarms, review, fingerprints and changes since the last issue, protocol.

| Tool | | Description |
|---|---|---|
| `tia_handover_doc` |  | Software handover documentation (PDF/LaTeX with the Benešl Automation logo): project overview, hardware and IP addresses, call hierarchy, block descriptions (title, comment, interface, networks + AI texts), DBs and UDTs, I/O, HMI alarms,… |

## Diagnostics via CPU web server (1)

Read-only S7-1500 Web API: operating mode, diagnostic buffer, alarms and values; trusted or pinned certificate.

| Tool | | Description |
|---|---|---|
| `tia_plc_web_diag` |  | Online diagnostics of an S7-1500 via the CPU web server (Web API, read only): operating mode, diagnostic buffer, active alarms (FW V3.0+), variable values. |

## Live PLC values (3)

Reading values, trends and writing to a running S7-1500 through the Web API; writing is off by default, with a preview and a token.

| Tool | | Description |
|---|---|---|
| `tia_plc_live_read` |  | Current variable values from a REAL S7-1500 PLC via the CPU web server (Web API, read only): variables=['"DB_Process".LT1.rPV', ...] and/or db_name + device_name (all scalar members of the DB from the project, max 200). |
| `tia_plc_live_trend` |  | Records the course of variables from a REAL PLC (Web API, read only): periodic reading every interval_s (min 0.2 s so the CPU is not loaded) for duration_s (max 3600 s). |
| `tia_plc_live_write` | **W** | Writes values to a RUNNING REAL PLC (Web API) – disabled for the agent until the user turns on the switch "Agent may write values to a running PLC" in the web GUI (Dashboard; the default without the switch comes from… |

## Live I/O test during commissioning (1)

The I/O checklist ticks itself off: inputs from the Web API or PLCSIM (time, who, value), outputs only after a human confirms, XLSX protocol.

| Tool | | Description |
|---|---|---|
| `tia_io_test` | **W** | Live I/O test during commissioning: the I/O checklist ticks itself off (time, who, value), XLSX protocol. |

## Automatic test on a running PLC (1)

Writes to DBs, bit memory and outputs, checks the result and restores all values; PLCSIM, Web API or S7+. A real PLC only when the user allows and confirms it.

| Tool | | Description |
|---|---|---|
| `tia_plc_test` | **W** | Automatic test of the program on a running PLC: writes values to DBs, bit memory (M) and outputs, waits, checks the result and finally restores every written variable (also after an error, a cancel or a met stop_if). |

## Hardware – modules (5)

Free slots, moving and copying modules, swapping for another type while keeping the configuration, module description.

| Tool | | Description |
|---|---|---|
| `tia_change_module_type` | **W** | Replaces a module / CPU with a compatible type or another firmware version while keeping the configuration (DeviceItem.ChangeType) – e.g. |
| `tia_device_manage` | **W** | Managing devices and modules of the project: action = rename (new_name; the device, or the module in item_path), delete (the whole device, or the module in item_path), pn_number (PROFINET device number of an IO station; without number it… |
| `tia_move_module` | **W** | Moves (or with copy=True copies) a module to another rack position – also into another device (target_device); parameters and addresses go with it. |
| `tia_plug_locations` |  | Rack slots of a device (read only): occupied positions (module, TypeIdentifier, path) and free positions (GetPlugLocations) – basis for tia_plug_module / tia_move_module. |
| `tia_update_module_description` | **W** | Updates module descriptions (ModuleDescriptionUpdater – a newer HSP/GSD revision in the catalog). |

## HMI – Unified lists, scripts and tags (20)

Text and graphic lists, global script modules, native tag export and import, limits, screen groups, rescaling to another resolution, validation, dynamizations and plant views.

| Tool | | Description |
|---|---|---|
| `tia_hmi_unified_add_dynamization` | **W** | Dynamization of an item property of any kind: script (with trigger: cycle, tags, custom cycle; SyntaxCheck in the result), expression (formula), flashing (colors, rate, condition – color properties only), resource_list (text/graphic list… |
| `tia_hmi_unified_attribute_info` |  | Which attributes of a WinCC Unified object can be written (GetAttributeInfos → AccessMode), current values, compositions and actions. |
| `tia_hmi_unified_export_tags` |  | Native YAML export of WinCC Unified HMI tags per tag table (out_dir/<table>/…). |
| `tia_hmi_unified_import_lists` | **W** | Imports text / graphic lists from YAML (files from tia_hmi_unified_lists out_dir or edited by hand); a list with the same name is overwritten. |
| `tia_hmi_unified_import_script_modules` | **W** | Imports global script modules from a folder (export of tia_hmi_unified_script_modules) or one module from text (module + code). |
| `tia_hmi_unified_import_tags` | **W** | Imports HMI tags from YAML (format of tia_hmi_unified_export_tags) – each file into `table`, otherwise into the table named like the file; existing tags are overwritten, new ones created. |
| `tia_hmi_unified_lists` |  | WinCC Unified text, graphic (V21) and system text lists: kind = text \| graphic \| system \| all. |
| `tia_hmi_unified_plant_views` |  | Plant views (WinCC Unified V21, Cpm.PlantViewsProvider): views, assigned HMI and the node tree with plant objects. |
| `tia_hmi_unified_replace_in_script_modules` | **W** | Find and replace in the code of global script modules (export → replace → import of the changed modules only, backup of the original export, check of remaining matches). |
| `tia_hmi_unified_resize_screens` | **W** | Rescales Unified screens to the panel resolution (HmiScreen.ResizeScreen): resolution ('1280x800') first changes the device resolution (runtime settings), then screens and items are scaled by the ratio of old and new resolution (without a… |
| `tia_hmi_unified_screen_groups` |  | WinCC Unified screen groups (tree) with their screens and the root screens. |
| `tia_hmi_unified_script_modules` |  | Global script modules of WinCC Unified (HmiSoftware.Scripts): names and functions; include_code=True returns the JavaScript; out_dir stores the native export (<module>.hmi.yml + .js, git-friendly). |
| `tia_hmi_unified_set_list` | **W** | Creates or overwrites a WinCC Unified text (kind=text) or graphic (kind=graphic, V21) list – Openness has no Create, so YAML is generated and imported – or deletes it (delete=True). |
| `tia_hmi_unified_set_plant_view` | **W** | Plant views (V21): create_view (optionally hmi_device) \| rename_view \| delete_view \| assign_hmi \| create_node (node = path 'Area/Unit', creates intermediate nodes; plant_object_type = plant object type of the new node) \| rename_node \|… |
| `tia_hmi_unified_set_screen_groups` | **W** | Unified screen groups: create_group (path 'A/B') \| rename_group \| delete_group (only empty) \| create_screen (new screen in a group). |
| `tia_hmi_unified_set_tag_tables` | **W** | Groups and tables of Unified HMI tags: create_group (path 'A/B') \| rename_group \| delete_group \| create_table (optionally in a group) \| rename_table \| delete_table (only empty). |
| `tia_hmi_unified_set_thresholds` | **W** | Edits the thresholds of a numeric Unified HMI tag: the two fixed thresholds (Upper / Lower Threshold) are selected by index, name or mode and get a value (value type Constant / Tag is set automatically). |
| `tia_hmi_unified_tag_details` |  | Details of a Unified HMI tag: all properties incl. |
| `tia_hmi_unified_tag_tables` |  | WinCC Unified tag tables including tables in tag table groups, with tag counts and the group tree; optionally the system tags. |
| `tia_hmi_unified_validate` |  | Validation of WinCC Unified without compiling: Validate() of screens, items, tags, connections, alarms and runtime settings plus SyntaxCheck() of scripts (dynamizations and events). |

## HMI – Unified layers, screens as YAML and navigation (5)

Object order (z-order) and screen layers: reading, bring to front and send to back, moving to a layer, hiding a layer; export and import of whole screens as YAML (changes from TIA Portal V21.1); navigation generator (menu buttons, screen windows, function keys) and analysis of a screen export.

| Tool | | Description |
|---|---|---|
| `tia_hmi_unified_export_screens` |  | Export WinCC Unified screens as YAML (*.screen.hmi.yml – the native TIA Portal V21.1 format: objects, properties, dynamizations, events, scripts, layers). |
| `tia_hmi_unified_import_screens` | **W** | Import WinCC Unified screens from YAML (*.screen.hmi.yml from tia_hmi_unified_export_screens, edited or from another device), recursively from src_dir. |
| `tia_hmi_unified_layers` | **W** | Layers and object order (z-order) of a WinCC Unified screen. |
| `tia_hmi_unified_navigation` | **W** | WinCC Unified navigation generator: draws a menu with ChangeScreen buttons from a tree of screens. |
| `tia_hmi_unified_screen_yaml_info` |  | Analysis of a WinCC Unified screen export (*.screen.hmi.yml from tia_hmi_unified_export_screens; a file or a folder recursively): size, layers, counts and keys of object types, types TIA-MCP does not know, nested objects and traces of a… |

## Language conversion (LAD/FBD ↔ SCL, VB → JS) (2)

LAD/FBD block to SCL (and SCL to LAD/FBD where possible) as a new block next to the original, with compilation and interface comparison; Comfort VB scripts to Unified JavaScript with places marked for the AI and a syntax check.

| Tool | | Description |
|---|---|---|
| `tia_convert_block` | **W** | Converts an FB/FC between languages: to="SCL" = LAD/FBD (including SCL/STL networks in the block) → SCL; to="LAD"/"FBD" = SCL → LAD/FBD where possible (logic, S/R, MOVE and arithmetic, timers, counters, calls; ELSE, CASE, loops and… |
| `tia_hmi_convert_vbscript` | **W** | Converts VB scripts of WinCC Comfort/Advanced to WinCC Unified JavaScript. |

## HMI – fixes after Comfort → Unified migration (3)

Symbol library objects to dynamic SVG widgets, truncated texts and characters in alarm texts.

| Tool | | Description |
|---|---|---|
| `tia_hmi_migrate_symbol_library` | **W** | Converts Comfort/Advanced "Symbol library" objects (after the TIA migration empty GraphicViews without a foreground color) into WinCC Unified dynamic SVG widgets. |
| `tia_hmi_unified_fit_texts` | **W** | Texts that do not fit after a Comfort→Unified migration and end with "…" (buttons, text fields, labels): measures the text in the runtime language (runtime_language, e.g. |
| `tia_hmi_unified_fix_alarm_texts` | **W** | Fixes double-escaped characters in WinCC Unified alarm texts after a migration (runtime shows "--&gt;" instead of "-->"): '&amp;gt;' → '&gt;', also &amp;lt; &amp;amp; &amp;quot; &amp;#NNN; – discrete and analog alarms, all languages,… |

## HMI – Unified script review and custom widgets (3)

Review of screen and global module JavaScript, offline test of module functions in Node.js with a runtime mock, a Custom Web Control skeleton and a dynamic SVG widget from a description.

| Tool | | Description |
|---|---|---|
| `tia_hmi_unified_generate_widget` | **W** | Custom WinCC Unified object from a description. |
| `tia_hmi_unified_graphics` | **W** | Project graphics (images for graphic views, buttons and symbols of WinCC Unified; shared by the whole project). |
| `tia_hmi_unified_script_review` |  | Reviews WinCC Unified JavaScript and tests functions of global modules offline. |

## HMI – Comfort and migration (6)

Complete export and import of Comfort panels (screens, lists, connections, cycles, VB scripts) for migration and versioning.

| Tool | | Description |
|---|---|---|
| `tia_hmi_comfort_export` |  | Exports one classic WinCC object as SimaticML: kind = screens \| templates \| popups \| slideins (name = Top/Bottom/Left/Right) \| tag_tables \| text_lists \| graphic_lists \| connections \| cycles \| vbscripts \| global_elements \| overview \|… |
| `tia_hmi_comfort_import` | **W** | Imports one SimaticML object into classic WinCC (override): the kind is detected from the XML; an existing object is replaced in its folder, a new one goes to folder ('A/B', created). |
| `tia_hmi_comfort_import_all` | **W** | Re-imports an export from tia_hmi_comfort_export_all (manifest.json, otherwise by subfolders) in the right order: graphics → lists → cycles → tags → VB scripts → templates → global elements → screens → pop-ups → slide-ins → overview. |
| `tia_hmi_comfort_objects` |  | Inventory of classic WinCC (Comfort/Advanced): screens, templates, pop-ups, slide-ins, tag tables, text and graphic lists, connections, cycles, VB scripts, global elements, screen overview, project graphics – names and folders. |
| `tia_hmi_comfort_text_list` | **W** | Text list of classic WinCC (Comfort) – creates or replaces it via SimaticML: entries = {"0": "Stop", "1": "Run", "2-5": "Range"} or a list with value / from-to / default and texts per language; list_range = Decimal \| Bit \| Binary; culture… |
| `tia_hmi_comfort_vbscript` | **W** | VB script of classic WinCC (Comfort/Advanced) – creates or replaces it via SimaticML: code, script_type = Sub \| Function, precode, user folder. |

## HMI – simulation and screenshots (3)

What the PC offers for runtime and simulation, preparing the HMI for simulation and a screenshot plan built from the navigation.

| Tool | | Description |
|---|---|---|
| `tia_hmi_runtime_prepare` |  | Prepares an HMI for simulation/runtime: compiles the HMI device (Unified panel/PC and Comfort; ICompilable on the device), returns errors plus 'blockers' Openness cannot fix (empty password in Runtime settings of a new Unified device in… |
| `tia_hmi_runtime_status` |  | What this PC offers for HMI runtime/simulation: WinCC Unified PC runtime (version, install type – e.g. |
| `tia_hmi_unified_screenshot_plan` |  | Screenshot plan for WinCC Unified built from the project: start screen (Runtime settings), navigation buttons (ChangeScreen in event scripts + button text in language lang) and screens shown in screen windows → click order through all… |

## HMI – automated test in simulation (2)

A test plan from the WinCC Unified project and its run against the simulation and PLCSIM Advanced: navigation, buttons, I/O fields and alarms, a report with screenshots of failures.

| Tool | | Description |
|---|---|---|
| `tia_hmi_test_plan` |  | Plan of an automatic WinCC Unified HMI test built from the project (read-only): nav = navigation buttons (after the click the texts of the target screen are visible), button = buttons whose event writes a constant to a PLC tag… |
| `tia_hmi_test_run` | **W** | Automatic WinCC Unified HMI test against a SIMULATION: a browser (Playwright) drives the Unified runtime web client on this PC (url, default https://localhost/WebRH; login user + password_file / password_env) and checks and sets values in… |

## HMI runtime & screenshots (2)

Starting and stopping the WinCC Unified simulation with confirmation, and screenshots of the screens for the manual straight from the running simulation.

| Tool | | Description |
|---|---|---|
| `tia_hmi_runtime_control` | **W** | Starts / stops / reports the state of a WinCC Unified PC runtime SIMULATION via the SIMATIC Runtime Manager CLI (no window): action = state (read-only) \| start \| stop. |
| `tia_manual_screenshots` |  | HMI screen screenshots for the operating manual (data.json from tia_manual_collect) – also afterwards, when the simulation is started only after data collection. |

## HMI – live Unified runtime (13)

Reading and writing tags, active and logged alarms and logged values of a running WinCC Unified runtime via GraphQL or Open Pipe, plus an automatic alarm test with PLCSIM into the FAT report and the runtime script debugger (breakpoints, stepping, variables).

| Tool | | Description |
|---|---|---|
| `tia_hmi_rt_alarm_action` | **W** | Alarm actions in a RUNNING WinCC Unified runtime: action = acknowledge \| reset \| disable \| enable \| shelve (shelve_timeout = runtime timespan) \| unshelve. |
| `tia_hmi_rt_alarm_test` | **W** | Automatic HMI alarm test: PLCSIM Advanced (instance – REQUIRED, CPU in RUN) sets the condition, the WinCC Unified runtime (simulation connected to PLCSIM) must show the alarm with the correct text and class, the alarm is acknowledged in… |
| `tia_hmi_rt_alarms` |  | Active alarms of a RUNNING WinCC Unified runtime (GraphQL activeAlarms): name, instance, state (RAISED, RAISED_ACKNOWLEDGED, RAISED_CLEARED…), class, priority, event and info text in the given language (default en-US), raise /… |
| `tia_hmi_rt_browse` |  | Browses the objects of a running WinCC Unified runtime (GraphQL browse): tags, structures, alarms, alarm classes and logging tags with name, display name, kind and data type. |
| `tia_hmi_rt_debug` | **W** | Script debugger of the RUNNING WinCC Unified Runtime (same interface as Chrome chrome://inspect; enable it in the Runtime Manager, targets: tia_hmi_rt_debug_targets). |
| `tia_hmi_rt_debug_targets` |  | Targets of the WinCC Unified Runtime script debugger (Chrome DevTools Protocol, HTTP /json): host = IP / name of the PC with the runtime (default this PC, from .env TIA_MCP_HMI_RT_DEBUG_HOST or TIA_MCP_HMI_RT_HOST; another PC only in the… |
| `tia_hmi_rt_logged_alarms` |  | Alarm history from the archive of a WinCC Unified runtime (GraphQL loggedAlarms) for the period start–end (ISO 8601 or '-24h', '-7d', 'now'): name, state, class, priority, text, raise / acknowledgment / clear times, user. |
| `tia_hmi_rt_logged_values` |  | Logged values from the archive of a WinCC Unified runtime (GraphQL loggedTagValues): logging_tags = 'Tag:LoggingTag' (max 50), start / end = ISO 8601 (no zone = local time) or relative '-15m', '-2h', '-1d', 'now'; max_values (default… |
| `tia_hmi_rt_pipe` | **W** | WinCC Unified Open Pipe – fallback without GraphQL on the PC with the runtime (pipe \\.\pipe\HmiRuntime, user in the group "SIMATIC HMI"). |
| `tia_hmi_rt_read` |  | Current tag values from a RUNNING WinCC Unified runtime (GraphQL tagValues): value, quality (GOOD_CASCADE, BAD/NOT_CONNECTED…) and timestamp; an error on one tag does not stop the others (errors). |
| `tia_hmi_rt_status` |  | Connects to a RUNNING WinCC Unified runtime (PC Runtime or its simulation, not a panel) via GraphQL: logs in a UMC user and returns the endpoint, the user and their groups, session expiry and the certificate fingerprint (cert_sha256). |
| `tia_hmi_rt_watch` |  | Watches tags of a running WinCC Unified runtime for duration_s (max 3600 s), reading every interval_s (min 0.2 s): number of samples and changes, min/max/last value per tag, list of changes (time, tag, from → to) and optionally a CSV… |
| `tia_hmi_rt_write` | **W** | Writes tag values to a RUNNING WinCC Unified runtime (GraphQL writeTagValues); a tag connected to the PLC changes the value in the PLC. |

## Commissioning – extended (7)

Transactions with rollback on error, download to a folder or card, .psc files, DB value snapshots, online connection and R/H status.

| Tool | | Description |
|---|---|---|
| `tia_db_load_values` | **W** | Writes ACTUAL values of data blocks into the running PLC (TIA V21 ValueService): source = snapshot (snapshot from the project) \| start_values. |
| `tia_db_snapshot` | **W** | Snapshot of the ACTUAL values of data blocks (TIA V21 ValueService): create=True connects to the PLC, stores the actual values as a snapshot in the project and returns them (the members' 'Snapshot' attribute; out_dir also saves all values… |
| `tia_download_to_folder` |  | Downloads the PLC (HW + SW) into a FOLDER instead of a device – image for a SIMATIC Memory Card (S7_JOB.S7S, SIMATIC.S7S). |
| `tia_export_psc` |  | Exports the PC station configuration to a .psc file for the SIMATIC card reader (PC systems: Software Controller, Open Controller, IPC with applications). |
| `tia_online_connect` |  | Online connection to a CPU answering the login dialogs: address = CPU IP address (TIA V21 GoOnline(ConfigurationAddress)), access-level password / user login only via password_file / password_env, the PLC TLS certificate is reported… |
| `tia_rh_status` |  | State of an S7-1500R/H redundant system (RHOnlineProvider): primary and backup CPU state and PC interfaces; probe=True briefly connects to both CPUs (optionally to given IPs) and disconnects. |
| `tia_transaction_run` | **W** | Atomic batch: runs steps [{tool, args}] inside ONE TIA transaction (TIA V16+, ExclusiveAccess + Transaction). |

## Drives – commissioning (9)

Startdrive: motor data and motor codes, function modules, security, the safety acceptance test report, online actions and DCC charts.

| Tool | | Description |
|---|---|---|
| `tia_drive_commissioning_info` |  | What Startdrive offers on a drive via Openness (DFI): third-party motor/encoder configuration incl. |
| `tia_drive_dcc` |  | DCC (Drive Control Chart) of a drive: charts, DCB libraries and block types, chart content (blocks, pins, values) and export to a file. |
| `tia_drive_dcc_edit` | **W** | Edit DCC: create a chart, add a DCB block, connect pins, set a pin value, import a chart exported by tia_drive_dcc, delete a chart. |
| `tia_drive_functions` | **W** | Drive object functions: activate/deactivate function modules (basic positioner EPOS, technology controller PID) and Safety axis type on 3rd-generation drives, drive object activation (S120), drive object type, Safety checksum update and… |
| `tia_drive_motor` | **W** | Offline motor setup of a SINAMICS drive: motor type, rated data (p304–p311 – the only Openness path to these parameters), Siemens motor code, SIMOGEAR MLFB and third-party encoder; returns before/after values with read-back verification. |
| `tia_drive_online` |  | Online drive (Startdrive online): status and parameters read directly from the drive; an offline drive returns NotOnline. |
| `tia_drive_online_action` | **W** | Online actions on a drive: copy RAM to ROM for all drive objects, or factory reset (only with confirm=True on explicit user request). |
| `tia_drive_safety_acceptance` | **W** | Safety Integrated acceptance test of a drive (TIA V21): select/deselect test functions (STO, SS1, SLS…), reset the selection and write the test protocol to a file. |
| `tia_drive_security` | **W** | Security of 3rd-generation SINAMICS drives (S200, S210 6SL5, G220): switch user management (UMAC) and drive data encryption (DDE; password via password_file, "ask" = window for the user, or password_env; never stored or logged). |

## Drives – firmware and parameter transfer (6)

Changing the drive firmware version even where Change device is refused (re-creating the drive with network, telegrams, parameters and axes), rollback, copying and importing parameters.

| Tool | | Description |
|---|---|---|
| `tia_drive_change_firmware` | **W** | Change the firmware version of a SINAMICS drive (same article number) even where Change device is refused: tries ChangeType first, otherwise snapshots the drive, keeps the old one as a renamed backup, creates the new version and restores… |
| `tia_drive_copy_params` | **W** | Copy drive parameters from drive A to drive B (series machines, replacement) – only differing values, structural parameters first, verified by read-back; dry_run shows the changes. |
| `tia_drive_firmware_rollback` | **W** | Undo a firmware change done by re-creating the drive: deletes the new drive, renames the backup back and restores network, telegram addresses and axis connections from the snapshot. |
| `tia_drive_import_params` | **W** | Import drive parameters from XLSX/CSV exported by tia_drive_export_params, from JSON or from a drive snapshot – writes only differing values; dry_run shows the changes. |
| `tia_drive_dcc_convert` | **W** | DCC chart to Startdrive from a JSON/YAML/CSV description (from a STARTER printout) or a Startdrive ZIP: checks block types, plans tia_drive_dcc_edit steps, dry_run=False runs them. |
| `tia_drive_migrate` | **W** | Drive to Startdrive from a STARTER / SCOUT / Drive ES / MICROMASTER 4 parameter export (txt/csv/xlsx/xml/json) or a project drive (MM4 → G120, G120 FW3 → FW4, G120 → G220, S120 → S220): converts parameters by Siemens FAQ rules, proposes… |

## Motion – servo axis and templates (3)

A servo axis in one call (drive, PROFINET, telegram, technology object, mechanics, limits) and control blocks for a basic axis, gearing and camming.

| Tool | | Description |
|---|---|---|
| `tia_kinematics_configure` | **W** | Kinematics technology object (S7-1500T) in structured form: kinematics type, geometry parameters, KCS/OCS frames, tools, workspace and kinematics zones and axis assignment. |
| `tia_motion_template` | **W** | Generate an SCL function block for S7-1500(T) Motion Control: basic axis, gearing (MC_GearIn / MC_GearInPos), camming (MC_InterpolateCam + MC_CamIn) or synchronized motion simulation; dry_run returns the source. |
| `tia_servo_axis_setup` | **W** | Servo axis in one call: create the SINAMICS drive, connect it to PROFINET, set the telegram, create the technology object, connect it to the drive, set mechanics, dynamics and limits and optionally add a control FB. |

## Motion (7)

Cams, interpreter programs and their mappings, connecting technology objects to hardware.

| Tool | | Description |
|---|---|---|
| `tia_cam_export` |  | Exports a TO_Cam (S7-1500T) as MCD segment table (with points), Scout, point list or binary file. |
| `tia_cam_import` | **W** | Imports cam data into a TO_Cam from points [[x, y], …] or a file (x/y point table, MCD, Scout, binary); verified by re-export. |
| `tia_interpreter_export` |  | Source text of an interpreter program (TO_InterpreterProgram, S7-1500T), optionally saved to a file. |
| `tia_interpreter_import` | **W** | Loads an interpreter program (TO_InterpreterProgram) from text or a file and verifies it by re-export. |
| `tia_interpreter_mappings` | **W** | Interpreter mappings (TO_InterpreterMapping, TIA V21): alias → technology object, alias → DB member; add, remove and list. |
| `tia_motion_objects` |  | PLC technology objects including measuring inputs, output cams and cam tracks below axes: type, version, axis and available Openness services (cam data, HW connection, interpreter, couplings). |
| `tia_to_hw_connect` | **W** | Hardware connection of a measuring input, an output cam / cam track or a TO_Ident: output PLC tag (cam on a standard DQ), bit address (%I0.3 / %Q1.2) or module and channel only on suitable hardware (TM Timer DIDQ …; plain DI/DQ are… |

## Safety – administration (1)

The official collective F-signature from TIA V21, the F-program password and the F-I/O status block.

| Tool | | Description |
|---|---|---|
| `tia_safety_admin` | **W** | Safety Administration of an F-CPU (write). |

## Libraries – maintenance (5)

Version comparison, a check for outdated instances, harmonization, clean-up, master copies and archiving of the global library.

| Tool | | Description |
|---|---|---|
| `tia_global_library_manage` | **W** | User global library as a file: create, save, save_as (copy into folder target_dir – the library takes the folder name and the open library switches to the copy), archive (compressed / none / discard restorable data), close (with unsaved… |
| `tia_library_compare` |  | Library comparison (TIA V21, CompareToLibrary): library (None = project library, otherwise an open global library) against target_library ('project' / global library name). |
| `tia_library_create_master_copy` | **W** | Creates a master copy from a project object (MasterCopyComposition.Create): block, data_type, tag_table, watch_table, device, hmi_screen, hmi_tag_table (Comfort). |
| `tia_library_maintain` | **W** | Library maintenance (project or open global library; selection type_names / folders, none = whole library). |
| `tia_library_update_check` |  | Update check (UpdateCheck): which type instances in the project are not on the current version of the library (None = project library, otherwise an open global library). |

## PLC – checksums and extras (10)

Checksums, a software comparison of two PLCs, linked tags, the process image, write protection, instance DBs and alarm texts.

| Tool | | Description |
|---|---|---|
| `tia_block_write_protection` | **W** | Write protection of a block (TIA V21 PlcBlockWriteProtectionProvider; the block can still be read but not changed). |
| `tia_compare_plc_software` |  | Offline comparison of a PLC program with another PLC (PlcSoftware.CompareTo, like TIA Compare offline/offline): blocks, UDTs, tags… only left / only right / different. |
| `tia_create_instance_db` | **W** | Creates an instance DB for an FB (PlcBlockComposition.CreateInstanceDB). |
| `tia_linked_tags` |  | Which PLC tags sit on the I/O channels of the modules (TIA V21 PlcTagProvider.GetLinkedTags): channel → tags (name, address, table). |
| `tia_plc_alarm_textlists` |  | PLC alarm text lists (user and system: name, ID, range, comment). |
| `tia_plc_checksums` |  | Offline PLC checksums (PlcChecksumProvider: Software and TextLists – the CPU shows the same values online; equal = this program is in the PLC) and block metrics (TIA V21: load/work memory size, download, compile and code change date). |
| `tia_process_image` | **W** | Process image of a module (TIA V21): without parameters only reads the addresses and their partition. |
| `tia_prodiag_block_info` |  | Exports the ProDiag information of a compiled ProDiag FB to a folder (CodeBlock.ExportProDIAGInfo – basis for HMI/documentation of supervisions). |
| `tia_project_text_categories` |  | Categories of project texts (TIA V21 Project.TextCategories: block comment, alarm text…) for the filtered export tia_export_project_texts(categories=…, devices=…). |
| `tia_virtual_plc_compile` | **W** | Project setting 'support virtual PLC during block compilation' (TIA V21 VirtualPlcSettingsProvider). |

## Project – identity and settings (12)

Object IDs, project history and archiving, TIA Portal information, diagnostic settings, the PLC web server and display logo, telecontrol.

| Tool | | Description |
|---|---|---|
| `tia_custom_identity` | **W** | Custom key–value pair stored in the project on a device or module (CustomIdentityProvider) – e.g. |
| `tia_diag_settings_export` |  | Exports the project's diagnostics settings to .dat: 'prodiag' (ProDiag supervision settings) and 'sysdiag' (system diagnostics – classes and texts of messages). |
| `tia_diag_settings_import` | **W** | Imports diagnostics settings into the project: kind = 'prodiag' \| 'sysdiag', path = .dat from tia_diag_settings_export. |
| `tia_module_info` |  | HW catalog (ModuleInformationProvider): all versions of an article number ('OrderNumber:6ES7 521-1BH00-0AB0'), and with a version ('…/V2.2') also the racks / devices the module fits into (e.g. |
| `tia_object_id` |  | Stable ID of a project object (ObjectIdentifierProvider) – survives renaming and moving; useful for links from external tools (EPLAN, tickets, Git). |
| `tia_plc_display_logo` | **W** | Custom logo on the display of an S7-1500 CPU (FrontPanelDisplay): without parameters only reads the settings. |
| `tia_plc_webserver` | **W** | CPU web server: without parameters only reads (Webserver* attributes, web server access to watch/force tables, V21 web applications and system pages). |
| `tia_portal_info` |  | The TIA Portal installation the server is connected to: products and optional packages with versions (Startdrive, Safety, Test Suite…), attached Openness sessions, Multiuser servers and TIA settings (read-only). |
| `tia_project_archive` |  | Archives the project (.zap21…) into a folder – backup before bigger changes or for hand-over. |
| `tia_project_history` |  | Project history (creation, migration, upgrade, mass imports… with time), products used by the project and which of them are missing on this PC (compared with the installed TIA). |
| `tia_telecontrol_datapoints` |  | TeleControl data points of a CP in the station (CP 1243-1 TeleControl Basic…, TelecontrolManagement): TeleControl communication state, protocol, data points (name, type, index, cycle). |
| `tia_telecontrol_import` | **W** | TeleControl CP data points: csv_path = import CSV (format of the tia_telecontrol_datapoints export), tags = new data points from PLC tags (names), activate = switch on TeleControl communication of the CP, replace=True deletes the existing… |

## Offline help (1)

Search in the bundled TIA-MCP documentation without internet – for local models and offline operation.

| Tool | | Description |
|---|---|---|
| `tia_docs_search` |  | Searches documentation, no TIA needed. source: tiamcp (default – bundled TIA-MCP docs: profiles, local models, licence, write mode, plans…), tia_help (TIA Portal help installed on this PC, offline index), company (the company's own… |

## Long-running background jobs (1)

Importing dozens of sources, compiling large PLCs and HMIs and saving in a separate process that survives a server restart; job status and cancellation.

| Tool | | Description |
|---|---|---|
| `tia_worker_run` | **W** | Long-running operation in a separate process (worker) – survives an MCP server restart and the server does not hang meanwhile: tools calling Openness immediately return TiaBusy with the job id, tia_job_status / tia_job_cancel /… |

## TIA instances and projects (2)

Starting a TIA Portal instance with or without a window (another version too), opening a project with an upgrade or from an archive, save as.

| Tool | | Description |
|---|---|---|
| `save_project_as` | **W** | Saves the open project into a new folder target_dir (it must not exist; the project gets the folder's name), e.g. |
| `tia_start_instance` |  | Starts a new TIA Portal instance and makes it the active one (existing connections stay, switch back with connect_to_tia). |

## Core, safeguards and project (35)

TIA connection, status, snapshots and restore, plans with approval, write mode, search, diagnostics.

| Tool | | Description |
|---|---|---|
| `close_project` | **W** | Close the project. With unsaved changes it refuses unless save=True or discard_changes=True (only on explicit user request). |
| `connect_to_tia` |  | Connects to a running TIA Portal instance and makes it the active one: by PID, or by (part of) the project name (project_name, case-insensitive); with neither, connects to the first one found. |
| `create_project` | **W** | Creates a new empty project in the connected TIA Portal instance (Projects.Create) and leaves it open. |
| `get_project_info` |  | The open project: name, path and whether it has unsaved changes (is_modified). |
| `get_running_tia_instances` |  | List of running TIA Portal instances of all installed versions (PID, mode, project, tia_version). |
| `open_project` |  | Opens a project (.ap20, .ap21, .ap21_1 …). |
| `save_project` | **W** | Saves the project (permanently writes all changes – save only after the user agrees). |
| `tia_activate_license` |  | Activates a TIA-MCP license: license key BA-LIC-… (offline) or order code BA-ORD-… (online via the Benešl Automation license portal – issues a license for this PC's Hardware ID). |
| `tia_build_index` |  | Builds/updates the project's full-text index (blocks: SCL/pseudologic/interface, PLC tags, UDT, Unified screens). |
| `tia_call_tool` |  | Calls any TIA-MCP tool by name, also one hidden by the active profile (find it with tia_find_tools), with the same safeguards (write lock, snapshots, workplans, licence; read-only mode allows read tools only). |
| `tia_check_names` |  | Checks variable names against the naming convention. |
| `tia_doctor` |  | Environment diagnostics without touching the project: Python and pythonnet, TIA and Openness installation, the “Siemens TIA Openness” group, privilege level, running TIA and connection, the TIA-MCP licence and the Siemens licences in ALM… |
| `tia_find_tools` |  | Finds TIA-MCP tools (including ones the active profile hides) by words in the name and description, e.g. |
| `tia_get_conventions` |  | Returns the project conventions (naming, languages, libraries, write safety) from docs/CONVENTIONS.md. |
| `tia_get_license_info` |  | Returns Benešl Automation license information, Hardware ID (HWID), activation status and remaining trial quota. |
| `tia_get_status` |  | Server status: connection to TIA, open project, Openness version, write mode, number of snapshots, license. |
| `tia_job_cancel` |  | Asks a running job to cancel (the current step finishes). |
| `tia_job_status` |  | Status of a background job (without job_id a list of all – server threads and worker processes "w-…" from tia_worker_run). |
| `tia_list_snapshots` |  | List of automatic snapshots (backups taken before a write), newest first. |
| `tia_list_toolsets` |  | Active tool profile and hidden tools. Profiles (full\|core\|plc\|hmi\|hmi_config\|docs\|readonly\|sim\|commissioning\|security\|migration\|drives\|local\|local_write\|copilot) are set in .env (TIA_MCP_PROFILE / TIA_MCP_TOOLSETS, "+tia_xxx" adds and… |
| `tia_plan_approve` |  | Approves the plan. Call ONLY after the user has explicitly approved the plan in the chat. |
| `tia_plan_create` |  | Creates a plan for a multi-step change. steps = [{"tool": "<MCP tool name>", "args": {...}, "note": "..."}]. |
| `tia_plan_discard` |  | Discards a change plan (workplan) from tia_plan_list – a plan that was not executed can no longer be approved or run. |
| `tia_plan_execute` |  | Executes an approved plan step by step (every write step goes through a snapshot and an audit). |
| `tia_plan_list` |  | List of plans (optional filter: draft\|approved\|running\|done\|failed\|discarded). |
| `tia_plan_request_approval` |  | Asks the USER to approve a plan directly in the MCP client (Claude Code, Claude Desktop, VS Code … show a prompt with the plan steps). |
| `tia_plan_show` |  | Readable overview of the plan – show it to the user for approval. |
| `tia_project_overview` |  | Compact summary of the open project: PLCs (block counts by type/language, F-CPU, inconsistent blocks, folders, tag tables, UDTs), HMIs (Unified/Comfort, screens), other device types. |
| `tia_prune_snapshots` | **W** | Clean up old snapshots: deletes those older than max_age_days but keeps keep_min newest per project. |
| `tia_read_snapshot` |  | Returns the XML content of a snapshot (the object's state before the write). |
| `tia_restore_snapshot` | **W** | Restores an object from a snapshot (undoes a write). |
| `tia_search` |  | Full-text search via the index (tia_build_index): FTS5 syntax ('ventil*', '"FB_AI" AND limit', 'name:FB_*'), falls back to LIKE on a syntax error. |
| `tia_set_write_mode` |  | Switch write mode: 'read_only' (no tool may change the project) or 'write'. |
| `tia_ui_dialogs` |  | Open dialogs in TIA Portal that block Openness (the main window is disabled). |
| `tia_where_used` |  | Where a symbol (tag, DB, block, #variable) is used – via the index (fast, offline), searches the symbol text. |

## Project without TIA Portal (1)

Reads a V15.1 to V21.1 project, archive or global library straight from its files: blocks, tags, hardware, screens and the content of WinCC Unified faceplates, search, source export and pictures of screens. The project is not changed.

| Tool | | Description |
|---|---|---|
| `tia_offline_project` |  | Reads a TIA Portal project (V15.1–V21.1) straight from its files, without a running or even installed TIA Portal; never changes the project. |

## Backup vs. project diff (1)

What changed since the pre-write backup – diff against the current state of the block, UDT, table or HMI. Writes nothing.

| Tool | | Description |
|---|---|---|
| `tia_snapshot_diff` |  | What changed since a backup: unified diff of the snapshot against the CURRENT state of the object in the project – blocks, UDTs, tag tables, HMI screens and tags. |

## Git and CI (4)

Repository with a remote (GitHub, GitLab, Azure DevOps, Gitea), pipeline template, automatic checks with JUnit output, run history and versioned releases with a tag.

| Tool | | Description |
|---|---|---|
| `tia_ci_run` |  | Automatic checks of the open project – the same as the pipeline on the runner: compile, review (PLC code review), unused (info only), safety_review (F-program), hmi_validate (WinCC Unified), unit_tests (PLCSIM Advanced, blocks in… |
| `tia_ci_runs` |  | Records of check runs (tia_ci_run / pipeline): without run_id a list (newest first: ok, pass/fail/error/skip counts, commit, duration); with run_id the detail – Markdown summary and failed cases. |
| `tia_git_setup` | **W** | Prepares a git repository for a TIA project and connects it to GitHub / GitLab / Azure DevOps / Gitea / Bitbucket: git init (branch main), .gitignore (no binary .ap* project), .gitattributes (export texts + .zap* archives via Git LFS),… |
| `tia_release` | **W** | Releases a project version from the git repo with the export: part = major \| minor \| patch \| X.Y.Z (semver in tia-project.json). |

## Standard and project portfolio (6)

Checking the project against the company standard (naming, languages, library with versions) and the company project portfolio with status.

| Tool | | Description |
|---|---|---|
| `tia_projects` |  | Company project portfolio – without TIA Portal, from files only. |
| `tia_standard_check` |  | Checks the open project against the company standard (tia-standard.json; without standard_path it is looked up in repo_dir, then in TIA_MCP_STANDARD, otherwise the default template). |
| `tia_standard_template` |  | Template of the company standard (tia-standard.json) to edit: block name patterns per type, allowed languages, consistency, know-how protection (allow \| forbid \| require), block number ranges, UDT pattern, tag prefixes by convention… |
| `tia_standard_derive` |  | Derives a company standard from the open (reference) project: dominant prefixes and naming style of blocks, UDTs, tags by address (DI/DO/AI/AO), constants and screens, block number ranges, languages in use, share of comments and know-how… |
| `tia_standard_manage` |  | Company standard in layers company → customer → order (files only, no TIA). |
| `tia_testsuite_export` |  | Export for TIA Portal Test Suite, without TIA (files to out_dir only). |

## Requirements, offers, system design and project comparison (4)

Analysis of the customer's requirements (requirements with IDs, missing information), estimate of hours and hardware by company norms, extra work against the offer, automation system design (I/O budget, stations, CPU, network, bill of materials) and comparison of two projects as a whole.

| Tool | | Description |
|---|---|---|
| `tia_architecture_plan` |  | Prepares from a tia_architecture_propose design (out_json) a plan to create the hardware in the open project: CPU, ET 200SP I/O stations and modules in slots with potential groups. |
| `tia_architecture_propose` |  | Automation system design from the specification (spec_path from tia_requirements / tia_spec_template, or analysis): I/O budget with reserve (reserve_percent, default 20 % from the catalogue), ET 200SP I/O stations by the Station column… |
| `tia_project_compare` |  | Compares two projects as a whole from text exports (tia_export_project_to_text / tia_git_commit) – without TIA Portal: devices only in A / B, MLFB bill of materials, modules (different MLFB, firmware), blocks identical / different… |
| `tia_requirements` |  | Analysis of the customer's requirements – without TIA Portal. |

## SCL formatting by company style (1)

Indentation, keyword case and spacing in SCL by the company style (default matches sources from TIA), diff preview, writing back to the block and code metrics.

| Tool | | Description |
|---|---|---|
| `tia_scl_format` | **W** | SCL formatter following the company style: indentation by structure, keyword case, spaces around operators and after commas, blank lines. |

## Playbooks (1)

Procedures for common tasks – the same as skills in Claude Code and Codex, prompts in Copilot and rules in Cursor.

| Tool | | Description |
|---|---|---|
| `tia_playbook` |  | Ready-made procedures (playbooks) for common tasks: getting started, safe change, review, git and CI, WinCC Unified, FAT and commissioning, service, libraries and standard, migration, documentation, translations, network and OPC UA,… |

## Workspace for VS Code (1)

The PLC program as source files (SCL, DBs, UDTs, tags) in a folder for VS Code and git: edit in the editor, push back to TIA with compilation and errors right on the lines, collision check against changes in TIA and a backup.

| Tool | | Description |
|---|---|---|
| `tia_workspace` | **W** | Working folder of one PLC for VS Code (or another editor, git): the program as TIA source files, edited in the editor and pushed back to TIA with compilation. |

## Engineering helpers (11)

Address map and free addresses, block copy with text replacement, program checks, commissioning generators and the TIA selection passed by the add-in.

| Tool | | Description |
|---|---|---|
| `tia_address_map` |  | PLC address map (%I, %Q, %M) from PLC tags and module I/O addresses, read-only: used ranges with tags and modules, overlapping tags (%MW10 vs %M11.3; error, a bit inside a word in %M only a warning), overlapping modules and %I/%Q tags… |
| `tia_analog_scaling` | **W** | Scaling of S7-1200/1500 analog inputs as an SCL function: NORM_X/SCALE_X with LIMIT to the nominal range 0…27648 (±10 V: −27648…27648), optional wire break / overflow (32767, for 4–20 mA also < −4864) and alarm limits. |
| `tia_clone_block` | **W** | Copy of a PLC block within the project with text replacement – 'the same for the second conveyor'. |
| `tia_m_to_db` | **W** | Conversion of memory bits (%M tags) into an optimized global DB – modernization of an old program. |
| `tia_open_items` |  | Open items in the program before FAT (read-only): TODO / FIXME / XXX / 'to do' / 'fix' / 'check' / 'temporary' comments (titles, block and network comments, interface, SCL/STL code), empty networks and empty blocks and FB/FC that nobody… |
| `tia_retain_map` |  | Retentivity (read-only): which global and instance DBs have retain members (Retain / SetInIDB), fully retain DBs, estimated retain data size in bytes per DB and in total (Bool = 1/8 B, String[n] = n+2; UDT and FB types without estimate –… |
| `tia_selection` |  | What the user selected in TIA Portal (project tree, Devices & networks, libraries) and passed on via the add-in (right-click → TIA-MCP Copilot → 'Předat do Claude (TIA-MCP)' or 'Předat do Claude s úkolem' – hand over with a task). |
| `tia_shared_instances` |  | Shared instances (read-only): the same instance DB, multi-instance (#Static) or IEC timer / counter / R_TRIG instance called in several places – the calls overwrite each other's state. |
| `tia_system_memory` |  | System and clock memory byte of the CPU (read-only): enabled?, address (MBx) and the tags located in these bytes. |
| `tia_tags_for_module` | **W** | Creates PLC tags for the FREE channels of a module (channels that already have a tag are skipped) – after plugging a new module. |
| `tia_watch_table_from_block` | **W** | Commissioning watch table from a block: instance interface (Input/Output/InOut/Static, .Q/.ET/.CV for timers and counters, display format by type) and the global operands the block reads and writes. |

## Programmer convenience (8)

Opening a block or table in the TIA editor, a compile-fix loop with error causes and code snippets, bulk renaming in one transaction, project notes for the AI and magic numbers to constants.

| Tool | | Description |
|---|---|---|
| `tia_auto_declare` | **W** | Adds variables that the code of an SCL block (FB / FC / OB) uses but that are not declared to the block interface (Auto Declare). |
| `tia_compile_explain` |  | Explains a PLC compile error without TIA Portal: for the message text (EN / DE / CS, copied from TIA) returns the cause, the fix steps and the TIA-MCP tools that fix it (catalogue "message → cause → fix"). |
| `tia_compile_fix` |  | Compiles the PLC software (or only block_name) and prepares the errors for fixing: grouped by block and cause (undefined variable, data types, unknown instruction, missing parameter, instance DB, changed interface, syntax…), with a code… |
| `tia_extract_constants` | **W** | Magic numbers in an SCL block → named constants. |
| `tia_plc_tree` | **W** | PLC program tree: folders, moves, deletion and block numbers. |
| `tia_project_notes` |  | Project notes for the AI (like CLAUDE.md, but for a TIA project): machine and process, conventions, decisions, pitfalls, work status. |
| `tia_rename_bulk` | **W** | Bulk renaming of PLC objects in one step: kinds = block \| data_type \| tag \| tag_table \| watch_table (default ['block']). |
| `tia_show` |  | Opens an object in the TIA Portal editor (the TIA window switches to it) – after a block is created or fixed the user sees it straight away. |

## TIA Portal V21.1 features (21)

Project version from ProjectInfo.txt, project check and repair, S7-1500 multicore and MUTEX, download-in-RUN estimate, hardware comparison from SIMATIC SD, Unified recipes and objects from the library, PLC firewall and secrets, CRA / IEC 62443 check, OPC UA client, F-I/O wiring tests, library translations and Startdrive V21.1.

| Tool | | Description |
|---|---|---|
| `tia_download_run_check` |  | Estimate whether changes can be downloaded to the PLC in RUN without stopping the machine (read-only) – from the diff of exports in a git repo. |
| `tia_drive_v21_1` | **W** | Startdrive V21.1 functions via Openness. action: functions – functions of 3rd generation drives (G220, S200, new S210) and their state; function_type + function_key + active switches a function on/off \| commissioning_start (mode = quick \|… |
| `tia_hw_documents_compare` |  | Compares the hardware of two projects or two versions from SIMATIC SD documents (HW YAML from tia_export_hw_documents or hardware_sd/ in a git repo from tia_export_project_to_text) – without TIA Portal. |
| `tia_know_how_protect_blocks` | **W** | Know-how protection of several PLC blocks in one call (TIA Portal V21.1, PlcBlocksProtectionProvider). |
| `tia_library_device_versions` | **W** | Device (firmware) versions the library types can be used with (TIA Portal V21.1, GetSupportedDeviceVersions) and bulk upgrade of the lowest supported version (UpgradeDeviceVersion), e.g. |
| `tia_library_texts` | **W** | Library text translations via Excel (TIA Portal V21.1): action = export – texts of types and master copies to XLSX (out_path; source_lang and target_langs as cultures 'cs-CZ', 'en-US', 'de-DE') \| import – translated XLSX back (in_path;… |
| `tia_opcua_client` | **W** | OPC UA client in the S7-1500 (TIA Portal V21.1 – new in Openness). |
| `tia_plc_alarm_textlists_sd` | **W** | PLC user alarm text lists as SIMATIC SD (YAML) – TIA Portal V21.1. |
| `tia_plc_multicore` | **W** | S7-1500 multicore (TIA Portal V21.1: CPU 1518-3 PN / 1518F/T/TF FW V4.2, Software Controller 1508S – OBs on user cores, MUTEX data type). |
| `tia_plc_tags_validate` |  | Checks PLC tag tables without compiling (TIA Portal V21.1, Validate on tag tables): invalid addresses, overlaps, unknown data types, duplicate names – with a list of errors and warnings. |
| `tia_programming_settings` | **W** | PLC programming settings of the project (TIA Portal V21.1) – named values: strict = strict type checking for system named value types, mismatch = warning \| error (how a type mismatch is reported during compilation). |
| `tia_project_info_file` |  | Project or global library versions and products without opening TIA (ProjectInfo.txt / LibraryInfo.txt written by TIA Portal V21.x on save). |
| `tia_project_validate` | **W** | Consistency check of the open project without a dialog (TIA Portal V21.1, ValidateAndRepairService – like Project › Check and repair). |
| `tia_safety_wiring_tests` | **W** | F-I/O wiring tests in the Safety Validation Assistant (TIA Portal V21.1). |
| `tia_security_cra_check` |  | Checklist 'CRA / IEC 62443-3-3 readiness' from the project settings (read-only): project protection (UMAC), anonymous user, password policy, PLC access level and access control, confidential data protection, certificate expiry reporting,… |
| `tia_security_v21_1` | **W** | S7-1500 security in TIA Portal V21.1 (FW V4.1+). |
| `tia_unified_from_master_copy` | **W** | Creates a WinCC Unified object from a library master copy (CreateFrom(MasterCopy), TIA Portal V21.1): kind = screen \| screen_group \| tag_table \| tag_table_group \| tag \| script_module \| text_list \| graphic_list \| parameter_set_type \|… |
| `tia_unified_hmi_udt` | **W** | WinCC Unified HMI UDTs (HMI data types) in the project library or an open global library (library) via Openness V21.1 (HmiStructureTypes; Openness does not see them from the HMI device). |
| `tia_unified_parameter_sets` | **W** | WinCC Unified parameter sets (recipes) via Openness V21.1. |
| `tia_unified_runtime_info` |  | Reads from WinCC Unified (TIA Portal V21.1): what = scheduler – scheduler tasks (out_dir = export the tasks to YAML files for git and review) \| script_functions – functions of global script modules with parameters (module = one module… |
| `tia_unified_screen_options` | **W** | WinCC Unified settings available via Openness from V21.1. |

## Tags in Excel, blocks and animations (3)

PLC tag tables to Excel and back, creating a block in any language with one tool and ready-made WinCC Unified object animations (visibility, colour, movement).

| Tool | | Description |
|---|---|---|
| `tia_create_program_block` | **W** | Creates a block in any language with one tool: language = SCL (scl_source = FUNCTION_BLOCK / FUNCTION / DATA_BLOCK / TYPE source) \| LAD \| FBD (spec as tia_create_lad_fbd_block) \| GRAPH (spec as tia_create_graph_block). |
| `tia_hmi_unified_animation_preset` | **W** | Ready-made WinCC Unified object animations in one call (script dynamization triggered by a tag change): visible_when / hidden_when – object visible / hidden when tag == value (without value = tag is TRUE) \| color_by_state – background… |
| `tia_plc_tags_excel` | **W** | PLC tag tables in Excel. action = export – tags (all or table_name, pattern = regex) to XLSX (out_xlsx; columns Table, Name, DataType, Address, Comment) for editing and bulk additions in Excel \| import – from XLSX/CSV (in_path; same… |

## Automation and block patterns (3)

Recovery after a TIA Portal crash, a nightly project check via Windows Task Scheduler and a library of proven SCL block patterns.

| Tool | | Description |
|---|---|---|
| `tia_block_pattern` | **W** | Library of proven SCL block patterns: motor, valve, analog (with UDTs, the same as the spec skeleton and vFAT), scale (analog scaling NORM_X/SCALE_X), debounce (input debouncing), alarm_delay (delayed fault with acknowledgement), runtime… |
| `tia_nightly_check` | **W** | Nightly project check without a CI server – a Windows Task Scheduler task runs the tia_ci checks every day at `time` (compile, review, unused objects, safety review, Unified validation, company standard, unit tests) on a COPY of the… |
| `tia_recover` |  | Recovery after a TIA Portal crash (TiaCrashed, TiaDisconnected): if the connection is fine, does nothing; if an instance with the same project is running, connects to it; otherwise (start_tia=True) starts TIA Portal in the version of the… |

## PLC program refactoring (3)

Fixing all calls of a block after an interface change and inserting calls, rewiring an operand across the whole program and bulk member attributes of DBs / UDTs (HMI, OPC UA, setpoint, retain) – with a diff preview and in one transaction.

| Tool | | Description |
|---|---|---|
| `tia_block_calls` | **W** | Calls of FB/FC block_name in the PLC program (SCL and LAD/FBD). |
| `tia_replace_operands` | **W** | Rewires operands across the whole PLC program (SCL, LAD, FBD, STL): mapping {source: target}, e.g. |
| `tia_set_member_attributes` | **W** | Bulk-sets member attributes of global DBs, UDTs and FBs: hmi_accessible (accessible from HMI/OPC UA/Web API), hmi_visible (visible in HMI engineering), hmi_writable (writable from HMI/OPC UA), setpoint, retain (True / False / 'SetInIDB'… |

## Firmware vulnerabilities and SBOM (PRO) (4)

Checks the project's article numbers and firmware versions against Siemens ProductCERT security advisories (CSAF) and the CISA KEV catalogue, recommended firmware and update plan, report and CycloneDX SBOM for the CRA.

| Tool | | Description |
|---|---|---|
| `tia_sbom_export` |  | Project SBOM (PRO edition, read-only) as CycloneDX 1.6 JSON for the CRA: components = article number + firmware version with their use in the project, tools = TIA-MCP and the installed TIA products; optionally the vulnerability findings… |
| `tia_vuln_check` |  | Firmware and component vulnerability check (PRO edition, read-only): all article numbers and firmware versions of the open project (or selected devices) against Siemens ProductCERT advisories and CISA KEV from the local database. |
| `tia_vuln_db` |  | Vulnerability database for the firmware check (PRO edition): Siemens ProductCERT security advisories (CSAF, article numbers + firmware version ranges, fixes, mitigations) and the CISA catalogue of known exploited CVEs. |
| `tia_vuln_fw_plan` |  | Firmware update plan from the vulnerability check (PRO edition, read-only): recommended firmware per item (lowest version fixing all advisories with a fix), download links, what stays without a fix and the mitigations, ordered KEV →… |

## Error reports to the vendor (3)

Recorded unexpected errors and a report with a preview before sending – anonymised, without the project or PLC data.

| Tool | | Description |
|---|---|---|
| `tia_error_reports` |  | Unexpected TIA-MCP errors recorded on this PC (logs/errors.jsonl, anonymised): when, tool, type, message, traceback and a summary per tool. |
| `tia_openness_quarantine` |  | Places where TIA Portal crashed while reading via Openness (device, screen, object and step: properties, text, dynamizations, events). |
| `tia_report_problem` |  | Report a problem or error in TIA-MCP to the vendor (Benešl Automation). |

## Licence and updates (4)

Licence activation, checking and installing signed updates, rollback.

| Tool | | Description |
|---|---|---|
| `tia_license_deactivate` | **W** | Releases the license of this PC on the license portal (moving to another computer) and removes it here. |
| `tia_update_check` |  | Checks for a new TIA-MCP version (vendor-signed manifest; at most once a day, force=True now): current/latest version, changelog, whether license maintenance covers it. |
| `tia_update_install` | **W** | Downloads and installs the new TIA-MCP version (vendor signature check, backup, license/settings preserved). |
| `tia_update_rollback` | **W** | Restores TIA-MCP to the version before the last update (from the backup in backups/). |

## Order and HMI generators (9)

An order from library modules (BA Standard or your own set) in one plan HW → PLC → HMI, rules generating the HMI from the PLC program with safe regeneration, and alarms from DB member comments.

| Tool | | Description |
|---|---|---|
| `tia_alarms_from_db_comments` | **W** | WinCC Unified discrete alarms from comments of Bool DB members (also in structs, multi-instances and arrays – an array element has its own comment, otherwise the array comment + index). |
| `tia_hmi_rules_apply` | **W** | Generates or regenerates WinCC Unified HMI from rules (tia_hmi_rules_preview): HMI tags to DB members (Connection + PlcTag), widgets / faceplates with interface bound to tags, labels and values on screens (a missing screen is created). |
| `tia_hmi_rules_preview` |  | Rules for generating HMI from the PLC program (SiVArc replacement for WinCC Unified), read-only: rule = "instance of FB type X → widget / faceplate on screen Z (grid position), interface to HMI tags, HMI tags to a DB member". |
| `tia_hmi_tags_from_db` | **W** | HMI tags for all members of a data block in one step, WinCC Unified and Comfort/Advanced. |
| `tia_modules` |  | Device module sets for the order generator (module = FB type from a library + signals, parameters, feature bits, HMI). |
| `tia_order_plan` |  | Prepares ONE PLAN for approval from the order (nothing is written until the user approves): with_hw=True creates the HW from the proposal (CPU, ET 200SP, modules – order numbers checked in the TIA catalog), then I/O PLC tags, (library_sc… |
| `tia_order_preview` |  | Order generator preview (read-only): from the order (order_path = XLSX from tia_order_template, or order = {project, areas, devices: [{tag, module, desc, area, station, signals: {role: address \| auto \| tag}, params}], io}) shows the prop… |
| `tia_order_template` |  | Order input template (XLSX) for the generator: sheets Projekt, Celky (process units A10, A20…), Zařízení (tag, module, description, unit, signals role=address or auto, parameters), IO (optional I/O list), Moduly (modules of the set and t… |
| `tia_saf` |  | Siemens Automation Framework (AF, V2.2 and V3.0): checks a project against it and builds a skeleton. |

## Scheduled project backup (1)

Archive of the open project at an interval, rotation of the last N archives and backup history in the project.

| Tool | | Description |
|---|---|---|
| `tia_backup_schedule` |  | Scheduled backup of the open project: at an interval an .zapNN archive to target_dir (outside the project folder), rotation – the last keep archives of this schedule remain (other files are never deleted), a record in target_dir/backup_h… |

## Online CPU service, PRONETA and SAT (4)

CPU Web API: overview, syslog, memory card, I&M, backup and restore (restore only via an approved plan), online F-signature versus the project, network scan with PRONETA Professional and the SAT SDK.

| Tool | | Description |
|---|---|---|
| `tia_cpu_service` |  | Service of a real S7-1500 / ET 200SP / S7-1200 G2 CPU via the CPU web server (Web API) – changes nothing in the CPU. |
| `tia_cpu_service_write` | **W** | Service INTERVENTION in a real CPU via the Web API – only as a step of an APPROVED plan (or by a human from the web GUI). |
| `tia_proneta` |  | SIEMENS PRONETA Professional (ALM licence) without GUI: action status (installation, output folder, latest scans) \| scan (starts a network scan via the API service and converts the XML result into stations; output_folder = where PRONETA… |
| `tia_sat` | **W** | SIMATIC Automation Tool via the SAT SDK (.NET API, separate licence; SAT V5 has no command line). |

## Safety, security and code deadlocks (3)

Cause & effect matrix extracted from the F-program, compared with the specified matrix and tested in PLCSIM, a map of open services and encryption of the PLCs with IEC 62443 recommendations, and detection of deadlocks in sequences, handshakes, interlocks and mutexes.

| Tool | | Description |
|---|---|---|
| `tia_deadlock_review` |  | Deadlock analysis of the PLC program (read-only, static): CASE state machines in SCL (also LAD/FBD converted to SCL) and GRAPH sequences – state without an exit (SM_TRAP, GRAPH_DEAD_END), unreachable state, transition to a non-existing s… |
| `tia_safety_ce_extract` |  | Safety: cause & effect (C&E) matrix EXTRACTED from the F-program (the opposite direction to tia_safety_ce_generate). |
| `tia_security_service_map` |  | Map of open services and encryption of the PLCs from the project (read-only) with recommendations according to IEC 62443-3-3: for every PLC the services (S7/TIA/HMI 102, PUT/GET, web server HTTP/HTTPS and Web API, OPC UA server with poli… |

## Device wiring and manuals (1)

Siemens manuals of I/O modules, PLCs and drives downloaded to this PC after you agree to the Siemens terms: picture of the wiring page, the diagnostics table row, cause and remedy of a drive fault, hints for the program. Nothing is bundled or uploaded.

| Tool | | Description |
|---|---|---|
| `tia_device_docs` |  | Wiring knowledge base – Siemens data sheets and manuals (I/O modules, CPUs, IMs, drives) downloaded DIRECTLY TO THIS PC for own use (the Siemens terms do not allow redistributing them; TIA-MCP only contains links). |

## Data, formats and exchange (7)

XML vs SIMATIC SD measurement, hardware lifecycle (Siemens Product Information API), S7-1200 G1 → G2 migration, checking and fixing AML from the TIA Selection Tool, EPLAN in both directions, an OPC UA companion specification wizard and MTP (VDI/VDE/NAMUR 2658) for PCS neo.

| Tool | | Description |
|---|---|---|
| `tia_eplan_exchange` |  | EPLAN ↔ TIA in both directions. action = design_aml (design from tia_architecture_propose out_json → AML for EPLAN 'PLC → Import data', TIA AutomationML format; devices, modules, IPs, signals as tags) \| io_channels (I/O channels of PLC d… |
| `tia_format_benchmark` |  | Measures which program read format is cheaper for AI: SimaticML (XML) vs SIMATIC SD (.s7dcl + .s7res, TIA V20+) and the tia_read_block_scl output – bytes, tokens (tiktoken, otherwise an estimate) and export time per block, totals and a r… |
| `tia_hw_lifecycle` |  | Hardware lifecycle audit: for each order number (MLFB) of the project (or mlfbs) the Siemens phase (PM300 delivery release, PM400 phase-out announcement, PM410 product cancellation, PM490 discontinued), availability level 1–6, successor… |
| `tia_mtp` |  | Module Type Package (MTP, VDI/VDE/NAMUR 2658) for PCS neo and other process orchestration layers; does not change the project. |
| `tia_opcua_companion` |  | OPC UA companion specification wizard (NodeSet2 XML, e.g. OPC 40001 Machinery, PackML). |
| `tia_s7_1200_g2_check` |  | Assesses the S7-1200 G1 → G2 migration (G1 phase-out, PM400 11/2026): for each S7-1200 G1 PLC the G2 CPU successor and SM / SB / CM replacements per the Siemens Migration overview, what G2 does not offer yet (PROFIBUS, CAN, IO-Link, ener… |
| `tia_tst_check` |  | Checks and fixes an AML from the TIA Selection Tool (Export → TIA Portal / ECAD) before importing it into TIA: duplicate device names (→ _2), missing / duplicate IP addresses (→ next free one from subnet, from .10), missing firmware (fro… |

## PROFINET network and I/O reserves (6)

Scanning the real network without PRONETA (DCP, SNMP, LLDP), comparison with the project and a change plan, generator of IPs, names and wiring, card occupancy and I/O reserves, card wiring from their settings checked against the scan and diagnostics, topology drawing with addresses and tags (SVG, PDF, PNG, interactive HTML).

| Tool | | Description |
|---|---|---|
| `tia_io_reserve` |  | I/O card occupancy and reserves (read-only): modules of the PLC and of the IO stations in its IO systems (third-party GSD too; io_devices = own selection, without device_name all PLCs), DI/DQ/AI/AQ channels (F- separately) from the addre… |
| `tia_io_wiring` |  | Wiring of all I/O and communication cards derived from the project settings (read-only): for each card and channel the station, slot, address, tag, comment and settings – AI/AQ measurement type and range, 2-/3-/4-wire, diagnostics; F-DI/… |
| `tia_pn_compare` |  | Compares the real network (scan from tia_pn_scan, scan_path = file or 'last') with the open project, read-only. |
| `tia_pn_diagram` |  | Drawing of the PROFINET network and hardware configuration from the project (read-only): a card for every station (third-party GSD too) with IP, mask, PROFINET name, article number/FW, IO system and ports, port ↔ port links; below it the… |
| `tia_pn_generate` |  | Network plan generator by rules (does not change the project): IP addresses from ip_start in ip_step steps (controller_ip separately, reserve_ips are skipped, mask), PROFINET names from name_pattern ('{device}', 'line1-{nn}', '{io_system… |
| `tia_pn_scan` |  | Scans the REAL PROFINET network without PRONETA (read-only, writes nothing to devices). |

## SIMIT simulation (7)

Virtual commissioning with SIMIT: simulation control and snapshots via the Remote Control Interface, model signals via OPC UA and SIMIT + PLCSIM scenarios with a protocol.

| Tool | | Description |
|---|---|---|
| `tia_simit_control` | **W** | Controls the SIMIT simulation via the Remote Control Interface. |
| `tia_simit_scenario` | **W** | Virtual commissioning scenario: SIMIT (plant model) + PLCSIM Advanced (PLC). |
| `tia_simit_scenario_template` |  | Saves an example SIMIT scenario (JSON, filling a tank: snapshot, init, run, command from the PLC, level checks) for editing. |
| `tia_simit_signals` |  | SIMIT signals via the SIMIT OPC UA server (OPC UA server coupling in the SIMIT project; url = opc.tcp://… is remembered). |
| `tia_simit_snapshot` | **W** | Snapshots (initial states) and backtracks of the SIMIT simulation. |
| `tia_simit_status` |  | SIMIT (plant simulation for virtual commissioning): is the Remote Control Interface installed (Siemens.Simit.CS.CSAPI in the GAC), service address (registry / TIA_MCP_SIMIT_URI / uri), and with connect=True the simulation state (NoSimula… |
| `tia_simit_write` | **W** | Writes SIMIT signal values via OPC UA ({"T1.Inflow": 12.5, "ns=2;s=…": true}); type from the signal's current value. |

## SIMATIC AX module (23)

Separate MCP server `ax_server.py` for SIMATIC AX Logic Control Engineering, using `apax` instead of TIA Openness.

| Tool | | Description |
|---|---|---|
| `ax_status` |  | AX on this PC: apax and its version, whether PLC access is enabled, write mode, TIA Portal installation for library export. |
| `ax_doctor` |  | `apax doctor`: registry login, licence, environment and project check. |
| `ax_project_info` |  | Project overview: apax.yml (name, type, SDK, targets, dependencies), make.yml, scripts sorted by impact. |
| `ax_outline` |  | Structure of a .st file: namespaces, USING, POUs with variables and methods. |
| `ax_read_source` |  | Reads a .st file (or apax.yml, make.yml, hwc/*.yml) from the project with line numbers. |
| `ax_create_project` | **W** | Creates an AX project (`apax create`): app, library or hardware app. |
| `ax_install` |  | `apax install`: downloads dependencies (immutable = exactly per apax-lock.json, as in CI). |
| `ax_add_dependency` | **W** | Adds or changes a dependency in apax.yml (comments kept) and runs `apax install`. |
| `ax_build` |  | Builds the project (`apax make` or `apax build`); compiler errors and warnings with file, line and source line. |
| `ax_test` |  | Runs AxUnit tests on the PC (`apax test`): summary, failed tests with expected and actual value, code coverage. |
| `ax_hw_compile` |  | Compiles the hardware configuration (hwc → hwbin, system constants). |
| `ax_run_script` | **W** | Runs a script from apax.yml; scripts that touch a PLC need the same confirmation as `ax_plc_load`. |
| `ax_plc_info` |  | PLC information (read only): type, firmware, state, operating mode. |
| `ax_plc_compare` |  | Compares the program in the PLC with the project (read only). |
| `ax_plc_load` | **W** | Loads the compiled program to the PLC: enabled by the PC administrator, preview with a one-time token, PLC IP typed again. |
| `ax_plc_set_mode` | **W** | Switches the PLC to RUN or STOP, with the same safeguards as `ax_plc_load`. |
| `ax_generate_st` |  | Generates Structured Text: FUNCTION_BLOCK, FUNCTION, CLASS, PROGRAM, INTERFACE, STRUCT, ENUM, CONFIGURATION. |
| `ax_generate_tests` |  | Generates an AxUnit test class from the interface of an FB, FUNCTION or CLASS. |
| `ax_write_source` | **W** | Writes a .st file into the project after a structure check; the old file is backed up. |
| `ax_convert_from_tia` |  | Converts SCL, .udt, .db or SIMATIC SD sources from TIA Portal to AX Structured Text, with a list of changes and warnings. |
| `ax_review` |  | Reviews .st files with the TIA MCP SCL rules and AxUnit rules. |
| `ax_export_to_tia` | **W** | Exports an AX library to a TIA Portal global library (`apax ax2tia` + Library Importer). |
| `ax_motion` | **W** | Technology objects (Motion Control) in AX: info (Motion Control packages and MC_* / TO_* usage in the sources), add (adds the motion control library matching the CPU firmware) and scaffold (axis FB for speed or positioning control with an AxUnit test). |

## WinCC V8 module, preview (14)

Separate MCP server `wincc_server.py` on top of the WinCC V8 REST API (Connectivity Pack). Not yet tested against a live WinCC V8.2.

| Tool | | Description |
|---|---|---|
| `wincc_status` |  | Connection to WinCC V8: settings (no passwords), REST service availability, number of connections and tags. |
| `wincc_probe` |  | WinCC installation on this PC: version, folder, installed parts. |
| `wincc_tag_config` |  | Tag configuration (read through REST). |
| `wincc_logging_config` |  | Tag Logging configuration (archives of process values). |
| `wincc_alarm_config` |  | Alarm Logging configuration. |
| `wincc_read_values` |  | Current runtime values of tags (value, quality, timestamp). |
| `wincc_write_values` | **W** | Writes tag values into the running process; off until the PC administrator enables it. |
| `wincc_archive_values` |  | Archived values of tags from one archive in a time range. |
| `wincc_alarms` |  | Runtime alarms: current, short-term, long-term, hit list, lock list, hide list. |
| `wincc_snapshot` |  | Saves the WinCC configuration (tags, logging, alarms) as JSON files for git, comparison and analysis. |
| `wincc_snapshot_diff` |  | Difference between two configuration snapshots: what was added, removed and changed. |
| `wincc_alarm_review` |  | Checks alarms: missing or duplicate texts, missing classes, unused classes, limits on missing tags. |
| `wincc_tag_review` |  | Checks tags: problematic names, duplicate PLC addresses, unused connections, references to missing tags. |
| `wincc_vs_plc` |  | Compares WinCC tags with the PLC tags in TIA Portal: symbols or addresses missing in the PLC and the other way round. |

## STEP 7 V5.x module, preview (27)

Separate MCP server `step7_server.py` on top of the Command Interface of an installed STEP 7 V5.x. Tested with V5.7 SP2 on trial projects; V5.5, V5.6 and the tools that access the CPU are not tested yet.

| Tool | | Description |
|---|---|---|
| `step7_status` |  | Connection to STEP 7 V5.x: installation, running SIMATIC Manager, write mode and allowed access to the CPU. |
| `step7_probe` |  | Saves a description of the installed STEP 7 interface and says which tools will not work on this version. Changes nothing. |
| `step7_projects` |  | Projects known to SIMATIC Manager (name, path, comment). |
| `step7_project_tree` |  | Stations, S7 programs, their CPUs and the number of blocks and sources. |
| `step7_blocks` |  | Blocks of a program with their properties and symbols; `online=True` reads them from the CPU. |
| `step7_read_block` |  | Source of a block (STL) from the project, optionally with a conversion to SCL for TIA Portal. LAD and FBD blocks are returned as STL. |
| `step7_symbols` |  | Symbol table of the program. |
| `step7_sources` |  | Files in the Sources folder and their text. |
| `step7_export_program` |  | Saves a program to a folder: every block as .awl, symbols and sources. The analysis tools work on this folder without STEP 7. |
| `step7_export_hw` |  | Exports the hardware configuration of a station (.cfg) with a list of modules, article numbers, firmware and I/O addresses. |
| `step7_where_used` |  | Where a symbol, address or block is used, including overlaps (M 10.3 and MW 10); read, write, call or parameter. |
| `step7_call_structure` |  | Call tree from the OBs, blocks that are never called and called blocks missing in the export. |
| `step7_addresses` |  | Used and free addresses, timers, counters and block numbers; operands without a symbol and unused symbols. |
| `step7_compare` |  | Compares two exported programs by meaning; mnemonics, symbolic or absolute notation and spaces make no difference. |
| `step7_to_tia` |  | Converts an export to sources for TIA Portal (SCL, STL, DBs, UDTs, PLC tags) with a migration report. |
| `step7_online_compare` |  | Compares blocks in the project with blocks in the CPU by checksum, length and time of change. Read-only. |
| `step7_cpu_state` |  | Operating state of the CPU. Read-only. |
| `step7_backup` |  | ZIP of the whole STEP 7 project folder. |
| `step7_create_project` | **W** | Creates a new STEP 7 project, optionally with an S7 program without a station. |
| `step7_import_source` | **W** | Imports an STL source, compiles it to blocks and reads them back for comparison; preview by default. |
| `step7_import_symbols` | **W** | Imports a symbol table; the preview shows new, changed and conflicting symbols. |
| `step7_import_hw` | **W** | Imports a station from an exported hardware configuration (.cfg). |
| `step7_copy_blocks` | **W** | Copies blocks between programs and projects; existing blocks are overwritten only on request, after a backup. |
| `step7_delete_blocks` | **W** | Deletes blocks from the project (not from the CPU) after a backup. |
| `step7_download` | **W** | Downloads chosen blocks to the CPU. Off by default; needs a one-time token and the program name typed again. No F-blocks or system data. |
| `step7_upload` | **W** | Uploads chosen blocks from the CPU to the project after a backup of the overwritten blocks. |
| `step7_cpu_control` | **W** | STOP, cold restart or restart of the CPU, with the same safeguards as the download. Memory reset is not offered. |
