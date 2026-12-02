---
name: prompt-formulas
description: >
  Image and video prompt formulas, the prompt-pack template, chaining commands, and a worked example for Legacy Builder cinematic shots. Use when writing prompt-pack.md or any generator prompt.
license: MIT
compatibility: opencode
---

# Prompt formulas

All prompts are paste-ready plain text. No brand words, no words or numbers to render, no logos. Colors by name or hex only where the model accepts it. Pair with look-bible, shot-grammar, model-profiles.

## Image formula (anchor still)
[Shot size] of [subject and wardrobe], [one action], [set and time of day], [lens in mm and aperture feel], [light source and direction and color temperature], [grade words from look-bible], [composition: thirds, depth layers, framing for 9:16], [realism cues: skin texture, fabric, fine grain], [one purple accent source], [aspect ratio].
Constraint tail: no text, no words, no letters, no numbers, no logos, no signs, no readable screens, no plastic skin, no extra fingers, no cartoon, no illustration, no smoking, no alcohol.

## Video formula, Seedance style (single continuous shot)
Style and look line. References with roles (@Image1 as the first frame, @Image2 camera composition). Action in time segments with positional travel. Camera: shot size, ONE move, speed, duration, lens. Light line (source, direction, no god rays, no lens flare). Audio line (diegetic only unless music is planned). Constraints tail restating style, motion, light, audio, and asset roles.

## Video formula, Kling style (multi_prompt storyboard)
Segment per shot, max 512 characters each, total at most 15 seconds. Repeat the character description verbatim in every segment. One framing, one camera behavior, at most one dialogue beat per segment. Turn generate_audio on only if sound or dialogue is wanted.

## Image to video rule
The still locks look. The video prompt describes only how the scene evolves: subject motion, camera motion, environment motion, sound. Do not re-describe the still.

## Chaining shots inside a scene
ffmpeg -sseof -1 -i shot-raw.mp4 -update 1 -frames:v 1 -q:v 2 shot-last.png
Use the extracted frame as the next start image. Use planned keyframes across hard scene changes. Check cuts with ffmpeg -i out.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null -

## Prompt pack template (one block per shot)
```
## Shot N, [Day], [Beat]
Pairs with: note-N.md
On screen: [hero POV / guide Jared / younger Jared], face status: [hidden / far / route name]
Set: [backlot set], references: [file names from blender-brief.md with role]

### Anchor still
Model: [name]    Aspect: [9:16]    Settings: [..]
Prompt: [..]

### Video prompt A, [model]
Duration: [..]  Aspect: [..]  Mode/Resolution: [..]  Audio: [on/off]
Prompt: [..]
Constraint tail: [..]

### Video prompt B, [alternate model]
[same fields]

### After generation
takes.csv row: [date, shot_id, tool, model, prompt_id, settings]
Chain: [next shot starts from last frame? yes/no]
```

## Worked example: Tuesday, The Walk-in, Drive Home (face hidden)
Anchor still, 9:16: Over-the-shoulder medium close shot from the back seat angle of a man in a dark suit with loosened tie driving a car at dawn on a two-lane valley road, mountains in the distance with a magenta-purple band on the horizon, 35mm lens, shallow depth of field, window light from camera left, dash glow as the only warm practical, cool blue-gray grade, navy shadows, natural skin texture on the neck and ear, fine film grain, subject in the right third, no text, no words, no logos, no readable screens, no plastic skin, no cartoon.
Video (Seedance style): Style: photoreal cinematic drama, natural film grain, cool desaturated grade. @Image1 as the first frame. 0 to 4s: the man keeps both hands on the wheel, his shoulders drop one inch as he exhales, the road bends left through the valley. 4 to 7s: his right hand slowly reaches to the turn signal and clicks it, his head turns slightly toward the window. Camera: steady push-in over 7 seconds from over-the-shoulder medium close toward the side window reflection, 35mm. Light: window light from camera left, dash glow, no god rays, no lens flare. Audio: engine hum, tire on asphalt, turn signal tick, no music. Constraints: one continuous shot, no cuts, no zoom, face never shown, no text or logos, smooth natural realtime motion.
