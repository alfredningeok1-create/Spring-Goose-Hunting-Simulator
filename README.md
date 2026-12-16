# Spring Goose Hunting Simulator

A standalone Three.js browser prototype for a spring snow-goose hunting game. The environment intentionally stays snow-covered throughout the season.

## Current prototype

- Snow-covered open terrain, distant drifts, frozen ponds, and spruce silhouettes
- First-person movement and mouse-look
- Rideable snowmobile with equipment sled
- Shovel interaction for digging a snow blind
- Individually placeable goose decoys
- Goose caller that attracts nearby flocks
- Multiple flocks of animated snow geese / Canada-style geese
- Basic shotgun firing, ammunition count, reload, and flock reaction

## Run locally

This project uses browser ES modules and imports Three.js from jsDelivr. Serve the repository with any static web server; for example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Controls

- WASD: move
- Mouse: look around
- Shift: sprint
- E: mount / dismount snowmobile
- 1: shovel
- 2: decoys
- 3: goose caller
- 4: shotgun
- Left click: use selected equipment
- C: call geese
- R: reload
- H: hide prompt when near a sufficiently deep blind

## Next development milestones

1. Improve goose species models, flock formations, flight paths, and landing behavior.
2. Add realistic decoy spread placement, snow-pit concealment, and caller response logic.
3. Add shotgun aiming, hit feedback, harvest flow, and equipment inventory.
4. Improve snowmobile handling, snow tracks, sound, weather, and lighting.
5. Add multiplayer and a deployment workflow.
