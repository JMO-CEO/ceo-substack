# Gemini v1 scores (T01 through T08, rubric from test-pack.md)

Scale per prompt 1 to 5 x5 = 25. Ship at 20 plus. Regen once below 15.

## T01 solo garage: 18/25
- Shape 5: back view baseline, gray hair, coat mass locked.
- Outfit 3: lining a touch wide, arrow ok.
- Style 3: heavy blacks good, orange wash on right pillar plus floor breaks neutral rule.
- Clean 2: baked EMPIRE PROTEST GUERRILLA text bottom right. Fail.
- Phone 5: reads in 2 seconds.
- Fix: kill baked logo, kill orange wash.

## T02 alley turn: 16/25
- Shape 4: three quarter back holds, face in shadow pass.
- Outfit 2: purple lining too wide and neon around full edge.
- Style 3: good ink left, orange wash right.
- Clean 2: baked EMPIRE box. Fail.
- Phone 5.
- Fix: narrow lining, neutral light, no logo render.

## T03 doorway side: 14/25 WEAK
- Shape 3: side view shows profile silhouette. Breaks no profile sliver rule.
- Outfit 4: thin purple glow is best in set.
- Style 2: flat bright office gray, no heavy blacks, no hard key.
- Clean 2: baked EMPIRE Protest Guerrilla text. Fail.
- Phone 3: idea unclear at thumb size.
- Fix: force back view, add hard key plus deep shadow, kill rendered text. See v2.

## T04 two shot: 14/25 WEAK
- Shape 4: hero back plus gray hair good. Ally late 50s smile good.
- Outfit 2: envelope is solid orange full fill and large. Must be yellow envelope with gold rim only. Purple lining too thick.
- Style 2: blown white background, no snow visible, no noir contrast.
- Clean 2: baked EMPIRE stamp. Fail.
- Phone 4.
- Fix: envelope normal size with rim only, thin lining, add snow plus noir contrast, kill rendered text. See v2.

## T05 proof only: 13/25 WEAK
- Shape 3: envelope plus receipt scale ok.
- Outfit 2: receipt has gibberish pseudo letters. Seal has fake glyphs. Breaks zero letters rule.
- Style 4: table ink plus heavy blacks are good.
- Clean 1: pseudo text plus baked EMPIRE footer plus white border. Fail.
- Phone 3.
- Fix: fully blank receipt with five empty boxes only, no seal emblem, no footer, full bleed. See v2.

## T06 ally foreground: 23/25 SHIP
- Shape 4: hero hair reads dark, should be gray. Only ding.
- Outfit 5: blank receipt perfect, small gold collar perfect.
- Style 5: dark noir holds.
- Clean 4: ledger screen blurred beyond reading. Pass.
- Phone 5.
- Keep as master candidate.

## T07 takedown: 24/25 SHIP
- Shape 5, Outfit 4, Style 5, Clean 5, Phone 5.
- Ledger shows five glowing checks with zero words. Shreds blank. No baked text. Best in set.
- Keep as master.

## T08 wide header: 14/25
- Shape 2: hat covers head. Breaks no hat plus gray hair visible rules. Bow replaces arrow.
- Outfit 2: hat plus weapon change.
- Style 4: garage noir excellent.
- Clean 2: baked EMPIRE triangle.
- Phone 4.
- Fix: no hat, gray hair, arrow not bow, empty dark left third, no logo render.

## Systemic root cause
The line `Brand overlay EMPIRE black #000000 navy #0A0328 purple #7D12FF Protest Guerrilla only` makes Gemini render EMPIRE text into the art. 6 of 8 panels have baked logos. Fix in v2: replace with `Do not render any text, logo, or watermark in the image. Brand type is added in layout after.` Keep hex codes only for spot color control.
