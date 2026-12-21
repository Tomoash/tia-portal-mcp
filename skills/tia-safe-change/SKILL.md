---
name: tia-safe-change
description: "Use when the user wants to change a PLC program (new block, logic change, tags) – a plan with approval, snapshots, compile and review."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Safe change of a PLC program

1. Get the context: `tia_get_status`, `tia_get_conventions`, affected blocks `tia_read_block_scl`,
   `tia_block_interface`, who calls them `tia_get_cross_references` / `tia_where_used`;
   who writes a structure member even when the whole structure is passed, `tia_where_used(symbol, deep=True)`.
2. Propose the change as text (SCL / tag list) and show it to the user. Check SCL with `tia_check_scl_instructions`
   and `tia_lint_block`.
3. Several steps at once: `tia_plan_create` → `tia_plan_request_approval` (the user approves the plan in the client;
   if the client cannot do that, show the plan and call `tia_plan_approve` after explicit consent) →
   `tia_plan_execute`. Single step: `tia_write_block_source` / `tia_create_scl_block` / `tia_create_plc_tags`.
4. Compile: `tia_compile_block` (or `tia_compile_device`), fix the errors and compile again.
5. Verify: `tia_review_block`, optionally `tia_unit_test_generate` + `tia_unit_test_run` in PLCSIM Advanced.
6. Summarise: what changed, the `snapshot_id` for rollback (`tia_restore_snapshot`), what the user should test. If the interface of a
   DB or FB changes, warn about the loss of values on download and offer the workflow `nahrani_bez_ztraty`
   (`tia_workflow_start`).
7. Repository with an export: `tia_git_commit(repo_dir, "…")` and `tia_change_report` for the review.

Do not edit safety (F-blocks) without an explicit instruction; after a change always run `tia_safety_review` and point
out the new F-signature.
