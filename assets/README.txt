Character models for the 04 — Confrontation scene
==================================================

Drop rigged humanoid models here:

  vale.glb   -> Cmdr. Arin Vale (the hero)
  dann.glb   -> Mr Dann (optional; if missing, vale.glb is used for both)

Requirements
- Format: .glb or .gltf (convert .fbx with Blender: File > Import FBX, then File > Export glTF 2.0 / .glb)
- A humanoid skeleton. Mixamo rigs work as-is; most standard rigs (UE-style, Blender Rigify
  export, etc.) are detected by bone name.
- Any facing direction and any scale: the page resizes and turns the model automatically.
- Animations in the file are not needed. The page drives the bones from its own fight choreography.
- For the black visor look, pick a helmeted model with an opaque visor.

Viewing
Browsers block loading 3D model files from a double-clicked page, so serve the folder locally:

  npx serve .            (Node)    then open http://localhost:3000
  python -m http.server  (Python)  then open http://localhost:8000

Without a model, or when the page is opened by double-click, the coded astronauts are shown.
