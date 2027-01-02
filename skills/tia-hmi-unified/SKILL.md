---
name: tia-hmi-unified
description: "Use for WinCC Unified HMI work – screens, items, dynamization, scripts, faceplates, validation, screenshots and the automatic test in simulation."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# WinCC Unified

* Overview: `tia_hmi_unified_screens_overview`, screen items `tia_hmi_unified_screen_items`, search
  `tia_hmi_unified_find_items`, screen description `tia_describe_hmi_screen`.
* Drawing / changes: `tia_hmi_unified_draw` (many items at once), `tia_hmi_unified_create_item`,
  `tia_hmi_unified_set_properties_bulk`. Dynamization: `tia_hmi_unified_add_tag_dynamization`,
  `tia_hmi_unified_add_color_dynamization`, `tia_hmi_unified_add_dynamization`.
* Tags and connections: `tia_hmi_unified_tags`, `tia_hmi_unified_connect_plc`, `tia_linked_tags`.
* Checks: `tia_hmi_unified_validate`, `tia_hmi_unified_lint`; after changes `tia_compile_device(HMI)`.
* Preview for the user: `tia_hmi_unified_render_svg`; screenshots for the manual `tia_hmi_unified_screenshots`.
* Test in simulation: `tia_hmi_test_plan(hmi_device)` – show the summary and untested items; check the simulation
  (`tia_hmi_runtime_status`, `tia_plcsim_status`) and have the user confirm that the web client belongs to a
  SIMULATION connected to PLCSIM; then `tia_hmi_test_run(confirm_simulation=True, plan_path=…)` and follow
  `tia_job_status`. A NotSimulation refusal means a runtime at the machine – explain it. Finally the verdict, errors
  and the protocol path.
* Appearance against a reference: once the user confirms that the screens look right in the simulation,
  `save_references=True`; later runs compare them and the protocol shows the difference with a slider. Overwrite a
  reference only with consent (`screens` = only the changed ones). Without a simulation:
  `tia_snapshot_diff(…, save_to='….html')` shows the screen before the write and now.

Note: large drawings take time – go screen by screen. When a tool returns `TiaDisconnected`, TIA crashed: do not
call it again, wait until the user opens the project (the server reconnects by itself).
