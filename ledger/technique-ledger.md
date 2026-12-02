# Technique ledger

Written by technique-scout. Proposals only. A human applies approved entries to skills. Tier: 1 official, 2 independent, 3 vendor or social (leads only). Confidence: high, medium, low. Tested: N until takes.csv proves it (take scoring 4 or above).

Entry format:
```
### YYYY-MM-DD | lane | one-sentence claim
Source: URL | Tier: n | Confidence: x | Tested: N
Changes: skill file | Proposed change: ...
```

## Seed entries, 2026-12-01 (from the strategy and build sessions)

### 2026-12-01 | video models | Krea lists Seedance 2.5 as the default choice for most video, with Kling 4.0, Veo 3.1, Wan 3.0, MiniMax H3 Max, LTX-2.5, Flux 3 Video, Grok Imagine 1.5, Runway Gen-4.5 also available
Source: Krea list_models via MCP | Tier: 1 for availability | Confidence: high | Tested: N
Changes: skills/model-profiles | Proposed change: none, already recorded. Run the bake-off to replace UNTESTED flags.

### 2026-12-01 | identity | Seedance through Krea blocks uploads of realistic human faces, so Jared's face cannot be a Seedance reference
Source: Krea get_prompting_guide bytedance/seedance-2-5 | Tier: 1 | Confidence: high | Tested: N
Changes: skills/character-lock | Proposed change: already recorded. Face-light staging is the default until a route is proven.

### 2026-12-01 | prompting | Seedance 2.5 commits to about 3 strongly distinct beats per generation. Unstaged HARD CUT renders as a morph. Words like slow, gentle, soft trigger slow motion
Source: Krea get_prompting_guide bytedance/seedance-2-5 | Tier: 1 | Confidence: high | Tested: N
Changes: skills/prompt-formulas, shot-grammar | Proposed change: already recorded.

### 2026-12-01 | prompting | Kling 3.0 multi_prompt allows up to 6 shots, 512 characters per segment, 15 seconds total, generate_audio must be true for sound
Source: Krea get_prompting_guide kling/kling-3.0 | Tier: 1 | Confidence: high | Tested: N
Changes: skills/model-profiles | Proposed change: already recorded.

### 2026-12-01 | blender | Blender can supply layout, clay, and depth reference frames at chosen camera angles, but the video model does not receive Blender's animated camera. A gray render is not a depth map
Source: https://www.nvidia.com/en-ph/geforce/news/rtx-ai-video-generation-guide and https://www.runcomfy.com/comfyui-workflows/blender-to-comfyui-ai-renderer-2-0-workflow-cinematic-video-output | Tier: 2 | Confidence: medium | Tested: N
Changes: skills/blender-previs | Proposed change: already recorded. Test one first-and-last-frame shot in week 1.

### 2026-12-01 | blender | A clay render built with cameras bound to timeline markers can serve as pure motion information for a 3D to AI pipeline
Source: https://fal.ai/blog/from-clay-3d-render-to-a-real-action-short-a-3d-to-ai-pipeline-with-total-control | Tier: 2 | Confidence: medium | Tested: N
Changes: skills/blender-previs | Proposed change: already recorded.

### 2026-12-01 | platform | Meta requires labeling photorealistic video and realistic audio made with AI. Still images are exempt. Meta may auto-label detected AI content
Source: https://www.meta.com/en-gb/help/artificial-intelligence/1783222608822690/ | Tier: 1 | Confidence: high | Tested: N
Changes: skills/platform-specs, post-editor | Proposed change: already recorded.

### 2026-12-01 | platform | Instagram renamed the AI creator label to AI-generated profile and limits reach for undisclosed AI profiles (secondary coverage)
Source: https://techcrunch.com/2026/08/31/instagram-puts-new-limits-on-undisclosed-ai-profiles/ | Tier: 2 | Confidence: low | Tested: N
Changes: skills/platform-specs | Proposed change: confirm with Instagram help center before relying on it.

### 2026-12-01 | substack | Video Notes work best at 9:16 and video posts at 16:9 (third-party guide)
Source: https://www.kapwing.com/resources/substack-video-guide-monetization-how-to-post-and-aspect-ratios/ | Tier: 3 | Confidence: low | Tested: N
Changes: skills/platform-specs | Proposed change: confirm with Substack help center.

## Weekly entries
(technique-scout appends below, newest first)
