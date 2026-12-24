# MEMORY.md - long term facts for agents. No secrets here, ever.

## Voice
* Direct, plain, specific. Never hedge. Never use em dashes. No emojis in published copy.
* Stories explain complicated things better than bullet points. Concrete objects and numbers over mood words.
* Strong opinions said out loud. Speak in absolutes, cut uncertainty words.

## Strategy (set 2026-12-01)
* Positioning: Legacy Builder. One line: helping executives build their own legacy instead of someone else's.
* Audience: executives and real estate operators who give everything to clients and firms and suspect they are building someone else's legacy.
* Enemy: the slow path that trades your legacy for someone else's. Becomes: an operator who owns their deals, data, health, and name on the legacy.
* Story model: the audience is the hero, Jared is the guide and the on-screen protagonist of the origin story. Hero shots are first-person POV.
* Pillars: self-improvement for executives (lens: nine years inside a law firm), real estate legacy building (lens: co-invest in deals), tech (lens: data and the spreadsheet).
* Origin canon: nine years in a law office, at 40 an 85 year old senior partner walked in with the same suit and the same slump, Jared turned around and drove home. Do not name family members in public drafts.

## CTA ladder (single dial)
EMPIRE_CTA_MODE: soft
* off: no EMPIRE link anywhere.
* soft (default): Mon to Thu Notes and all video carry no link, CTA is reply, save, or forward. Friday Note and the article P.S. may carry ONE soft EMPIRE line, only in real estate legacy or tech pillar weeks. Link form: https://jaredmoss.com/empire?utm_source=substack&utm_medium=note&utm_campaign=legacy-builder
* full: old behavior, https://jaredmoss.com/empire twice per article (mid and end) plus the Friday Note.
Jared flips this dial by editing the line above. Agents and the editor gate read it.

## Brand
* Headlines and wordmark: Protest Guerrilla only. Carter One banned. The Last Shuriken banned for new work.
* Canvas Pure Black #000000, cards Dark Navy #0A0328, accent Electric Purple #7D12FF, body Soft Gray #D0D2D8.
* EMPIRE wordmark: vertical blend #2D0798 to #7C11FD, forward slant skewX(-12) group wrapper. Canonical beta URL https://jaredmoss.com/empire.
* Covers stay flat vector editorial. Brand type is added in layout after generation, never rendered by a generator.

## Visual direction (set 2026-12-01)
* Retired: comic book and Sin City noir illustration, villain roster, faceless grayscale hero, vice-ban LOCK blocks. Archived in archive/2026-12-cinematic-pivot.
* Now: Hollywood-grade photoreal cinematic images and video. Default look is Navy Hour (skill look-bible). Short form accompanies Substack Notes and long form, posted to Substack and Instagram.
* Phase 1: Jared creates every image and video by hand. Agents write prompts, shot lists, Blender briefs, and edit plans only. Log every take in takes/takes.csv.
* Blender is in the pipeline from the outset, local only. Virtual backlot built from Jared's own photos of the Heber City office, Park City, and the Wasatch Back. Law office hallway and glass office sets are removed.
* Face constraint: Seedance via Krea blocks realistic human face uploads, and Gemini refuses real-face transfer (learned 2026-09-22). Skill character-lock holds the tool-by-tool face test. Do not assume any tool accepts Jared's face until takes.csv proves it.
* Model-agnostic generator lessons kept from the noir era: models render gibberish text, so scenes carry zero words, letters, numbers, logos, or captions. Receipts, screens, and signs stay blank or abstract.
* Brand safety props: no cigarettes, vapes, alcohol, drugs, gambling objects in any frame.

## Style anchors (ceo-substack examples)
* Park City spec draft 2026-09-08: hook in socks in glass living room, who wired the money, 5 checks, socks close.
* CEO meaning REV1 2026-09-16: suffering to beautiful state via creativity, Rich yellow envelope beat.
* Eden breakdown: "My Life Fell Apart at 52" (destruction in the first 90 seconds, objects carry emotion, claim to be representative not exceptional).

## Top hooks that worked
* 2026-09-22: 5am garage plus 85 year old partner, CEO as Create Execute Optimize. PUBLISHED https://jaredmoss.substack.com/p/you-cant-build-an-empire-alone-the (saves and replies pending)
* 2026-10-01: 8,500 Visitors Missed the Real Story, Park City spec JV. PUBLISHED https://jaredmoss.substack.com/p/park-city-showcase-spec-home-jv (saves and replies pending)
* 2026-12-24: 85 year old partner plus Year-End Ownership Audit, I Watched an 85 Year Old Partner Walk In. I Drove Home. DRAFT in review PR (saves and replies pending)
* (append one line per published draft: date, hook, saves or replies)

## Pipeline facts
* Public drafts repo: JMO-CEO/ceo-substack. Everything runs through Claude (Claude Code locally, anthropics/claude-code-action in GitHub Actions, secret ANTHROPIC_API_KEY, model claude-sonnet-5-5). Gemini and OpenCode are retired as of 2026-12-01.
* WEEKLY cadence: workflow .github/workflows/weekly-content.yml, manual workflow_dispatch first, then cron 30 8 * * 4 (Thursday about 2:30am Denver) once a manual run is green. Job timeout 60 min. The workflow itself opens the review PR on branch claude/weekly-DATE-RUNID (UNTESTED on Claude).
* The main Claude session is the orchestrator (subagents cannot spawn subagents). Slash commands: /weekly-draft (cloud text lane), /local-visual (local visual lane), /technique-scan, /board-sync. Agents live in .claude/agents, skills in .claude/skills. Blender MCP and the face-photo work stay local.
* Cloud budget law: batch independent calls, max 9 web calls per run (3 per track), never repeat a failing call twice, partial files beat no files.
* Weekly folder drafts/YYYY-MM-DD, cloud lane: research-brief.md, article-draft.md, note-1.md to note-5.md (Mon Slow Path, Tue Walk-in, Wed Turn, Thu Guide, Fri Your Name on It), visual-seed.md, cover.svg, cover.png, dm-pack.md, platform-brief.md, meta.json. Local lane adds shot-list.md, blender-brief.md, prompt-pack.md, edit-plan.md.
* Quality gate law: score research, article, notes, and every prompt 1 to 5. Rewrite anything below 3 once, ship the best, name gaps in meta.json.
* Hard ban: cloud runs never edit .claude, prompts, CLAUDE.md, or workflows (enforced with disallowedTools in the workflow).
* Technique ledger: ledger/technique-ledger.md is written by technique-scout, applied to skills only by a human decision.

## Corrections log
* 2026-12-01: OpenCode and Gemini retired. Everything runs through Claude. Orchestrator agent became slash commands, agents and skills moved from .opencode to .claude, old files in archive/2026-12-opencode-retired.
* 2026-12-01: Cinematic pivot. Comic and noir retired. Buyer type rotation replaced by the Mon to Fri guide arc, buyer types folded into Capture Attention and PIE inside persuasion-coach. Cinematic breakdown folded into reverse-engineer as a mode. Older noir lessons (vice failures, badge rendering, Gemini video refusals) live in archive/2026-12-cinematic-pivot/root/MEMORY.md.
* 2026-09-18: Carter One banned, Protest Guerrilla locked.
* 2026-09-18: Cloud workflow must set git identity (ceo-substack-bot) and persist checkout credentials, or agent commits and PR pushes die with ident unknown and git 128.
* 2026-09-18: PIPELINE LIVE on OpenCode (retired 2026-12-01). Enable Actions read-write plus PR create permission in repo settings or delivery dies. Same applies to the Claude workflow.
