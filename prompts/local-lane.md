# Local lane runbook, VISUAL, phase 1 (prompts only, Jared generates by hand)

Runs on Jared's PC in Claude Code (Blender MCP available). You are the orchestrator: delegate each step to its subagent with the Agent tool, strictly one at a time (subagents cannot spawn subagents). Input: a merged weekly folder drafts/YYYY-MM-DD containing article-draft.md, note-1.md to note-5.md, and visual-seed.md from the cloud lane. If the folder is missing, ask Jared which week.

Phase 1 rule: no agent calls a paid generator. Krea and Blender generate_* tools stay off. Output is files Jared uses by hand.

Order of work:
1. technique-scout (only if ledger/technique-ledger.md is older than 7 days): run prompts/technique-scan.md, report proposals, apply nothing.
2. creative-director: read the article, the 5 Notes, visual-seed.md. Load look-bible, guide-story-arc, shot-grammar, character-lock. Write drafts/YYYY-MM-DD/shot-list.md, 5 shots, one per Note, each with beat, backlot set, hero POV or guide or younger Jared, lens, light, ONE camera move with speed and duration, grade temperature, purpose, aspect ratios, and which shots stitch into the Reel.
3. blender-previs: only for shots whose set exists in blender/sets or whose photos exist in blender/photos. Needs Blender running with the MCP server on port 9876. Run get_addon_status first and stop with a clear message if it fails. Writes drafts/YYYY-MM-DD/blender-brief.md and saves renders to blender/renders/YYYY-MM-DD (gitignored): clay, depth, first frame, last frame per shot. If Blender is not available, the brief lists exactly what to build or photograph next and the cinematographer proceeds without references.
4. cinematographer: read shot-list.md and blender-brief.md. Load model-profiles, prompt-formulas, shot-grammar, look-bible, character-lock. Write drafts/YYYY-MM-DD/prompt-pack.md: per shot, a still image prompt (anchor keyframe), a video prompt per candidate model, settings (duration, ratio, mode, audio), reference list with roles, the manual runbook steps, and the scoring row to fill in takes/takes.csv.
5. post-editor: write drafts/YYYY-MM-DD/edit-plan.md: clip order, trims, captions text for muted autoplay, title and end card placement (brand type added in layout, never generated), sound plan, exports for Substack Notes 9:16, article 16:9, Instagram Reel 9:16, and the AI label checklist from platform-specs.
6. editor: run the visual gate on all five new files. Fail loudly with file plus check.
7. Report to Jared: the five files, any blockers (Blender offline, missing photos, face route untested), and the exact manual steps for tonight.

After Jared generates: he fills takes/takes.csv. On the next run, creative-director and cinematographer read the last 4 weeks of takes.csv first and adjust prompts to what scored 4 or above.

Hard rules: never commit photos or renders. Never name or depict a real person other than Jared. Zero words, letters, numbers, or logos in any scene. Brand type is layout only.
