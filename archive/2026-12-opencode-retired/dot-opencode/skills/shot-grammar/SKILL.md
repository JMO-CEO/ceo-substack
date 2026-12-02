---
name: shot-grammar
description: >
  Camera, lens, light, and continuity vocabulary for AI image and video prompts: shot sizes, moves with speed and duration, light source and direction, one-move rule, image-to-video rule, and stitching rules. Use when writing a shot list or any generator prompt.
license: MIT
compatibility: opencode
---

# Shot grammar

## Core rules (proven across Runway, Veo, Kling, Seedance guidance)
1. Name the move, the speed, and the duration. Example: steady push-in over 6 seconds.
2. ONE camera move per clip. Stacked moves cause drift.
3. Separate camera motion from subject motion. The camera tracks, the subject walks.
4. Always name lens, light source, and direction. "35mm, single practical from camera left" beats "cinematic".
5. State the purpose: what the move reveals.
6. Image to video: the image fixes the look, the prompt directs motion only. Do not re-describe the image.
7. Locked-off needs an explicit "static, no camera move" or models add drift.
8. Describe travel as a trajectory: direction, distance, duration, start pose, end pose.
9. For continuous POV state what the camera is NOT doing: no cuts, no zoom, never breaking the viewpoint.

## Shot sizes
Extreme close-up (eyes, a key), close-up (face), medium close-up (head and shoulders), medium (waist up), full, wide or establishing, profile, macro (object detail), over-the-shoulder, first-person POV.

## Moves
Push in, pull back, pan, tilt, track or follow, orbit, locked-off, crane up or down, dolly zoom, whip pan, one-take. Handheld intensity: intimate (barely breathes), documentary (natural sway), chaotic (avoid for this brand).

## Lens and emotion
24mm isolation or scale. 35mm human default. 50mm intimacy. 85mm longing or decision. 100mm macro for objects. Wide plus low camera equals scale. Long lens plus shallow focus equals privacy.

## Light vocabulary
Key, fill, rim, practical, motivated, hard versus soft, high-key versus low-key, color temperature (tungsten warm, daylight neutral, blue hour cool), direction (camera left, camera right, backlit, top, under), haze, window light, golden hour, alpenglow.

## Continuity for stitched shots
- Match screen direction across cuts. Keep eyelines consistent. Do not cross the line without a cutaway.
- Match light direction and grade temperature per the look-bible ramp.
- Chain shots inside a scene from the previous shot's last frame. Use planned keyframes across hard scene changes.
- Cut on motion. Match cut on a shape or object (key to door handle).
- Beat budget: about 3 strong beats per generation. Beats over 2.5 seconds each are safer.

## Duration rules of thumb
4 to 8 seconds per Note shot. Longer clips drift. Generate 4 seconds and trim if the motion lands early.
