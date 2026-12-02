# Revised prompts v2 (T03, T04, T05 only. Paste ready for Gemini.)

Global changes vs v1, baked into each prompt below:
- All test-pack.md rules inserted inline: style line, aspect, faceless hero, grayscale skin, spot color lock, text ban, vice ban.
- Brand fix: never ask for brand overlay render. Each prompt ends with `Do not render any text, logo, watermark, or brand name in the image. Brand type is added in layout after.` Hex codes stay only for spot color.
- Noir fix: name one hard key plus deep shadow plus neutral light in every prompt. Ban orange wash explicitly.
- Full bleed: add `edge to edge, no border, no footer, no caption area` to kill white borders plus footers.

## T03v2 JARED back view in doorway (was side profile, scored 14)
```
Original high contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border, no footer. Same hero investigator in solid black long coat, seen fully from behind, both shoulders square to camera, back to camera only, never side view, no profile sliver, no facial features at all, no hat, short gray hair visible from behind, thin Electric Purple #7D12FF edge glow on coat lining seams only, glow stays narrow. Interior: dark snowy office doorway at night, one hard amber key camera right 45 degrees, deep shadows with 8 to 1 contrast, cool rim from behind left shoulder, snow falling outside the glass, neutral light never orange or brown, no orange wash anywhere, feet in frame. Grayscale skin hair and hands. Do not render any text, logo, watermark, letters, numbers, or brand name in the image. Brand type is added in layout after. No gore, no cigarettes, no cigars, no pipes, no vapes, no alcohol, no drugs, no gambling, no vices of any kind.
```

## T04v2 JARED plus ALLY two shot (was orange fill plus whiteout, scored 14)
```
Original high contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border, no footer. Two shot in dark snowy Park City office doorway at night. Hero investigator in solid black long coat seen fully from behind, both shoulders square to camera, no hat, short gray hair visible, thin Electric Purple #7D12FF edge glow on coat lining seams only, glow narrow. Facing him a veteran operator clearly in his late 50s with warm kind smile, work coat with one small Gold #FFBD59 collar accent as his only color, holding a standard letter size yellow envelope toward the hero, envelope normal size never oversized, envelope muted yellow paper with thin gold rim light on one edge only, never solid orange fill. Snow falling outside behind them. One hard key camera left, deep shadows, neutral interior light never orange or brown, no orange wash anywhere. Grayscale skin hair and hands on both figures. Feet in frame. Do not render any text, logo, watermark, stamp, letters, numbers, or brand name in the image. Brand type is added in layout after. No gore, no cigarettes, no cigars, no pipes, no vapes, no alcohol, no drugs, no gambling, no vices of any kind.
```

## T05v2 Proof object only (was gibberish text plus seal plus footer, scored 13)
```
Original high contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border, no footer, no caption area. Product still life, no people, no hands. Standard letter size yellow envelope plus one completely blank white audit receipt centered on stark dark wood table, envelope normal scale never oversized, muted yellow paper with single thin Gold #FFBD59 rim light on one envelope edge as the only color in frame, no seal, no emblem, no stamp on the envelope. Receipt is fully blank except exactly five empty hand drawn square check boxes, graphic squares only, no check marks, no lines of writing, no scribbles, no glyphs. Zero letters, zero numbers, zero words anywhere. One soft directional key from left, gentle fill from right, deep shadow edges, neutral tones never orange or brown. Do not render any text, logo, watermark, letters, numbers, or brand name in the image. Brand type is added in layout after. No cigarettes, no cigars, no pipes, no vapes, no alcohol, no drugs, no gambling, no vices of any kind.
```

## Run order
1. Run T05v2 first. It is the hardest clean test. If boxes plus blank receipt hold with zero glyphs, the text ban works.
2. Then T03v2. Check back view plus no profile plus deep shadow.
3. Then T04v2. Check envelope rim only plus snow plus noir contrast.
4. Score each on the 5 rubric. Ship at 20 plus. Save winners as T03-gemini-v2.jpg etc next to v1 files.
