# Scryer Rust Engine agent instructions

Before starting work, read [docs/WORKING-NOTES.md](docs/WORKING-NOTES.md).
It owns this repository's collaboration workflow, responsibilities, evidence
principles and complete acceptance entry. Read its linked contracts as affected.

Work in the main session by default and leave independent review to the user.
Subagents are disabled. Use them only after the user re-enables the workflow
described in the working notes. Role instructions remain in `.codex/agents/`.
Use full repository acceptance for behavior changes and lightweight checks
for prose and agent workflow settings.

Do not implicitly change plans, restart user services or expand permissions.
Commit and push only within user authorization after the selected path's required
checks pass.
