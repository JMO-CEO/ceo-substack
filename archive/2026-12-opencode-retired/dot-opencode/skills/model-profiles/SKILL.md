---
name: model-profiles
description: >
  Per-model facts, prompt formulas, limits, and known failures for the AI image and video models Jared uses by hand. Verified entries cite the Krea prompting guides. Use before writing any model-specific prompt. Maintained by technique-scout proposals and human approval.
license: MIT
compatibility: opencode
---

# Model profiles

Snapshot date: 2026-12-01. Source of model ids and descriptions: Krea list_models. Source of the Seedance and Kling rules: Krea get_prompting_guide (tier 1 for how the model behaves through Krea). Anything marked UNTESTED has no takes yet. Phase 1 prompts are paste-ready plain text for each model's own web UI. Krea field names are listed so phase 2 can run through the Krea MCP.

Status key: VERIFIED (official or Krea guide), VENDOR (vendor or affiliate claim), UNTESTED (no take in takes.csv).

## Video models

### Seedance 2.5 (bytedance/seedance-2-5) and Flash
- Krea default recommendation for most video generations. 4 to 30 second clips, 480p 720p 1080p (confirm live schema), native audio. VERIFIED.
- References: up to 30 images, 10 videos, 10 audio, 50 total. Seedance 2.0: 9 images, 3 videos, 3 audio, 12 total. VERIFIED.
- HARD CONSTRAINT: no realistic human faces in uploaded images or videos, the system blocks them. This blocks Jared's face as a reference. See character-lock. VERIFIED.
- @ reference roles in the prompt (first frame, last frame, character, scene, camera movement, action, rhythm, BGM). Krea fields: start_image, end_image, reference_images, reference_videos, reference_audios. end_image and reference_images are mutually exclusive. VERIFIED.
- Formula: Subject and setup + scene + action + camera + timing + transitions + audio + style. Time-segment prompts for 10 seconds or more. VERIFIED.
- Avoid the words slow, gentle, soft, slow motion unless deliberate, models turn them into slow-mo. Use smooth, steady, fluid, natural realtime, controlled. For deliberate slow-mo use a controlled ramp inside the action line. VERIFIED.
- About 3 strongly distinct beats per generation. Keep beats under 2.5 seconds if you want more. Fully staged cuts with time ranges land as cuts, unstaged HARD CUT morphs. VERIFIED.
- Positional travel: describe direction, distance, duration, start pose, end pose, camera framing. VERIFIED.
- Lighting: name the source and ban god rays and lens flare explicitly when not wanted. VERIFIED.
- Add a Constraints tail that restates style, motion, light, audio, and asset roles. VERIFIED.
- The start image is the quality ceiling. VERIFIED.
- Empty completed result is a content-filter refusal. Retry once with proper nouns and brand text removed. VERIFIED.

### Kling 3.0 (kling/kling-3.0)
- 3 to 15 seconds, native audio (generate_audio must be true), mode std pro 4k, aspect 16:9 or 9:16, up to 6 shots via multi_prompt (each segment max 512 characters, total at most 15 seconds), plain prompt max 2500 characters. VERIFIED.
- Think in shots, not clips. Anchor subjects early and repeat the exact description in every segment. VERIFIED.
- Image to video: lock first, then move. Do not re-describe the start image. VERIFIED.
- end_image is a destination, keep it within plausible story time or drop it and chain from the last frame. VERIFIED.
- Dialogue format: action sentence then [Character label, tone]: "line". Pronoun labels break assignment. VERIFIED.
- Kling accepted for identity from a start image in vendor guides. Whether Jared's face is accepted is UNTESTED.

### Kling 4.0 (kling/kling-4) and Flash
- Krea description: up to 30 seconds in native 4K with 10-bit HDR. Flash up to 20 seconds at 720p. No Krea prompting guide exists. UNTESTED. Use Kling 3.0 rules as the starting point.

### Veo 3.1 (google/veo-3.1, fast, lite)
- Krea description: best video model, highest quality with audio. Vendor reviews rate it best for cinematic realism, native audio, and reference adherence. VENDOR, UNTESTED.
- Use first and last frame and structured prompts. Test face handling with a start image of Jared before relying on it.

### Others on Krea (all UNTESTED)
- Runway Gen-4.5 (runway/gen-4.5): frontier text-to-video, vendor reviews cite camera control.
- Wan 3.0 and Prime (alibaba/wan-3.0): 30 second clips, native audio, image video audio references. Wan 2.1 supports LoRA (relevant to a personal likeness route).
- MiniMax H3 Max (minimax/h3-max) and a camera controls variant (minimax/h3-max-camera-controls): camera control and references.
- LTX-2.5 Pro and Fast (lightricks): 20 second clips up to 4K, audio. The NVIDIA Blender workflow used LTX-2.3.
- Flux 3 Video (black-forest-labs/flux-3-video): up to 20 seconds with synchronized sound. Flux Video Edit edits a clip by text.
- Grok Imagine 1.5 (xai/grok-video-1.5): text and image to video with native audio.

## Image models (anchor stills, reference frames, edits)
UNTESTED unless noted.
- Krea 2 Large (krea/krea-2/large): best for expressive photorealism.
- Nano Banana Pro (google/nano-banana-pro) and 2.1: Google, strong general quality and edits. Note the 2026-09-22 lesson: Gemini refuses real-face transfer.
- Seedream 5.5 (bytedance/seedream-5-5): sharper realism and consistent edits. Seedream 5 Pro: precise editing control.
- GPT Image 2.6 (openai/gpt-image-2.6-flare): strong at editing.
- Flux Kontext Dev (bfl/flux-1-kontext-dev) and Flux.1 Dev (best for LoRAs): the likely route for a personal likeness LoRA.
- Runway Gen-4 Image: cinematic images with references.
- Kling Image 4.0: up to 8K with image references.
- Qwen Image 2.1: identity-safe edits. Qwen Image 3: dense layouts with legible text.
- Ideogram 4.6: aesthetic, up to 4K, up to five image references.
- Luma UNI-1: reasoning image model for prompt-faithful text to image.

## Bake-off protocol (phase 1, one week)
Three test shots chosen from this week's shot list: one hero POV (no face), one guide medium with face hidden or far, one object macro. Run each through 3 to 4 video models using the same anchor still and a model-formula prompt. Score with video-qa-rubric into takes/takes.csv. Run the face-route matrix in character-lock in parallel. Output: a ranked shot-type to model table that replaces the UNTESTED flags above.

## Default shot-type routing until the bake-off finishes
- Hero POV and vistas: Veo 3.1 or Seedance 2.5.
- Multi-shot sequence with a consistent character: Kling 3.0 multi_prompt or Seedance 2.5 with references (face hidden).
- Object macro: Seedance 2.5 or Veo 3.1.
- Camera-controlled reference-driven shots from Blender frames: Seedance 2.5 first and last frame, Wan 3.0 or Runway Gen-4.5 as alternates.
