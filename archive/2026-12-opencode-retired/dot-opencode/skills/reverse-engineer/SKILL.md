---
name: reverse-engineer
description: >
  Reverse engineer any writing sample, post, video transcript, or social link into a structural breakdown. Two modes: text (packaging, beats, retention moves, reusable outline) and cinematic (shot-by-shot lens, camera, light, grade, sound, edit rhythm, plus a model-ready prompt skeleton). Local fork of the plugin skill, extended with cinematic mode.
license: MIT
compatibility: opencode
---

# Reverse engineer (text and cinematic modes)

Forked 2026-12-01 from the plugin skill reverse-engineer, which stays untouched upstream. Text mode keeps its structure. Cinematic mode is the addition. Choose the mode first: a short video, reel, film excerpt, or ad is cinematic. A post, article, thread, or transcript-only video is text. A reel with a spoken script gets both: run cinematic and add a short text-mode packaging and beats section.

## Step 1: Get the source
- Pasted text or attached file: use as is.
- Link: fetch the real content. Social posts: the Eden eden_read_social_post tool (load via ToolSearch), otherwise WebFetch. YouTube: transcript via Eden or a transcript source. Articles: WebFetch.
- Cinematic mode needs frames. Eden returns caption, transcript, on-screen text, and metrics, not pictures. If the video file is available locally, extract a contact sheet with `ffmpeg -i clip.mp4 -vf "fps=1,scale=480:-1,tile=6x4" sheet.png` and read it, plus `ffmpeg -i clip.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null -` to count cuts. If only caption and transcript exist, say visual claims are inferred, mark each inference, and ask Jared for the file or frames. Never describe a lens, grade, or move you have not seen without labeling it a guess.
- If the content cannot be retrieved, say so in one line and ask. Never analyze a piece you have not read. Never invent view counts or retention.
- State what you have and do not have in the Source line.

## Step 2: Read it twice (both modes)
First pass as a viewer: where attention spikes and leaks. Second pass as an editor: what each moment does for the audience, what was withheld and when paid off, what the creator did NOT say or show (restraint is a choice), what only reads on a rewatch, what objection was pre-empted, the one line or image people remember. Name the single structural decision the piece is built around. It is the thesis of the breakdown.

## Step 3A: Text mode output
Title and dek, The packaging, The opening, Beat by beat (numbered, positions, one short quote only when wording is the point, why it works), The retention moves, The payoff, What to steal and what not to (6 to 8 steal, 3 to 5 do not steal, mandatory), The reusable outline (7 to 10 topic-independent steps), Source line.

## Step 3B: Cinematic mode output
1. Title and dek: what the piece is, who made it, the structural decision, what the reader gets.
2. The packaging: caption, title, on-screen text, first frame. Verdict per element.
3. The first 2 seconds: what is on screen, what is moving, why a thumb stops.
4. Shot table. One row per shot: time, shot size, lens (focal length estimate and the evidence), camera move (type, speed), subject action, light (source, direction, quality, color temperature), color and grade, sound, cut type into the next shot. Mark each guess.
5. Performance and movement: acting beats, gesture, where the eyes go, objects that carry emotion.
6. Color and grade: palette in 3 to 5 hex-like words, contrast, saturation, how grade changes across the piece.
7. Sound and music: room tone, music entrance, diegetic hits, silence, voiceover pacing.
8. Edit rhythm: shot count, average shot length, where the rhythm changes, the longest hold and why it earns it.
9. Retention moves with the interval where visible.
10. The payoff: promise versus delivery.
11. What to steal and what not to. Add a third list, Do not attempt with AI: moves current models fail at (dense hand work, readable text, long continuous dialogue, crowd physics), with the model-profiles skill as reference.
12. The reusable shot recipe: 3 to 6 shots, topic-independent, each with size, lens, light, one move, purpose, duration.
13. Model-ready prompt skeleton: one image prompt and one video prompt for the recipe's key shot, written with the prompt-formulas skill, with [SUBJECT] and [SET] placeholders.
14. Source line.

## Output destinations
- Daily breakdown goes to the Eden Breakdowns board (human step). For the repo, save to ledger/breakdowns/YYYY-MM-DD-slug.md when asked.
- Weekly Guide: compile the week's breakdowns into one Guide for short-form posts covering tactics, principles, writing style, fonts, hooks, closings, psychology, examples, camera paths, camera settings, scene (style, structure, actor performance), and color scheme, written for a beginner. Save to inputs/weekly-guide.md for the cloud lane.

## Voice and quoting
Write like an editor who respects the creator: specific, confident, a little dry. Name objects, numbers, and moments. Say what the creator did not do. Bold the verdicts. No filler like delve or tapestry. No invented facts. Quote only when the wording is the point, under 15 words, at most one or two per beat. Do not reproduce full scripts or lyrics. No em dashes.

## Quality check
- Read the real content. - Single structural decision named in the first paragraph. - Every why-it-works points at a moment. - Outline or recipe is topic-independent. - Do not steal has real warnings. - Visual claims are labeled seen or inferred. - No invented stats or access claims.
