# Skill Maintenance

Read this before locating or validating skill installations or repairing personal skills under Global Skill Repairs in
`~/.agents/AGENTS.md`. Also read it first when an `ai-*` CLI is missing.

## Tooling

The `ai-commit`, `ai-coord`, `ai-handoff`, `ai-notify`, and `ai-skillet` CLIs that the global instructions and skills
use live in `~/projects/agent-skills/toolkit/`. Run `just toolkit::install-cli` there to install or refresh them in
`~/.local/bin/`.

To find where skills are installed, duplicated, or referenced, run `ai-skillet map` instead of manually scanning `~`. To
validate skill metadata, run `ai-skillet doctor --root <dir>`. Read each command's `--help` first. It documents scan
defaults and exclusions, when to pass `--root` or `--portfolio-root`, the `--fix-safe` boundary, and exit codes.

## Version Checks

If the installed CLI is newer than the skill's baseline or the baseline is missing, check each affected CLI
independently.

- Review the relevant official changes. Verify the features the skill uses with local help, schemas, fixtures, or tests.
- Repair affected instructions, helpers, and tests. Record the verified version and features even when behavior is
  unchanged. Keep minimum requirements separate. Never lower a baseline or advance it on incomplete evidence.
- Check only the affected skill. Do not start recursive reviews or scan the catalog.

## Repair Procedure

The publish workflow installs personal skills in `~/.agents/skills` and symlinks `~/.claude/skills/<name>` to those
installs. Edit only `~/projects/agent-skills`. Publishing overwrites installed copies.

- Verify the issue against current evidence and the catalog source. One verified occurrence is enough. Distinguish skill
  defects from transient failures and project-specific conventions. Keep corrections reusable and based on the observed
  need. If the source already contains the correction, refresh the installation through the publish workflow.
- Read the source repository's instructions and follow the Continuous Maintenance lifecycle in `~/.agents/AGENTS.md`. A
  blocked main task does not prevent independent skill repairs.
- Update the owning instructions, references, or helpers in the source catalog. Then validate, commit, push, and publish
  them to the skill's declared installations. Use the corrected source guidance for the rest of the session.
- A local workaround does not complete the work. A skill's fixed-scope workflow or recommendation-only ending does not
  cancel this authorization. Finish that workflow, then make the repair as separate maintenance.
- Preserve the skill's purpose and existing approval boundaries. Keep improvements tied to actual use. Do not turn
  routine maintenance into a catalog audit or speculative feature work.
