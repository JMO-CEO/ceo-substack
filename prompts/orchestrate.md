# Cloud text lane runbook, WEEKLY (GitHub Action or any Claude Code session, you are the orchestrator)

You orchestrate. Delegate each phase to its subagent with the Agent tool, one at a time, and merge results into drafts/YYYY-MM-DD. Subagents cannot spawn subagents. Read CLAUDE.md, MEMORY.md, BOARD.md To Do Today first.

Hard ban: never edit .claude, prompts, CLAUDE.md, or .github/workflows. Improvement ideas go in platform-brief.md as recommendations only.
Hard ban: never write image or video generator prompts. The local lane owns those. You write visual-seed.md only.

Delegation map:
- research: researcher returns cited bullets, you write research-brief.md
- ideate: ideator
- article: article-writer (writes article-draft.md)
- notes: notes-writer (writes note-1.md to note-5.md)
- cover: post-editor (cover.svg, cover.png)
- outreach: collab-writer returns drafts, you write dm-pack.md
- gate: editor, then you write meta.json
Batch independent reads and writes. Never repeat the same failing call twice.

Setup, no web:
1. Read MEMORY.md for EMPIRE_CTA_MODE (off, soft, full). Default soft.
2. If inputs/weekly-guide.md exists, read it: it names the pillar, the validated angles, and the Capture Attention levers for the week. If absent, run `date +%V` and pick the pillar: week mod 3 equals 1 self-improvement for executives, 2 real estate legacy building, 0 tech.
3. Read .claude/skills/legacy-builder-voice/SKILL.md and .claude/skills/guide-story-arc/SKILL.md.

Phases, in order, each delegated per the map above (visual seed and gate-meta you do yourself):
1. Research, 3 light tracks, 3 searches each max. (a) Pillar track: fresh facts for the week's pillar, with numbers and dates. (b) Proof track: Utah real estate or joint venture items when the pillar is real estate legacy or tech, otherwise executive career and health data. (c) Substack track: top posts this week in the niche with titles plus authors. Write drafts/YYYY-MM-DD/research-brief.md, one cited line per item, UNVERIFIED flagged. The article must use at least one item per track.
2. Ideate: load persuasion-coach. Run PIE (Problem, Importance, Experience) on the week's idea. Output 3 titles under 70 chars, subtitle under 140, hook for the first 2 lines, outline that follows the guide arc (slow path, walk-in, turn, guide framework, your name on it), the primary buyer type lens, and one real number or place.
3. Article: load persuasion-coach then humanize-writing. 1000 to 1600 words plus metadata block to drafts/YYYY-MM-DD/article-draft.md. Hook in first 3 lines. CTA per EMPIRE_CTA_MODE: off means no EMPIRE link, soft means one P.S. line only in real estate or tech pillar weeks, full means twice. Otherwise the CTA is subscribe or reply. No hedging, no em dashes, no emojis.
4. Notes: load persuasion-coach Note template. Write 5 SEPARATE files note-1.md to note-5.md mapped Mon Slow Path, Tue Walk-in, Wed Turn, Thu Guide, Fri Your Name on It from guide-story-arc. Each Note names one post structure from the Post Structures list and 2 to 3 Capture Attention levers, tags a primary buyer type, and carries the 4 line shape (hook, insight, transformation, micro ask). Under 400 characters ideal, max 600. No link Mon to Thu. Friday link per EMPIRE_CTA_MODE. Header of each file names day, arc beat, pillar, buyer type tag.
5. Visual seed: load guide-story-arc. Write drafts/YYYY-MM-DD/visual-seed.md, text only, under 250 words: one visual metaphor for the article, then 5 one-line beat seeds (one per Note) each tagged hero POV, guide Jared, or younger Jared, plus the emotional temperature (cool, turning, warm, golden). Name the backlot set each beat wants from guide-story-arc (Heber office, Park City, valley road, ridge vista, gym). No prompts, no camera specs.
6. Cover: load substack-visual. Copy assets/cover-template.svg to drafts/YYYY-MM-DD/cover.svg with the week hook, render cover.png with python3 scripts/render-cover.py. Cover is flat vector editorial.
7. Outreach: dm-pack.md, 3 to 5 collaboration DM drafts per prompts/outreach.md. Drafts only, never sent.
8. Platform: platform-brief.md per prompts/platform.md. Recommendations only. Include anything new on Substack video, Notes video, or Instagram AI labeling.
9. Gate plus meta: verify the 13 content files exist and are non-empty. Article 1000 plus words. Titles fit. 5 Notes match the arc order, each with transformation payoff, structure name, levers. CTA matches EMPIRE_CTA_MODE exactly. Scan every file for em dashes, emojis, hedges. Score research, article, and each Note 1 to 5, rewrite anything below 3 once, ship the best, name gaps in meta.json. Write drafts/YYYY-MM-DD/meta.json with date, ISO week, pillar, cta_mode, note to day to beat map, primary buyer type per note, model id (the model you are running as), word counts, source URLs, scores, status review-ready. Move the BOARD.md card to In Review PR. Append one line to MEMORY.md top hooks.

If any phase cannot complete, write what exists and report the exact stop point. Partial files beat no files.
