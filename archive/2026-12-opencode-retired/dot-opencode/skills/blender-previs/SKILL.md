---
name: blender-previs
description: >
  Blender virtual backlot and previs workflow for AI video: building sets from Jared's photos (blockout, photo projection, Gaussian splat), camera rig conventions, clay and depth pass recipes, first and last frame export, file layout, photo intake spec, and Blender MCP rules. Use whenever a shot needs a controlled camera, a consistent room, or a reference frame.
license: MIT
compatibility: opencode
---

# Blender previs

Blender is in the pipeline from the outset, local only. It gives consistent places and controlled cameras. It does not hand its camera to a video model: it delivers reference frames you attach to the model. Generated motion stays inside the video model.

## Preflight
1. Open Blender, 3D Viewport sidebar, MCP for Blender, Connect to MCP server (localhost:9876).
2. get_addon_status then get_scene_info. Record the Blender version. 5.3 or newer is required for generate_gaussian_world. The NVIDIA reference workflow used 4.5 LTS.
3. If the connection fails, stop and write the blender-brief.md saying Blender is offline plus what each shot still needs.

## The backlot (v1 sets, source: Jared's own photos)
| Set | Used by | Best method |
|---|---|---|
| Heber City office, exterior and interior | Wed door, Thu guide | Blockout from photos and measurements, photo projection for details |
| Valley road at dawn | Mon, Tue | Splat or photo plates plus a modeled road and car interior |
| Park City (Main Street and surroundings) | Fri | Splat or photo plates |
| Ridge and valley vista | Fri | Photo plate plus HDRI light match |
| Gym | optional | Blockout, Poly Haven assets |
Removed: law office hallway, glass office.

## Three build methods
1. Blockout from photos and measurements. Model the room or building to scale in metres, ground at z=0, then texture from the photos. Full camera freedom, clean clay and depth passes. Best for the Heber office.
2. Camera-matched photo projection. Project a photo onto simple geometry. Free, good for push-ins and small parallax, breaks on large camera moves.
3. Gaussian splat (generate_gaussian_world). Accepts one image path, a folder of up to 4 images of one place in order around it, or a 360 panorama. Photoreal capture, not editable meshes, costs money or a monthly generation, takes about 5 minutes, needs Blender 5.3 or newer. Camera moves near the original viewpoints hold up best. Ask Jared before each call and quote the cost.
Fill with search_assets and import_asset (Poly Haven CC0 HDRIs, textures, models; Sketchfab and Poly Pizza as needed). generate_3d makes one object per call and costs money. generate_image and generate_video inside Blender are off in phase 1.

## Photo intake spec (per location, store in blender/photos/<location>, gitignored)
- 1 wide establishing shot.
- 4 shots going around the space in order, about 90 degrees apart, the first is the front.
- A phone panorama if possible.
- Exteriors at dawn, midday, and dusk.
- Close-ups of textures: desk, window, stone, wood, door.
- A few measurements: wall widths and heights, door height, ceiling height.
- No people, documents, screens, license plates, or client names. Photos sent to a splat generator go to a third party, ask Jared first.

## Camera rig conventions
- Full-frame sensor 36mm width. Lens from the shot list (24, 35, 50, 85, 100).
- Resolution 1080x1920 for 9:16, 1920x1080 for 16:9. 24 fps.
- Camera height from the shot list, in metres. One move per shot, keyframed over the exact duration, one timeline marker per shot bound to its camera.
- Name cameras SHOT_<n>_<beat>.

## Render recipes
- Clay: neutral gray material override, soft three-point light, EEVEE or Workbench. The result is deliberately plain, it is pure motion and composition information.
- Depth: enable the Z pass in View Layer, normalize in the Compositor with a Map Range node, save 16-bit if possible. A gray render is not a depth map, and not every video model accepts depth. State clearly in blender-brief.md whether the target tool accepts depth. Otherwise label it a composition reference.
- First and last frame: render the camera at the first and last frame of the move, with final look (light matched to the look-bible), for use as start_image and end_image.
- Outline or pose passes only if the chosen route accepts them (ComfyUI Wan VACE can take depth, outline, or pose control).
Save to blender/renders/YYYY-MM-DD as SHOT_<n>_clay.png, SHOT_<n>_depth.png, SHOT_<n>_first.png, SHOT_<n>_last.png.

## Verification (always use look)
Check: the camera moves in the intended direction, the subject sits in the intended part of the frame, foreground objects pass in the right order, scale looks right, light matches the look-bible. In generated video later, check for room scale drift and facial drift on close passes.

## MCP rules (from the Blender MCP server)
- Look shader nodes up by node type, never by name (names are localized).
- Never hardcode enum identifiers, read them. Assign render engine inside try/except TypeError and read the valid list.
- Material color goes on shader node inputs, not diffuse_color.
- Imported and generated models arrive at arbitrary scale: use the reported world_bounding_box, size to metres, put them on the ground.
- Use look as much as needed, with a small max_size to keep sessions cheap.

## Files
blender/sets/<name>.blend (reused weekly), blender/renders/ (gitignored), blender/photos/ (gitignored), drafts/YYYY-MM-DD/blender-brief.md (committed, text only).

## Reference workflows to read when building the pipeline
NVIDIA local workflow (Blender, ComfyUI, FLUX.1 keyframes, LTX): https://www.nvidia.com/en-ph/geforce/news/rtx-ai-video-generation-guide
Clay render as motion source: https://fal.ai/blog/from-clay-3d-render-to-a-real-action-short-a-3d-to-ai-pipeline-with-total-control
Blender to ComfyUI with Wan VACE start and end frames: https://www.runcomfy.com/comfyui-workflows/blender-to-comfyui-ai-renderer-2-0-workflow-cinematic-video-output
