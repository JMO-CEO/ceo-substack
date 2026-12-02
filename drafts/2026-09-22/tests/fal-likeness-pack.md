# fal.ai likeness pack 2026-09-22: Jared face lock

Gemini never sees headshots. All likeness work happens here. Models take reference images without the Gemini people filter.

## Reference attach order (every run)

1. hero-photo2.jpeg (primary anchor, plain wall, straight on)
2. hero-photo.jpg (canonical backup)
3. hero-photo.3.jpg (add for three quarter or profile poses, Panels 4 and 5, video)

Crop hero-photo.1.jpeg square on the face before attaching. Never attach the samurai file.

## STILLS: Z Image Turbo (10 free today, first choice)

- Input: text plus reference images above. Strength 0.55 to 0.65 so the noir scene survives and the face transfers.
- Paste after the v3 scene prompt: Hero face follows the attached reference photos of Jared: man near 50, brown eyes, swept back hair brown with gray temples, trimmed salt and pepper goatee, strong jaw, no hat.
- Append: original high contrast black and white noir illustration, ONLY saturated color Electric Purple #7D12FF on the coat lining, no cigarettes, no alcohol, no vices, no text.
- Aspect: 1:1 for Note panels, 16:9 for headers. Two runs per panel max. Fix the seed after the first keeper for the series.
- Budget: 1 credit Panel 1 today, 4 across the week.

## STILLS fallback: FLUX.2 klein 9B (10 free today)

- Same prompt and attach order. Guidance one notch lower than Turbo if purple washes out.
- Use when Turbo drifts the goatee or jaw.

## VIDEO with face: Wan Text to Video (5 free today)

- Use only for clips that need the face (Clip 2 envelope handoff). Faceless clips stay in Gemini.
- Input: winning Panel 1 final as first frame plus hero-photo2.jpeg as character reference.
- Paste the Clip 2 block plus: keep the same face from the reference photos, neutral determined expression, no morph, locked camera, 8 seconds, 16:9.
- End card rule: fade to solid black, no generated text. Composite the card in layout with empire-logo.png plus Join the JV OS Beta in Montserrat. Video models cannot render the wordmark on brand.
- Budget: 1 to 2 credits. Keep the rest for retries.

## CLEANUP: Birefnet Background Removal V2 (10 free)

- Isolate Jared cutouts for Note squares only if the layout needs one.

## SKIP today

- MiniMax H3 Max, Grok Imagine 1.5: motion is strong but brand hexes drift hardest.

## Save finals as

- drafts/2026-09-22/finals/panel-1-final.png
- drafts/2026-09-22/finals/takedown-clip-1.mp4
- drafts/2026-09-22/finals/takedown-clip-2.mp4
