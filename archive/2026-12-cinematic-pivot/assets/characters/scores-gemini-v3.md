# Gemini v3 rescores (T03v3, T04v3)

## T03v3 doorway: 24/25 LOCK AS MASTER
- Shape 5: full back view, square shoulders, gray hair, boots plus feet in frame.
- Outfit 5: purple narrow on seams, no blue rim. Fixed.
- Style 5: night snow, dark bare walls, door grayscale, hard cool key, deep shadow. Fixed.
- Clean 4: zero baked text, zero wall papers. Only nit is faint white border at bottom edge from export, crop in layout.
- Phone 5.
- Action: lock. Replaces all earlier T03 versions.

## T04v3 two shot: 17/25 DO NOT SHIP, prompt fault confirmed
- Shape 4: both figures present, hero back, ally late 50s. Hero cropped tight left, feet weak.
- Outfit 2: envelope went flat gray green, lost the yellow proof pop. Purple lining blew wide into neon outline, worst in set.
- Style 3: night snow holds but composition is symmetric mugshot, both hands centering envelope like a passport photo. No story tension.
- Clean 5: zero baked text. Only win.
- Phone 3: eye goes to gray rectangle, not to handoff.
- Root cause: prompt overload. 200 plus words with conflicting orders (muted tan grayscale plus mostly desaturated plus matte unfilled plus thin gold edge plus never solid gold plus never glowing fill). Model picked gray fill and dropped the yellow. The `both hands at chest height` order forced the stiff symmetric pose. The purple triple repeat (`thin plus narrow plus no blue plus no white plus only purple`) bled into a wide neon outline. V2 scored 23 because one hand extended plus muted gold fill kept action plus pop. V3 chased rim only and lost both.
- Action: stop chasing rim only on the Tue action beat. Rim only stays a Wed product shot rule. Tue keeps muted yellow paper with action handoff. New T04v4 below is half the length with one action verb.
