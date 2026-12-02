# JARED hero sheet (FINAL, locked 2026-09-25)

Fixed: faceless investigator, solid black long coat, short gray hair, no hat ever. Purple #7D12FF on collar plus lining seams only, dim thin, zero spill onto skin. Grayscale people always.

Masters: F01-flux-v2.png 23/25 (beats Gemini T01 18/25), T03-gemini-v3.jpg 24/25 print master (beats Flux F03v2 20/25), F08-flux-v2.png 24/25 (beats Gemini T08 14/25). F02 reruns once on the v3 block below (Flux v1 19, v2 16 rejected for visible face).

## Exact prompt blocks (Flux, fal-ai/flux-dev, Steps 30, Guidance 3.5)

Mon F01 garage: flux-pack-v2.md F01. Winner F01-flux-v2.png. Arrow spec locked at 30 inches with visible grip. Thin purple in mask pass, no reprompt.

Doorway F03: print master is T03-gemini-v3.jpg 24/25 from test-pack-v3.md T03v3. Flux F03-flux-v2.png 20/25 is the motion alt only. Balanced exposure in mask pass for the blown center on either.

Header F08: flux-pack-v2.md F08. Winner F08-flux-v2.png. Tint fletching purple in mask pass.

Alley F02 v3 (back view fix, run once):
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border. Same hero investigator in solid black long coat seen fully from behind walking away down a dark wet alley at night, both shoulders square to camera, back to camera only, never side view, never three quarter turn of the head, no face, no profile, nothing visible but the back of the head, no hat, short gray hair visible, dim thin electric purple seam light in color #7D12FF on coat collar plus lining seams only, purple glow stays inside the cloth edge with zero spill onto neck ears hair or hands, a gap of dark cloth sits between the glow and the skin. Brick walls left and right angle inward ahead of him, wet pavement reflections, hard key from behind camera, deep shadows, grayscale walls never orange. Feet in frame. Grayscale skin hair and hands. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no cigarettes, no alcohol, no vices of any kind.
```

## Negative prompts
See tech-spec.md block. Inline in every prompt already.

## SAM masks plus Canny
See tech-spec.md. Neck desaturate first on every JARED panel, then fill lining #7D12FF. Canny 100/200, depth strength 0.65.
