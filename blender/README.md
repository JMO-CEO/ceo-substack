# blender/ - virtual backlot

- sets/ : reusable .blend files, one per location (committed only if small, otherwise keep local).
- photos/ : Jared's source photos by location. GITIGNORED, never commit.
- renders/ : clay, depth, first-frame, last-frame renders by date. GITIGNORED.

## Start here
1. Open Blender, 3D Viewport sidebar, MCP for Blender, Connect to MCP server (port 9876).
2. Put photos in blender/photos/<location>/ per the intake spec in .claude/skills/blender-previs/SKILL.md (wide shot, 4 around, panorama, dawn midday dusk, textures, measurements, no people or documents).
3. Locations v1: heber-office, park-city, valley-road, ridge-vista, gym.
4. Run the local lane (prompts/local-lane.md). The blender-previs agent builds or reuses the set and renders reference frames.
