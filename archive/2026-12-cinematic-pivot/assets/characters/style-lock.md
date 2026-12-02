# Style lock: binary noir plus single spot system

Canonical style line (paste in every image prompt):
```
Original high contrast black and white noir illustration, hand drawn ink style, never photorealistic
```

Never name Sin City or any franchise or artist in any prompt. No `by Frank Miller`. No `by Mike Mignola`. Use descriptors only: chiaroscuro, heavy blacks, woodcut hatching, brush bleed, negative space shapes, single hard key light.

## Binary ink rules
- Canvas starts black #000000 with navy #0A0328 cards for UI surfaces. Panels render as ink: deep shadow shapes first, hard light shapes second, no muddy gray wash.
- One directional key per panel. Name angle plus side every time (example: warm amber key camera right 45 degrees, minimal fill, cool rim from behind left).
- Control recipe (manual station): Canny low 100 high 200 for edges plus Depth map for structure, then posterize to pure K in post. Keep line weight consistent across the 5 panels.
- Grayscale skin rule: skin, hair, hands always grayscale on every figure. Color lives only on costume accents plus objects.

## Spot color system (SAM 2 masks)
- JARED: Electric Purple #7D12FF on lining seams plus one object accent max.
- ALLY: Gold #FFBD59 on collar accent plus envelope edge only.
- VILLAIN: Toxic Green #00E676 on tie or one accessory only.
- Mask order: generate black and white master first, then mask coat plus envelope plus tie, then fill exact hex inside mask only.
- Count check per panel: Mon 1 spot, Tue 2 spots, Wed 1 spot, Thu 2 spots with purple dimmed, Fri 2 spots.

## Text and vice bans (append every time)
```
No text, no words, no letters, no numbers, no watermark, no speech bubbles, no gore, no profanity, no cigarettes, no cigars, no pipes, no vapes, no alcohol, no drugs, no gambling, no vices of any kind.
```
Generate text free art. Letter after in layout with Protest Guerrilla headlines plus Montserrat body. Leave top 30 percent negative space on covers and lower third left empty on Fri takedown for type.

## Brand overlay (ends every prompt)
```
Brand overlay EMPIRE black #000000 navy #0A0328 purple #7D12FF Protest Guerrilla only.
```
Carter One banned. The Last Shuriken banned for new work. Cover stays flat vector editorial from assets/cover-template.svg, never noir.
