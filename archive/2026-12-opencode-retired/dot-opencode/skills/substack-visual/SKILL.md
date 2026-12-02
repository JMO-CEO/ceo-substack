---
name: substack-visual
description: >
  EMPIRE and Jared Moss brand tokens, logo rules, and flat vector editorial covers for Substack: header, in-post diagram, Note square, GIF cover. Covers and brand type only. Cinematic images and video live in look-bible, prompt-formulas, and shot-grammar.
license: MIT
compatibility: opencode
---

# Substack visual (covers and brand type only)

Scope changed 2026-12-01. The noir and comic workflow, buyer-type visual mapping, and video workflow are archived in references/noir-and-buyer-era-original.md. This skill now owns flat vector editorial covers, diagrams, Note squares, the logo set, and brand type. Photoreal cinematic stills and video are made by the local lane.

## 1. Brand lock (never break)
Palette:
- Pure Black #000000 canvas. Dark Navy #0A0328 card fill. White #FFFFFF headline text. Muted Gray #D0D2D8 body. Electric Purple #7D12FF accent.
- Logo blend vertical: top #2D0798 to bottom #7C11FD (mids #460ABA, #500CC5, #590DD1, #6A0FE8).
- Alert #E51736 for risk badges only. Gold sparingly, never in the EMPIRE wordmark.

Type:
- Logo and headlines: Protest Guerrilla Regular 400, all caps for EMPIRE, forward slant only, letter-spacing 2. Source assets/fonts/ProtestGuerrilla-Regular.ttf (OFL, keep OFL-Protest-Guerrilla.txt with it). No synthetic italic. Do not ship fallback rendering.
- Slant: tops of letters sit RIGHT of bottoms. SVG skewX(-12) as a centered group wrapper: transform="translate(500,150) skewX(-12) translate(-500,-150)". skewX(+12) is wrong. In PIL AFFINE the matrix needs the inverse sign: (1, -tan_a, tan_a*H/2, 0, 1, 0) with tan_a = tan(-12deg). Verify every render against reference-jmoverse-v1.png.
- Display and labels: Montserrat Bold 700 or 800 uppercase, wide tracking, fallback Arial Black. Body: Montserrat 400 to 600. Never Protest Guerrilla for body copy. No serif for EMPIRE visuals. Never Inter for premium surfaces.
- Carter One banned. The Last Shuriken banned for new work.

Logo files in ./assets/: empire-logo.svg (gradient, primary), empire-logo-white.svg (on busy photo), empire-logo.png and empire-logo-white.png (masters), empire-logo-256.png (Substack publication logo), empire-banner-1100x220.png. References (do not edit): reference-jared-moss-primary.jpg, reference-jared-moss-inverted.png, reference-jmoverse-v1.png.
Logo rules: word EMPIRE only. Clear space equals the height of the letter E. Minimum 120px wide for headers. Never stretch, recolor, outline, or put the gradient version on a busy photo without a dark scrim, use white there. No em dash character in any text. No emojis.

## 2. Outputs
A. Header hero 1456x816, 16:9, JPG under 500 KB. Black canvas, one central metaphor, title max 8 words left of center, EMPIRE gradient wordmark bottom right at 8 percent canvas height only when EMPIRE_CTA_MODE is soft or full and the piece carries an EMPIRE line, otherwise a plain Protest Guerrilla Legacy Builder title with no wordmark. Safe zone: all critical text inside the center 345x195 of a 1200x630 export.
B. In-post diagram 1200x1500, 4:5, under 800 KB. One mechanism only, large labels, takeaway box under 10 words.
C. Note square 1080x1080, under 600 KB. Hook top, 3 bullets or A B C middle, punch line bottom.
D. GIF cover, 3 second seamless loop under 2 MB, first frame equals the static header. Motion: subtle pulse or slow push-in only.

Style suffix for any generated cover art: flat vector editorial, pure black #000000 background, navy #0A0328 cards, purple #7D12FF accents, white Montserrat bold type, clean architectural grid, high contrast, no photo grain, no serif, no emoji, no stock handshake.

## 3. Cover workflow (cloud and local)
1. Copy assets/cover-template.svg to drafts/YYYY-MM-DD/cover.svg with the week hook text.
2. Render cover.png with python3 scripts/render-cover.py.
3. Verify slant and spacing against the reference logo. Never ship fallback fonts.

## 4. QA before ship
- Safe zone and 240px thumbnail legibility. - White on black contrast above 12:1, #7C11FD never for small body text. - Size limits met. - Brand tokens exact, Protest Guerrilla forward slant. - No serif, emoji, or em dash. - Trust pass: one real number, place, or source, no invented stats. - CTA pass matches EMPIRE_CTA_MODE. - Mobile preview, no edge text cut.
