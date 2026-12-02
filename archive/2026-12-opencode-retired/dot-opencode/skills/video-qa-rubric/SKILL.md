---
name: video-qa-rubric
description: >
  Scoring rubric and ship rules for AI images and video, plus the takes.csv schema. Extends the manual-60 rubric with identity, hands, physics, and brand fit. Use after every generated take and in the editor visual gate.
license: MIT
compatibility: opencode
---

# Video QA rubric

Score each take 1 to 5 per dimension. Fill takes/takes.csv.

| Dimension | 5 | 3 | 1 |
|---|---|---|---|
| identity | Same face and build throughout, or face correctly hidden | Slight drift | Different person |
| hands | Natural, correct fingers, believable grip | One brief flaw | Fused, extra, or melting |
| pores | Natural skin texture, no plastic | Slightly smooth | Plastic or waxy |
| eyes | Alive, correct gaze | Slightly flat | Dead or uncanny |
| text | Zero words, letters, numbers anywhere | Faint abstract marks | Gibberish text or logos |
| light | Motivated, matches look-bible | Mostly motivated | Flat or flared |
| camera | The ONE intended move, smooth | Minor extra drift | Wrong or stacked moves |
| physics | Believable weight, no morphing | Minor float | Morphs, melts, impossible motion |
| emotion | Reads the beat in one watch | Reads with the Note | Wrong feeling |
| continuity | Matches neighbors in wardrobe, set, light, grade | Small mismatch | Breaks the series |
| brand fit | Navy Hour look, one purple accent, no props from the safety list | Close | Off brand |

Ship rule: average 4.0 or above, no dimension below 3, and identity, hands, text must each be 3 or above. Hands or text below 3 is an automatic fail. Total is the sum of scored dimensions.

## takes.csv columns
date,shot_id,week,tool,model,prompt_id,settings,identity,hands,pores,eyes,text,light,camera,physics,emotion,continuity,brand_fit,total,ship,notes

ship values: Y, N, MAYBE. notes: what to change in the prompt, and any tool message such as "blocked: realistic face".

## Feedback loop
The creative director and cinematographer read the last 4 weeks of takes.csv first. Prompts and models that scored 4 or above are reused. Prompts that scored below 3 are rewritten, not repeated. The technique scout lowers confidence on any ledger technique that scored below 3 in practice.

## Pre-publish checks (per final clip)
Beat reads in one watch with sound off and captions on. No words, letters, or logos in the scene. Safe zones respected. Grade matches neighbors. AI label confirmed for Instagram (platform-specs). Music or sound licensed or generated. No real person other than Jared. No brand safety props.
