# Tech spec: negative prompts, Canny thresholds, SAM mask list, lettering safe zones

## Negative prompt block (append to every Flux prompt, plain words, no weights)
```
No text, no logo, no watermark, no letters, no numbers, no speech bubbles, no caption boxes, no frames, no borders, no footers, no photorealism, no orange wash, no brown wash, no purple light on skin, no gold light on skin, no green light on skin, no hat, no hood, no cigarette, no cigar, no pipe, no vape, no alcohol, no drugs, no gambling.
```
Flux on FAL takes negatives inline, not in a separate box. The prompts in flux-pack-v2.md already carry these inline. This block is the checklist that all of them are present.

## Canny plus Depth thresholds (manual ControlNet station, ComfyUI or FAL Flux Tools)
- Canny low 100, high 200. Edge gain 1.0, no dilate. White lines on black input only.
- Depth: MiDaS or Depth Anything V2 Small, grayscale map, closer brighter.
- Flux models: flux-canny-controlnet-v3 plus flux-depth-controlnet-v3 at 1024x1024. Strength 0.65 for identity holds, 0.85 max for architecture sets. Above 0.85 the pose freezes and the coat goes rigid.
- IP-Adapter fallback for faces only if a likeness run is ever needed: scale 0.65. At 0.85 plus the reference pose copies through. At 0.4 the face drifts. Gemini faceless path needs none of this.
- Posterize to pure K after: levels black point 25, white point 235, then 2 step posterize on shadow shapes. This is what kills the muddy gray wash Gemini v1 and Flux v1 showed.

## SAM mask list per panel (generate black and white master first, then mask, then fill exact hex)
- Mon F01 plus F08: mask 1 coat lining seams. Fill #7D12FF. Mask 2 arrow fletching. Fill #7D12FF.
- Tue F04: mask 1 hero coat lining. Fill #7D12FF. Mask 2 ally collar dot. Fill #FFBD59. Mask 3 envelope face. Mute to tan, keep one gold edge.
- Wed F05: mask 1 envelope edge. Fill #FFBD59. Nothing else gets color.
- Thu F06: mask 1 ally collar dot. Fill #FFBD59. Mask 2 hero lining dimmed 50 percent. Fill #7D12FF at half opacity.
- Fri F07: mask 1 hero lining. Fill #7D12FF. Mask 2 villain tie. Fill #00E676. Mask 3 ledger checks, exactly 5. Fill #00E676.
- Neck bleed fix: mask the neck plus ears plus hands on every hero panel and desaturate to zero before any glow work. This single step would have saved F01, F02, F06, F07 v2 rounds.

## Lettering safe zones (from substack-visual, enforced in layout, never in model)
- Header 1456x816: all type inside center 1160x500. Outer edges texture only. Left 40 percent empty dark on F08 variants for title.
- Note square 1080x1080: hook top 180px, art mid, punch line box bottom 200px. Art prompts leave top 30 percent calm negative space.
- Fri takedown: lower third left empty for CTA card. F07 prompts already stage the ledger high for this.
- Type: Protest Guerrilla headlines only, Montserrat body. Carter One banned. Last Shuriken banned. CTA https://jaredmoss.com/empire with UTM on note-5 only.
