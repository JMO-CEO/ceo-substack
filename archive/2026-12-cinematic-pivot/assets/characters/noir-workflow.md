# Noir production workflow (manual station, fits $10 to $30 per month)

Cloud weekly PR stays text only: comic-pack.md plus image-prompt-pack.md plus video-script-pack.md. Paid generation happens manual after merge. This file is the manual runbook.

## 1. Lock (once per character, reuse weekly)
- Store 3 angles per character: front, three quarter, side. JARED stays faceless in output but angles guide coat shape plus hair mass.
- Gemini path: no photos attached. FAL path: attach hero-photo2.jpeg plus hero-photo.jpg, add hero-photo.3.jpg for profile poses.
- Freeze verbatim blocks from jared.md, ally.md, villain.md. Never reword them week to week.

## 2. Block (one reusable set per weekday)
- Tue plus Thu: snowy office doorway. Mon plus Fri: garage or alley. Wed: dark table still life.
- One hard key per set. Same camera plus light weekly builds set familiarity.
- Simple geometry is enough. You do not need full Unreal. One wall plus doorway plus table plus ledger board covers 80 percent of beats.

## 3. Ink (binary master first)
- Prompt the style line plus set plus key plus identity block plus bans plus brand overlay.
- Manual ControlNet path when needed: Canny plus Depth, then posterize. Keep panels square 1:1 for Notes.
- Reject fast on: gray wash, orange interiors, oversized envelope, visible face on JARED, tinted skin. Regen once with tighter lock, not looser words.

## 4. Spot (SAM 2 masks)
- Mask list per panel: Mon coat lining, Tue coat lining plus collar plus envelope edge, Wed envelope edge only, Thu collar plus receipt edge plus dimmed lining, Fri lining plus tie plus ledger checks.
- Fill exact hex inside mask. Count spots before export.

## 5. Letter (after art, never in model)
- Add Protest Guerrilla headline plus Montserrat subline in layout. Keep Substack safe zone: critical type inside center on 1200x630 export logic, no edge text.
- Note squares must read in 2 seconds on phone. One idea per Note.

## 6. Move (one loop per week plus one hero clip)
- Depth Anything V2 split: foreground silhouette, mid character, back city. Push 3 to 8 percent for 3 second cover loop. First frame equals static. GIF under 2MB.
- Atmospheric loop only: rain or smoke or neon flicker moves, silhouettes frozen.
- Hero clip 10 second single scene max: 0 to 5 villain scheme, 5 to 10 power activation plus EMPIRE CTA card. Seedance for cinematic glow, Kling for beat clarity. Same start still for both, pick winner.
- Post order: article first, wait 90 minutes, then MP4 vertical cut to Notes with beta link on note-5 only.

## Cost guardrails
- Weekly target $2 to $5: 6 stills plus 3 video takes. Monthly $8 to $20.
- LoRA deferred until 50 plus frames with same cast. Then train on your own inks only, never on Miller or Mignola pages.
