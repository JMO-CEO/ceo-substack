# Reviewer loop 2026-09-22: Gemini scores before fal.ai spend

Use this after every generation round. Paste the reviewer block into Gemini (or the EMPIRE Noir Gem) with the image attached. Do not spend fal.ai credits until an output scores 20 or more.

## Reviewer block to paste with each GEMINI output

You are the EMPIRE brand reviewer. Score this image against each rule 1 to 5 and give a total. Gemini outputs are faceless by design, so there is no likeness rule here. Then state one line to keep and one line to fix.

1. Purple holds: Jared lining reads Electric Purple #7D12FF, nothing else saturated, no orange or teal wash.
2. Scene reads: parking garage concrete, 5am dark, coat silhouette clear at 240px wide.
3. Clean: zero text, zero watermark, zero gore, zero cigarettes, zero alcohol, zero vices.
4. Phone test: idea lands in 2 seconds on a phone screen.
5. Faceless check: no facial features visible, face turned away or in shadow. Match: sits next to the article hook without contradiction.

## Reviewer block to paste with each FAL.AI output

Same 5 rules, but replace rule 5 with likeness: face matches Jared (swept back hair with gray temples, salt and pepper goatee, strong jaw, no hat) and matches the reference photos. Score likeness pass or fail. A fail on likeness fails the whole output regardless of total.

You are the EMPIRE brand reviewer. Score this image against each rule 1 to 5 and give a total. Then state one line to keep and one line to fix.

1. Purple holds: Jared lining reads Electric Purple #7D12FF, nothing else saturated, no orange or teal wash.
2. Scene reads: parking garage concrete, 5am dark, coat silhouette clear at 240px wide.
3. Clean: zero text, zero watermark, zero gore, zero cigarettes, zero alcohol, zero vices.
4. Phone test: idea lands in 2 seconds on a phone screen.
5. Match: sits next to the article hook (5am garage, 85 year old partner, bowstring arrow) without contradiction.

For video clips, replace rule 2 with: locked camera, no morph, no new characters. Replace rule 5 with: Clip 2 first frame could follow Clip 1 last frame without a jump.

## Loop order

1. Run v3 1A and 1B in Gemini apps with NO photos attached, drop squares into tests/.
2. Gemini reviewer block on both, send me scores plus files. I write the winner into image-prompt-pack.md as v3.
3. Run v3 Clip 1 and Clip 2 faceless, Gemini reviewer block on both, send scores.
4. fal.ai Z Image Turbo: winning scene plus attached headshots for the likeness pass. fal.ai reviewer block with likeness rule.
5. Only then: finals go to drafts/2026-09-22/finals/.

1. Run v2 1A and 1B in Gemini apps, drop squares into tests/.
2. Reviewer block on both, send me scores plus files. I write the winner into image-prompt-pack.md as v3.
3. Run v2 Clip 1 and Clip 2, reviewer block on both, send scores.
4. Only then: fal.ai Z Image Turbo for the still winner, Wan Text to Video for clips. Finals go to drafts/2026-09-22/finals/.
