# Technique scan prompt, weekly, LOCAL

Goal: keep the visual system ahead of AI video, image, prompting, and Blender techniques. Output is recommendations only. Never edit skills, prompts, or agents in this run. A human applies approved entries.

Budget: max 10 web calls. Standard search first, extended only when results are thin or the topic is very recent.

Source priority (use in this order, label every claim with its tier):
- Tier 1 official: model vendor docs and release notes (ByteDance and BytePlus, Google DeepMind Veo, Kuaishou Kling, Runway, MiniMax, Luma, Alibaba Wan), Krea prompting guides via the get_prompting_guide tool and list_models, Blender release notes and manual, Meta and Instagram help center, Substack help and product posts.
- Tier 2 reputable independent: NVIDIA and fal.ai engineering posts, ComfyUI and Blender community docs, named filmmaker breakdowns.
- Tier 3 vendor or affiliate blogs and social posts: use only for leads, never as the sole source.

Steps:
1. Read ledger/technique-ledger.md and the last 4 weeks of takes/takes.csv so you know what is already known and what failed in practice.
2. Scan five lanes, 2 calls each: (a) new video models or versions and their official prompt guidance, (b) image models and identity or face-reference capability, (c) camera, lighting, and grade prompting techniques, (d) Blender to AI video workflows and Blender releases, (e) Substack and Instagram video, AI label, and reach policy changes.
3. For each finding write one ledger entry using the format in ledger/technique-ledger.md: date, lane, claim in one sentence, source URL, tier, confidence (high, medium, low), tested (N until takes.csv proves it), which skill file it would change, and the proposed change.
4. Write a 5 line summary at the top of this week's section: what changed, what to test this week, what to ignore.
5. Never mark a technique adopted. Adoption happens when Jared approves and a take scores 4 or above.

Hard rules: cite every claim with a URL. Mark vendor claims as vendor claims. Never fabricate a version number. If two sources conflict, record both and mark confidence low.
