---
description: Run the weekly cloud text lane for the dated folder.
agent: orchestrator
subtask: true
---

Run the weekly text lane via @orchestrator for date $ARGUMENTS (default today). Follow prompts/orchestrate.md inline. Output the 13 content files plus meta.json in drafts/$ARGUMENTS. Move the BOARD.md card to In Review PR when the PR is open. Never direct push to main.
