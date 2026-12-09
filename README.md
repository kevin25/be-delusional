# Be Delusional v2 for Claude Code

This package includes the unified skill and the complete six specialized prompts, master framework and original screenshot transcription in `be-delusional/references/`.

## Install on macOS/Linux

Extract the ZIP, open Terminal in the extracted directory, then run:

```bash
mkdir -p ~/.claude/skills
# Back up an existing version before replacing its files.
if [ -d ~/.claude/skills/be-delusional ]; then
  cp -R ~/.claude/skills/be-delusional ~/.claude/skills/be-delusional-backup-$(date +%Y%m%d-%H%M%S)
fi
cp -R be-delusional ~/.claude/skills/
```

For project-only installation, copy the folder into `.claude/skills/` in the project instead. Keep the references directory alongside SKILL.md. Restart Claude Code if the skill is not visible. Check that `/be-delusional` appears in the command list.

## Usage

```text
/be-delusional plan make checkout faster
/be-delusional execute reduce memory allocations
/be-delusional full
/be-delusional full focus on the Rust backend
/be-delusional optimize this application
```

The last example defaults to plan mode. Full runs all six modules; execute is scoped; plan never edits code. All modes honor permissions and approval boundaries. Start with plan for high-risk repositories.

The package is an expanded adaptation of the screenshot ideas, not the original third-party skill. It has not been runtime-tested in Claude Code or benchmarked against your repositories. Targets are ambitions, not guarantees.
