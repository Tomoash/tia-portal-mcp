---
name: tia-unit-test
description: "Use when the user wants to test an FB or FC – test cases from the code, generating the test block and running it in PLCSIM Advanced."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Unit test of a block

1. Read the block: `tia_read_block_scl(device_name, block_name)` and `tia_block_interface`.
2. Propose test cases (normal states, limits, faulty inputs) as a table inputs → expected outputs; timing via `cycles`.
   Show them to the user.
3. After consent `tia_unit_test_generate(device_name, block_name, cases=[{name, inputs, expect}])` – creates the FB
   "UT_<block>" and the OB "UT_Runner".
4. With PLCSIM Advanced: `tia_plcsim_status`, then `tia_unit_test_run(device_name, block_name)`. Evaluate the results;
   on a failure propose the cause in the code, but fix nothing without consent.

Test blocks do not belong in production – remind the user to delete them before handover.
