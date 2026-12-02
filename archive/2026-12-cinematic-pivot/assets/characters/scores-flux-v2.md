# Flux v2 rescores (F01v2, F07v2, F08v2)

## F01v2 garage: 23/25 SHIP (was 19)
- Shape 5, Outfit 4, Style 4, Clean 5, Phone 5.
- Arrow fixed: thin shaft, true size, visible grip, tip down, daylight beside arm. The 30 inch spec worked.
- Remaining: purple still wide on shoulders with light bleed onto neck and hair edges. Acceptable for Mon baseline. Thin further in the mask pass, do not reprompt.

## F08v2 wide header: 24/25 SHIP (was 18)
- Shape 5, Outfit 4, Style 5, Clean 5, Phone 5.
- Arrow fixed at wide scale: thin, gripped, grounded. Title space left 40 percent holds. Garage dark.
- Remaining: fletching renders dark, spec wanted small purple tip. One line fix in final bible, or tint in mask pass. Do not rerun for this alone.

## F07v2 takedown: 21/25 (was 18, not locked yet)
- Shape 5, Outfit 3, Style 4, Clean 4, Phone 5.
- Fixed: villain dress shirt with no coat drape, white collar blowout gone, room dark, shreds blank.
- Two faults left: purple glows directly on the neck (worst bleed in set, bright ring around the throat), and the board shows 4 green checks instead of exactly 5.
- Action: one F07v3 run with the mini fix below. Then lock regardless and correct checks in layout if needed.

## F07v3 mini fix (paste ready, only changed lines)
```
Night office takedown scene with deep shadows and balanced exposure, no blown white areas. Hero investigator in solid black coat seen fully from behind, both shoulders square to camera, no hat, short gray hair, face never shown, head tilted down so the coat collar covers the neck completely with no skin visible between hair and collar, dim thin electric purple seam light in color #7D12FF on the outer coat collar plus lining only, purple glow stays on the cloth with zero light on skin. Standing over a cowering middle aged clerk wearing a light gray button dress shirt with rolled sleeves, no coat, no jacket, clerk dropping blank shredded paper strips with no markings, one small dim toxic green tie in color #00E676 as his only color. Behind them a ledger board showing exactly five glowing green check marks in one vertical column, five marks, zero words, zero letters, zero numbers.
```
Swap these three sentences into the F07 prompt from flux-pack-v2.md and keep everything else identical. The head tilt plus collar coverage removes the neck surface the bleed lands on. The spelled out five plus column order has worked on T07 Gemini plus F07 v1 boards.

## Flux totals
- V1 seven panels: 133/175. V2 three reruns: 23 plus 21 plus 24 = 68/75.
- Locked now: F01v2, F03, F08v2 at ship grade. F05 still to run. F07 needs v3. F02, F04, F06 await v2 runs.
