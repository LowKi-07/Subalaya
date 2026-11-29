# Subalaya: notes for Claude

An interactive Three.js walkthrough of the owner's two-storey house (ground-floor house with open parking, plus Flat A and Flat B on the first floor, and a roof terrace). It's a plain static site with no build step.

## Workflow
- Every push to `main` deploys to https://subalaya.vercel.app. The owner checks changes on their iPhone, so keep it working on phones: touch controls, about 150 draw calls, and `?noao` for slow devices.
- This repo is the only home of the project. **Never use the `backstage` repo for it.** That's an unrelated app.
- Before pushing, load the page in Playwright and look at screenshots of what changed. `walkthrough.look(x, z, h, yaw, pitch)` and `walkthrough.teleport(i)` in the console move the camera.
- Push only what was asked. Explain changes in plain language, because the owner isn't a developer.

## Code map
- `main.js` holds the house, furniture, lighting, controls and UI. Walls are `wall(lvl, dir, c, a, b, t, ops, ext, accent)` in plan-image pixels; `X()` and `Z()` convert pixels to feet (17.2 px per ft; the first floor is offset 665 px in the image). Rooms are in `ROOM_DEFS`.
- `cars.js` builds the procedural cars, `houses.js` the neighbouring houses, trees and street lights, and `sky.js` the painted night sky.
- Assets are in `models/` (GLB, meshopt), with floor textures and the HDR sky in `textures/`. Credits are in the README.
- `tools/` holds the Blender pipeline (export, bake, denoise, render, make_blend). `blender/Subalaya.blend` is the whole house for Blender.

## Decisions the owner made (keep them)
- The start view is across the street, facing the front elevation. The front is a full-width black bar gate, with the left leaf open in line with the main door. There's no car on the path to the door.
- Two cars, both black. Stairs are open underneath on three pillars, with smooth sloped soffits.
- The ground-floor main door is a single door.
- Kitchens (ground floor and Flat A) are semi-open: a serving-hatch wall painted **beige** (not blue), no wooden frame on the doorway, the counter and sink under the hatch, a rear window, a corner walnut shelf, and no side window above the hob. There are no dining tables in the kitchens.
- L-sofas sit near the kitchen, with no armchairs in the living rooms. The first floor mirrors the ground-floor living-room changes.
- The first-floor lobby has two wide windows, and the left neighbour is single-storey so they see sky. No skirting strips.
- Interior style: warm neutral walls, dark walnut woodwork, light oak bedroom floors, and Poly Haven patio tiles in the halls and kitchens. Lighting stays subtle.
- Plants are the owner's ZZ and banana plant models. Ceiling fans are the owner's Crompton fan.
- The Rooms menu groups are Ground Floor, First Floor · Flat A, First Floor · Flat B, and Roof. The roof terrace has a stair room and a clothes-drying shed.

## Open issues
- Baked Blender lighting (`baked/`, off by default; `?bake` turns it on) still shows seams where wall boxes meet. A clean bake needs walls rebuilt as continuous meshes.
- The banana plant uses the Sketchfab Standard licence, which doesn't allow redistributing the file. Keep the repo private or replace the model.
- For final photoreal renders, the owner uses Blender on their Mac (GPU) through MCP for Blender, from Claude Desktop or Claude Code on the Mac. Cloud sessions can't reach it.
