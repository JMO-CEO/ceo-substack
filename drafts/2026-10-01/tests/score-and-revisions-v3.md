# Tests score + revisions, 2026-10-01, W10, v3

## V2 scores

Panel 1 v2 I32: 4/5 SHIP. Full bleed fixed, balcony plus lights plus ridge correct, faceless hero correct. Note: purple vent stripe renders wide and bright, next run says thin narrow seam.

Panel 2 v2 I28: 4/5 SHIP. Fog plus lake plus globe lamps plus blank book plus civilian suit ally all correct. Note: purple outlines the whole coat like neon, next run says thin seam only.

Panel 3 v2 I27: 4/5 SHIP. Blank closed ledger plus five empty boxes plus rain plus chairlift correct. Note: receipt carries two horizontal divider lines, drop them next run.

Panel 4 v2 I13: 5/5 SHIP. Blank receipt, gold pin, thin purple collar line, grayscale faces. Lock it.

Panel 5 v2 I11: 2/5 REWRITE. Takedown staging, green tie, blank shreds, vista all correct. Fails: the board renders PARTNERSHIP LEDGER plus column headers CHECK WORDS LETTERS NUMBERS plus letters A through F plus numbers, a full text ban violation, and six checks instead of five. Also purple edges the whole coat. V3 below.

Video V17 v2: 3/5 SHIP AS DRAFT, v3 recommended. Wardrobe fixed, both men civilian, no cap, no uniform. Rack focus plus glowing checks end frame works. Fails: ledger pages carry handwritten faux text plus a signature scribble, and the scene renders full color night instead of grayscale noir with the ally orange washing his whole side. V3 below.

## V3 prompts (panel 5 + video only, everything else ships)

### Panel 5 v3, I11 hard-light

Hard light on the hero standing over THE DARK LEDGER on a mountain patio at night overlooking Jordanelle Reservoir and gated ski community lights, razor shadow edges, texture amplified. Hero investigator in a solid black long civilian overcoat seen fully from behind, both shoulders square, no hat, no uniform, face never shown, one thin narrow Electric Purple #7D12FF seam line on the coat vent only, 1 inch wide max, dim, nowhere else. Villain clerk in a plain civilian suit drops blank shredded paper strips with no markings, one small dim Toxic Green #00E676 tie as his only color. Behind them a plain dark navy board with exactly five glowing white check marks floating on it and nothing else, no table, no grid lines, no columns, no headers, no labels, no frame lines around text areas, no words, no letters, no numbers anywhere on the board or the image. Grayscale skin, hair, hands. Feet in frame, long shadows. Full bleed, edge to edge, no border. Original high contrast black and white noir illustration, hand drawn ink style, never photorealistic. Faceless hero, back to camera, no hat, short gray hair visible. Skin, hair, hands always grayscale. Exactly one spot color per character. No text, no words, no letters, no numbers, no watermark, no speech bubbles, no logos, no badges, no captions, no labels in corners, no gore, no profanity, no cigarettes, no cigars, no pipes, no vapes, no alcohol, no drugs, no gambling, no cards, no dice, no lighters, no vice objects, no vices of any kind. Do not render any brand text in the image, brand type is added in layout after. Black #000000 canvas, navy #0A0328, purple #7D12FF accents.

Why this works: the model wants to build a whiteboard with structure. V3 names every structure piece to forbid: table, grid, columns, headers, labels, frame lines. Checks float on plain dark board.

### Video V17 v3 (paste whole block)

Original high contrast black and white noir animation, hand drawn ink style, never photorealistic, locked composition, entire scene grayscale black and white with only two spot colors. Two civilian men on a stone patio at night overlooking Jordanelle Reservoir: hero investigator in a solid black long civilian overcoat, back to camera, no hat, no uniform, no cap, no badge, no tactical gear, one thin Electric Purple #7D12FF seam line on the coat vent only; ally is a veteran operator in his late 50s in a plain civilian business suit, no cap, no hat, no uniform, no badge, no military clothing, one small Gold #FFBD59 lapel dot only, no glow wash on the body. A closed blank JV ledger with completely blank pages and no writing lies sharp in the foreground on a stone table. Slow rack focus from the blank ledger foreground sharp to the two men soft behind over 6 seconds, then hold 4 seconds as exactly five glowing check marks appear on the blank pages with no other marks, no camera move, no zoom, neither object changes position. Purpose: reveal who approved the money before it moved. 10 seconds max, single scene. Faceless hero, back to camera or face in shadow, no hat. Skin, hair, hands always grayscale. No text, no words, no letters, no numbers, no handwriting, no signature, no watermark, no logos, no badges, no captions, no gore, no profanity, no cigarettes, no cigars, no pipes, no vapes, no alcohol, no drugs, no gambling, no cards, no dice, no lighters, no vice objects, no vices of any kind. No uniforms, no caps, no military clothing, no police clothing of any kind. Do not render any brand text in the clip, brand type is added in layout after. Black #000000 canvas, navy #0A0328, purple #7D12FF accents.

Why this works: v2 fixed wardrobe but lost grayscale and blank pages. V3 states grayscale with only two spot colors up front, bans handwriting plus signature by name, and caps the gold at one lapel dot so it cannot wash the ally orange.

## Standing rules from this round

Board rule: never ask for a ledger board without forbidding its furniture. Name table, grid, columns, headers, labels, frame lines every time or the model builds a whiteboard with words.

Video color rule: image to video keeps wardrobe but drops palette. State grayscale with only two spot colors first in every video prompt or night scenes render full color.
