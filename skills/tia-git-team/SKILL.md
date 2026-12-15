---
name: tia-git-team
description: "Use when the user wants to version a TIA project in git, connect it to GitHub/GitLab/Azure DevOps, run automatic checks, review changes or release a version."
---
<!-- tia-mcp-playbook: generated from playbooks/ in TIA-MCP, manual edits are overwritten on update -->

# Git, CI and teamwork

Setup (once): `tia_git_setup(repo_dir, remote_url=…)` – preview first, show it, then `confirm=True`. A URL with a token
is refused; sign-in is handled by Git Credential Manager or an SSH key. Then `tia_git_commit(repo_dir, "Initial export")`
and `tia_git(repo_dir, action="push", set_upstream=True)` (preview → `confirm=True`).

Regular change:
1. `tia_git(action="branch_create", name="feature/…")` and `tia_git(action="checkout", name=…)`.
2. Change the project (skill tia-safe-change), then `tia_git_commit(repo_dir, "…")`.
3. `tia_change_report(repo_dir, from_ref="main")` – readable overview of the changes for the review.
4. `tia_ci_run(repo_dir)` → `tia_job_status(job_id, wait_s=60)` → `tia_ci_runs(repo_dir)`; explain failed checks and
   propose a fix.
5. `tia_git(action="push", confirm=True)`; the pull / merge request link is in `review_url` from `tia_ci_runs`.

Release: `tia_release(repo_dir, part="minor", message=…)` – preview (version, commits, checks), after consent
`confirm=True` (archive, RELEASE.md, tag). Pushing the tag is a separate step for the user.

Never: force push, history rewriting, push without preview and consent. Merge conflicts are not resolved by the
tool – list them. Runner with TIA Portal: docs/TEAM_GIT_WORKFLOW.md in the TIA-MCP installation.
