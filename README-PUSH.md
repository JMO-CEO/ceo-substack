# Push ceo-substack-scaffold to JMO-CEO/ceo-substack (beginner steps)

This folder is the full contents of the public repo. The private JV OS repo stays private.

## 1. Create the public repo
1. Go to github.com, log in as JMO-CEO.
2. New repository, name `ceo-substack`, Public, no README (this folder has the files).
3. Copy the repo URL, it looks like https://github.com/JMO-CEO/ceo-substack.git

## 2. Push these files
1. On your PC, open a terminal in the `ceo-substack-scaffold` folder.
2. Run: git init -b main
3. Run: git add .
4. Run: git commit -m "legacy builder content OS on Claude"
5. Run: git remote add origin https://github.com/JMO-CEO/ceo-substack.git
6. Run: git push -u origin main

## 3. Add the Anthropic secret
1. On github.com, open JMO-CEO/ceo-substack, Settings, Secrets and variables, Actions.
2. New repository secret, name `ANTHROPIC_API_KEY`, value is an Anthropic API key labeled jv-os-content-cloud.
3. Save. Never paste the key in any file or chat.

## 4. Test before scheduling
1. Open the Actions tab, pick Weekly Content, press Run workflow. Also set Settings, Actions, General, Workflow permissions to read and write and allow Actions to create pull requests.
2. Wait for green check, then open the Pull requests tab and review the 13 files in drafts/YYYY-MM-DD.
3. After one green manual run, uncomment the cron line in weekly-content.yml (Thursday about 2:30am Denver).
4. If the repo still has the old daily-content.yml from the OpenCode era, delete it on GitHub so it stops running.

## What lives here
- .github/workflows/weekly-content.yml: the Claude runner, PC off safe.
- CLAUDE.md plus .claude/agents, commands, skills: the whole team, canonical in this folder.
- prompts: short entry prompts plus orchestrate.md, the runbook the Action follows.
- assets/cover-template.svg plus scripts/render-cover.py: zero spend visual builder.
- Substack/examples: the 2 style anchors only. No client docs ever go here.
