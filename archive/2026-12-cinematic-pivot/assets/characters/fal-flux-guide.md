# FAL Flux runbook for beginners (text to image only, no code)

You are on fal.ai. You will use the Flux text to image model with the prompts in flux-pack.md. No reference photos on this path. Faceless hero by design.

## Part 1: Run F04 first (15 minutes)

Step 1: Go to fal.ai and log in.
Step 2: In the top search bar type `flux dev` and open the model named `fal-ai/flux-dev`. Use dev, not schnell. Dev holds ink lines better.
Step 3: On the model page find the prompt box. Copy the full F04 block from flux-pack.md, starting at `High contrast black and white` through `no vices of any kind`. Paste it in.
Step 4: Set image size to square. Look for Aspect or Image Size and pick `1:1` or `1024x1024`.
Step 5: Set Steps to 30. Set Guidance to 3.5. Leave everything else default. Turn off any style preset or LoRA slot.
Step 6: Press Generate or Run. Wait about 30 to 60 seconds.
Step 7: You get back 1 to 4 images. Click the best one to enlarge. Check these five things:
1. Envelope small and yellow in one extended hand.
2. Purple thin on collar plus seams, not outlining the whole body.
3. No text, no logo, no letters anywhere.
4. Snow visible, feet in frame.
5. No hat, gray hair visible from behind.
Step 8: Download the winner. Name it exactly `F04-flux.jpg`. Put it in `assets/characters/` next to the Gemini files.
Step 9: If it fails (baked text, orange wash, hat), change nothing except rerun once with the same prompt. Flux rolls dice each run. One rerun max. Keep the better of the two and move on.

## Part 2: Run the rest in this order

Step 10: Run F03, then F05. Same settings, square 1:1. Save as `F03-flux.jpg` and `F05-flux.jpg`.
Step 11: Run F06, then F07. Same settings. Save with matching names.
Step 12: Run F01, then F02. Same settings. Save with matching names.
Step 13: Run F08 last. Change size to `16:9` or `1344x768`. Save as `F08-flux.jpg`.
Step 14: Tell me when the files are in the folder and I will score all 8 on the 5 rubric.

## Part 3: What the mask pass is (plain words)

The mask pass is a color cleanup step after generation. You do not reprompt. You paint the fix only where needed.

Think of it like this: generation bakes the drawing. The mask pass is a transparent sheet laid over the drawing with holes cut only over the spots you want to change. Purple changes go through the coat hole only. Skin never gets touched because it has no hole.

Beginner method with Photopea (free, runs in browser, no install):
Step 1: Go to photopea.com. Open your downloaded panel.
Step 2: Zoom to the coat lining. Use Select plus Magic Wand, click the purple glow, feather 2px.
Step 3: Add Hue Saturation adjustment. Narrow the purple until it is thin. If the glow is too wide, erase the outer half with a soft eraser at 50 percent.
Step 4: For a gold envelope that fills too bright, select the envelope face only, drop Saturation to minus 40 and Brightness to minus 10. The rim stays gold, the face goes muted tan.
Step 5: Export as JPG at quality 85. Keep under 600KB for Notes.

Advanced method later: SAM 2 auto masks the coat plus envelope plus tie across frames so the same fix repeats weekly. Skip this until weekly production starts. Photopea covers the test phase.

## Part 4: Rules that save budget

- Same prompt on every model. Never reword between Flux and Gemini. You test the model.
- One rerun max per panel. Further wording churn wastes credits after two tries.
- Ship at 20 of 25. Perfect is the enemy of locked.
- Never attach hero photos on the Flux faceless path. Likeness work is a separate FAL path with face-lock.md rules only.
