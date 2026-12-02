---
name: character-lock
description: >
  Jared Moss likeness lock for photoreal AI shots: canon description, reference photo capture protocol, the face-route ladder, the tool-by-tool face test matrix, wardrobe and age handling, and consent and label rules. Use before any shot with Jared on screen.
license: MIT
compatibility: opencode
---

# Character lock

## Canon (from the hero photo on jaredmoss.com)
Man near 50, short gray-flecked hair combed back, trimmed salt and pepper goatee, no hat. Younger self at about 40: same face and bone structure, slightly darker hair, goatee darker, dark suit, tie loosened.
Only Jared's likeness is ever used. No real person other than Jared is depicted. The senior partner is never shown.

## The constraint (read first)
- Seedance via Krea blocks uploads of realistic human faces (Krea Seedance guide).
- Gemini refuses real-face transfer regardless of intent (learned 2026-09-22).
- Other tools are UNTESTED for Jared's face. Do not assume any tool accepts it. Do not promise a face shot in a shot list until takes.csv proves a route.

## Face-route ladder (use the lowest rung that works)
A. Own-photo reference accepted by the tool (image-to-video start image, character or element reference, identity feature). Test per tool. Check each platform's terms for uploading your own likeness.
B. Personal LoRA trained on Jared's photos (Flux.1 Dev is listed as best for LoRAs, Wan 2.1 supports LoRA on Krea). Generates anchor stills, then image-to-video from the stills. Needs a training set and a verified tool path.
C. Face-light staging: back of head, over-the-shoulder, profile, silhouette, reflection, hands, far wide shots. No face route needed. This is the default for Mon, Tue, Wed, and hero POV.
D. Hybrid: Jared films a short real clip on a phone, AI or Blender supplies the environment and grade, edit composites. Highest identity fidelity, more manual work.
Guide shots (Thu) need A, B, or D for a face close-up. Until one is proven, Thu uses C: guide seen from behind or in profile at the desk, hands, over-the-shoulder.

## Test matrix (phase 1, log every cell in takes.csv)
For each tool: upload one clear front photo as start image or reference, write a simple 6 second medium close prompt, generate 2 takes. Score identity 1 to 5 with video-qa-rubric. Tools to test first: Kling 3.0 start image, Veo 3.1 first frame, Runway Gen-4.5, Wan 3.0 references, Nano Banana Pro and Seedream 5.5 image edits for stills, a LoRA route on Flux Dev. Record: accepted or blocked, identity score, drift after 6 seconds, what the tool said. Blocked is a result, not a failure.

## Reference photo capture protocol (store in assets/private, never in the repo)
Neutral soft light, plain background, no hat, no glasses unless worn on screen. 12 to 20 photos: front, three-quarter left and right, profile left and right, slight up and down, with a neutral expression, a slight smile, and a serious look, plus two upper-body shots in the guide wardrobe. Same grooming in all. A sharp face-focused crop of each, because a face-focused reference holds identity better than a full-body shot.

## Anchor keyframe protocol
1. Build one anchor still per wardrobe (guide, younger) from the best route above.
2. Lock the anchor, then generate each video shot from the anchor with image-to-video. Never regenerate the face from text in each shot.
3. Chain consecutive shots from the previous last frame.
4. Keep the same wardrobe, hair, and grooming text in every prompt of the week.

## Age and wardrobe handling
Age shifts risk identity drift. Younger Jared is shown from behind, profile, or reflection until a route holds identity through the shift. Wardrobe is fixed per look-bible.

## Hero POV protocol
The audience is the hero. Hero shots are first-person. Show a consistent dark suit sleeve and cuff. Hands only if the tool holds hands in takes. No watch or ring with readable text.

## Consent and labels
Own likeness only, consent is Jared's. Check each platform's terms before uploading a face. Label AI-generated photorealistic video on Instagram per platform-specs. Never imply a real endorsement or a real event that did not happen.

## Privacy
Raw reference photos live in assets/private, gitignored. Do not send photos to a third-party tool without Jared's yes in the session.
