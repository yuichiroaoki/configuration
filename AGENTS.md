# Working with this repository

This is a public collection of personal configuration snapshots. Editing the repository does not authorize changes to the live machine.

## Machine setup

1. Confirm the target profile from the request or ask if unclear. Check the actual OS release, architecture, desktop session and installed tools. Read the root and device READMEs.
2. Compare the selected files with the live configuration, including symlinks, hardcoded paths and installer-managed sections. Avoid displaying secrets. Separate missing dependencies from optional tools.
3. Consult current upstream installation instructions for the detected system. Prefer stable releases compatible with the user's projects. Avoid duplicate installations and obsolete version pins.
4. Explain planned changes. Obtain approval before destructive changes, replacing live files or granting extra privileges. Back up affected files outside the checkout before installers run and record how to restore them.
5. Validate Bash and Zsh syntax, then test fresh interactive shells, editor plugins and tmux navigation where available. Report changes, backup locations, failures and anything untested.

## Updating snapshots

Keep device shell files separate and shared editor and tmux files at the root. Preserve unrelated edits. Review changes for secrets and private data before staging. Update the relevant notes when a preference or dependency changes.
