---
description: Sync BOARD.md and the GitHub Issue to Done after a merged weekly draft.
agent: orchestrator
subtask: true
---

Board sync for $ARGUMENTS (date or PR number).

Steps: verify the 13 cloud content files exist in drafts/$ARGUMENTS and, if the local lane ran, shot-list.md, blender-brief.md, prompt-pack.md, edit-plan.md. Confirm the PR merged. Move the BOARD.md card to Done Published with the PR link. Append one line to MEMORY.md with what worked, including the best scoring takes from takes/takes.csv. Close the matching GitHub Issue. Report files changed plus the PR URL before marking complete.
