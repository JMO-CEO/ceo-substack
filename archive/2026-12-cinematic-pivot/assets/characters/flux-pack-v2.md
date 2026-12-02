# Flux prompt pack v2 (all 8, paste ready. Fixes arrow scale, glow spill, sentence order, wardrobe drift.)

Flux settings unchanged: fal-ai/flux-dev, 1:1 for F01 through F07, 16:9 for F08, Steps 30, Guidance 3.5, no LoRA, no photos.

New global orders inside every hero prompt: `purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands` plus `a gap of dark cloth sits between the glow and the skin`. The word `dim` replaces `glowing` for the coat. Flux blooms on the word glow.

Arrow spec, identical in F01 plus F08: `short target arrow about 30 inches long with a thin shaft no thicker than a finger, small fletching, held loosely in the right hand with fingers visibly wrapped around the shaft, tip pointing down toward the ground, clear daylight between the arm and the shaft, arrow clearly shorter than his leg`. Never write bowstring. Never write staff.

## F01 garage solo
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border. Lone hero investigator in solid black long coat seen fully from behind, shoulders square to camera, no hat, short gray hair visible, dim thin electric purple seam light in color #7D12FF on coat collar plus lining seams only, purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands, a gap of dark cloth sits between the glow and the skin. Dark concrete parking garage at 5am, hard key camera right 45 degrees, deep shadows, grayscale concrete never orange. Short target arrow about 30 inches long with a thin shaft no thicker than a finger, small fletching with a small purple tip in color #7D12FF, held loosely in the right hand with fingers visibly wrapped around the shaft, tip pointing down toward the ground, clear daylight between the arm and the shaft, arrow clearly shorter than his leg. Feet in frame, long shadow forward. Grayscale skin hair and hands. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no cigarettes, no alcohol, no vices of any kind.
```

## F02 alley turn
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border. Same hero investigator in solid black long coat, three quarter back view turning 10 degrees toward key light, face hidden in deep shadow with no features visible, no hat, short gray hair visible, dim thin electric purple seam light in color #7D12FF on coat collar plus lining seams only, purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands, a gap of dark cloth sits between the glow and the skin. Dark alley at night with wet pavement reflections, hard key camera right, deep shadows, grayscale walls never orange. Feet in frame. Grayscale skin hair and hands. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no cigarettes, no alcohol, no vices of any kind.
```

## F03 doorway
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border, no footer. Same hero investigator in solid black long coat, seen fully from behind, both shoulders square to camera, back to camera only, never side view, no profile, no facial features at all, no hat, short gray hair visible from behind, dim thin electric purple seam light in color #7D12FF on coat collar plus lining seams only, purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands. Dark office at night with bare dark walls, no papers, no posters, open door painted dark gray black, door stays grayscale never orange. Snowy night street outside the glass with falling snow clearly visible against the dark sky, one hard cool white key from the doorway, deep shadows at 8 to 1 contrast. Boots plus feet in frame. Grayscale skin hair and hands. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no cigarettes, no alcohol, no vices of any kind.
```

## F04 handoff
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border. Night snowy office doorway, deep shadow on all walls. Foreground left: hero investigator in solid black long coat seen fully from behind, both shoulders square, face fully hidden with no profile, no hat, short gray hair, dim thin electric purple seam light in color #7D12FF on coat collar plus both lining seams, purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands. Midground right: veteran operator in his late 50s with warm smile, wearing a dark work coat with chest pockets, no suit, no tie, extending one arm and holding a standard letter size muted yellow envelope about as wide as his hand span in one open hand toward the hero, one small gold collar dot in color #FFBD59 on his coat collar as his only clothing color. Snow falling in the dark doorway behind them. Hard key camera left, deep shadows, grayscale people, neutral light never orange. Feet in frame. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no cigarettes, no alcohol, no vices of any kind.
```

Fixes: work coat ordered with no suit plus no tie so the dot has nowhere to land but the collar. Envelope sized to hand span so it stops shrinking to a card.

## F05 proof only (unchanged winner from flux-pack.md, run it)
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border, no footer, no caption area. Product still life, no people, no hands. Standard letter size envelope in muted mustard yellow paper plus one completely blank white receipt on stark dark wood table, envelope normal scale never oversized, single thin gold rim light in color #FFBD59 on one envelope edge as the only color, no seal, no emblem, no stamp. Receipt fully blank except exactly five empty hand drawn square check boxes in one vertical column, graphic squares only, no check marks, no writing, no scribbles, no glyphs. Zero letters, zero numbers, zero words anywhere. Soft key from left, gentle fill from right, deep shadow edges, neutral tones never orange. Do not render any text, logo, watermark, letters, numbers, or brand name. No cigarettes, no alcohol, no vices of any kind.
```

## F06 ally foreground
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border. Close portrait, veteran operator clearly in his late 50s with warm expression sharp in foreground, holding a completely blank pure white receipt with no markings and zero color on it toward camera, receipt paper pure white with nothing on it at all. Behind in soft shadow stands the hero investigator, back to camera, no hat, short gray hair visible, dim thin electric purple seam light in color #7D12FF on coat lining, purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands, a gap of dark cloth sits between the glow and the skin, face never shown. The operator wears a dark work coat with one small gold collar dot in color #FFBD59 on his coat collar as his only color. Ledger screen dark and fully blurred behind them with no readable rows. Grayscale skin hair and hands, neutral interior light never orange. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no cigarettes, no alcohol, no vices of any kind.
```

Fix: receipt declared pure white with zero color before the collar dot is ever named, so Flux attaches gold to the jacket. Screen ordered dark and fully blurred to kill pseudo text rows.

## F07 takedown
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border. Night office takedown scene with deep shadows and balanced exposure, no blown white areas, no white light on any collar. Hero investigator in solid black coat seen fully from behind, both shoulders square to camera, no hat, short gray hair, face never shown, dim thin electric purple seam light in color #7D12FF on coat collar plus lining, purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands. Standing over a cowering middle aged clerk wearing a light gray button dress shirt with rolled sleeves, no coat, no jacket, clerk dropping blank shredded paper strips with no markings, clerk with one small dim toxic green tie in color #00E676 as his only color. Behind them a ledger board showing exactly five glowing green check marks in one vertical column and zero words, zero letters, zero numbers. Grayscale skin hair and hands. Feet in frame, long shadows. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no profanity, no cigarettes, no alcohol, no vices of any kind.
```

Fixes: dress shirt with no coat kills the coat drape on the right side. Balanced exposure kills the white collar blowout. Five spelled out with column order.

## F08 wide header
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, wide 16:9, edge to edge, no border. Lone hero investigator in solid black long coat with dim thin electric purple seam light in color #7D12FF on collar plus lining, purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands, seen fully from behind in a dark concrete parking garage at 5am, no hat, short gray hair visible, face in deep shadow with no features. Left 40 percent of frame empty dark space for a title. Short target arrow about 30 inches long with a thin shaft no thicker than a finger, small fletching, held loosely in his right hand at his side with fingers visibly wrapped around the shaft, tip pointing down toward the ground, clear daylight between the arm and the shaft, arrow clearly shorter than his leg, never touching the arm. Deep shadows hold, grayscale concrete never orange. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no cigarettes, no alcohol, no vices of any kind.
```

## Run order
F01 plus F08 first since the arrow fix is the highest risk. Then F06 plus F07. Then F04 plus F03. F05 any time. Save as F01-flux-v2.png etc. One rerun max per panel. Score on the 5 rubric and send back.
