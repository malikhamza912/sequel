# Release notes

## Manual knowledge transfer workflow

This release updates Sequel's handoff workflow to produce a complete, copy-ready knowledge transfer that the user can paste into a new chat manually.

### Changed

- Reworked the Sequel skill to capture conversation and project context from the original goal through the exact current state.
- Added explicit next-agent instructions so the receiving chat can understand the work, confirm its understanding, and continue from the next concrete step.
- Set the required final paragraph for each transfer.
- Removed automatic new-chat creation from the workflow.
- Updated the README to describe the manual copy-and-paste flow.

### Upgrade

Users with an existing Sequel clone can pull the latest repository changes from their installed skill directory. A fresh clone is not required. Start a new agent session if the updated skill is not available in the current session.

The Ivy-specific skill is private and gitignored; it is not part of this public release.
