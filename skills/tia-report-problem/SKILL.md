---
name: tia-report-problem
description: "Use when the user wants to report a TIA-MCP bug or problem to the vendor (Benešl Automation) – choosing recorded errors, a preview of the report and sending it with consent."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Reporting a problem to the vendor

1. `tia_error_reports` – the latest recorded errors; pick those that belong to the problem.
2. `tia_report_problem(description=…, error_ids=[…])` without `send_token` – returns a PREVIEW of exactly what will be
   sent (anonymised, without project name and paths).
3. Show the preview to the user and ask whether to send it and to which e-mail the answer should go.
4. Send only after consent (`send_token` from the preview, optionally `contact_email`) and tell the report number.

TIA Portal crash: the tool that reported the error is often not the one that crashed TIA – Openness reports the broken
connection only on the next call. Put the preceding steps (what happened just before the crash) in the description.
