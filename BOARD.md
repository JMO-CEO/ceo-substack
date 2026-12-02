# BOARD.md - weekly content kanban for JMO-CEO/ceo-substack

Read To Do Today before starting any work. Move the card when done.

## Backlog
- [ ] Blender: open Blender, start the MCP server (port 9876), run get_addon_status, record version (5.3 or newer needed for Gaussian splats)
- [ ] Photo intake: Heber City office, Park City, Wasatch Back valley road, ridge vista, gym (spec in blender/README.md)
- [ ] Face-route test: run the character-lock test matrix, log results in takes/takes.csv
- [ ] Model bake-off: 3 test shots across 3 to 4 models, scored with video-qa-rubric
- [ ] Decide Tuesday Walk-in setting now that the law office set is removed (default: Drive Home)
- [ ] Test the Claude workflow: add ANTHROPIC_API_KEY secret, run weekly-content by hand, review the PR, then uncomment the cron
- [ ] Disable or replace the old live daily-content workflow on JMO-CEO/ceo-substack when pushing (it still runs OpenCode and Gemini there)
- [ ] Update README-PUSH.md and re-push the repo to JMO-CEO/ceo-substack
- [ ] Decide fate of stale root-level .opencode, opencode.json, AGENT.md, AGENTS.md in JV OS (propose archive, Jared decides, never delete client_secret files)
- [ ] Offer angle from top post (offer-playbook, weekly)
- [ ] Auto post approved Notes (only after manual rhythm proven, build nothing yet)
- [ ] Beta onboarding pipeline checks (separate track, not weekly content)

## To Do Today
- Review the Claude-native system: CLAUDE.md, .claude/agents, prompts/orchestrate.md, prompts/local-lane.md
- Confirm EMPIRE_CTA_MODE in MEMORY.md (default soft)

## Doing in Actions
- Weekly Content: new Claude workflow written 2026-12-01, cron commented out until a manual run is green, not yet pushed

## In Review PR
- 2026-12-02 Weekly draft (pillar self-improvement, week 49), branch claude/weekly-2026-12-02. Open items: [JARED:] placeholder in article, verify Mayo figures, re-render cover.png locally with Protest Guerrilla, fill DM post lines.

## Done Published
- 2026-12-01 Agentic OS rebuild for Legacy Builder cinematic pivot: 11 agents, 14 skills, 4 commands, 3 runbooks, technique ledger, takes log. Noir and comic assets archived, not deleted.
- 2026-12-01 Migrated OpenCode to Claude: .claude/agents (11), .claude/skills (17), .claude/commands (4), CLAUDE.md, claude-code-action workflow. Old files in archive/2026-12-opencode-retired.
- 2026-10-01 Park City Showcase spec: 8,500 Visitors Missed the Real Story. https://jaredmoss.substack.com/p/park-city-showcase-spec-home-jv
- 2026-09-22 CEO article live: You Can't Build an Empire Alone, The Real Meaning of CEO. https://jaredmoss.substack.com/p/you-cant-build-an-empire-alone-the
- 2026-09-18 Pipeline build v1.

Scoreboard: seats this week 0, drafts shipped this week 0, revenue this week $0. Founding 100 target equals roughly $250,000 to $400,000 ARR mix.
