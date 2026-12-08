Models used in Dig Out
======================

In use now (all CC0 / public domain, free for commercial use, no credit required):
- bram.fbx   Cowboy_Male from "Ultimate Animated Character Pack" by Quaternius
             https://opengameart.org/content/animated-characters-pack
- miner.fbx  Worker_Male from the same pack (the "Hired miner" crew)
- robot.fbx  "Animated LowPoly Robot" by Quaternius
             https://opengameart.org/content/animated-lowpoly-robot
Quaternius asks (but does not require) support at https://www.patreon.com/quaternius

Swapping in your own models (Tripo, Quaternius, Kenney, ...)
1. Put a .glb, .gltf or .fbx file in this "models" folder.
2. List it in models.json, using these names on the left:
     merchant, robot, cart, drill, gnome (the hired miners), golem
   e.g. { "merchant": "bram.fbx", "robot": "robot.fbx" }
   Anything not listed keeps the built-in model.
3. Reload the game. Each model is scaled to its height automatically
   (merchant 1.8 m, robot 1.05 m, cart 0.9 m, drill 1 m, miner 1.5 m, golem 1.7 m),
   stood on the ground and faced along +Z.

Animations: if the file has animation clips, the game plays them.
Bram plays a clip whose name ends in "Idle"; crew members play one ending in "Punch".
Only use models whose licence allows commercial use if you sell the game.
