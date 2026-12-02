---
name: platform-specs
description: >
  Export specs, caption safe zones, and AI-label rules for Substack and Instagram video and images. Use when writing edit-plan.md, exporting clips, or checking publish readiness. Items marked VERIFY are not yet confirmed against official docs.
license: MIT
compatibility: opencode
---

# Platform specs

Snapshot 2026-12-01. Technique scout keeps this current. Anything marked VERIFY needs a check against the platform's own help page before relying on it.

## Substack
- Video Notes: 9:16 vertical. Video posts: 16:9. No borders on Notes. Source: third-party guide, VERIFY against Substack help. https://www.kapwing.com/resources/substack-video-guide-monetization-how-to-post-and-aspect-ratios/
- Video in Notes autoplays muted, so burn in captions and make the first frame readable with sound off. VERIFY.
- Substack does not accept MP4 as a cover. Ship a GIF under 2 MB for Social Preview cover, first frame equals the static header. Post MP4 vertical cuts to Notes after the article.
- Image sizes (house standard): header 1456x816 JPG under 500 KB, in-post diagram 1200x1500, Note square 1080x1080 under 600 KB.
- Substack has a built-in recording studio and a media tab feed of short video (2026 coverage). VERIFY details.
- Publish article first, wait about 90 minutes, then post the vertical cut to Notes.

## Instagram
- Reels 9:16, author at 1080x1920, subject inside the center 80 percent so UI overlays do not cover it. Length and file limits: VERIFY.
- AI label: Meta requires you to label photorealistic video and realistic-sounding audio that was digitally created or altered, including with AI. Still images are not required to be labeled. Meta may add a Made with AI or AI info label itself if it detects AI, and there may be penalties for unlabeled content when a label is required. Source: https://www.meta.com/en-gb/help/artificial-intelligence/1783222608822690/
- Account-level AI profile labeling changed in 2026 (secondary coverage, VERIFY with Instagram): https://techcrunch.com/2026/08/31/instagram-puts-new-limits-on-undisclosed-ai-profiles/
- Default: label every photorealistic AI video as AI-generated at upload.

## Caption safe zones
Burned-in captions in the lower third above the platform UI, large type, 2 lines max, high contrast, Montserrat for captions, Protest Guerrilla only for titles. Brand type is layout only.

## Master and exports
Edit at 1080x1920, 24 or 30 fps, H.264. Export 9:16 for Notes and Reel. Crop or re-author 16:9 for the article hero. Keep one master per shot in a local folder, not in the repo.

## Audio
Use room tone and diegetic sound from the model, one licensed or self-generated music cue. Note the source in the edit plan.
