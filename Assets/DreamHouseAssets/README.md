# Dream House Builder — procedural starter asset pack

Extract this directory into the Unity project at `Assets/DreamHouseAssets/`. This archive contains actual binary GLB geometry, PNG textures and interface images, and PCM WAV audio. It is an asset library, not a Unity game or APK.

## Integration
- Read Documentation/asset_manifest.json for the names and paths. Use the existing master development prompt alongside ANTIGRAVITY_ASSET_INSTRUCTIONS.txt.
- Import GLB models with a Unity-compatible glTF importer (for example glTFast, after verifying compatibility with the installed Unity version). GLB is not a guaranteed native Unity import format. Models are authored in metres, Y-up, with multiple independently named geometry nodes when applicable. Verify axes, pivots, materials, mesh normals, collider shapes and scale in the actual scene. Vertex/face colors are included; assign URP materials and textures as appropriate. UV unwrapping and rigging are not supplied for most models; use generated UVs or triplanar shaders where needed.
- Textures: albedo uses sRGB, normal maps must be imported as Normal Map, metallic and roughness are linear. Unity URP Lit uses smoothness (1 minus roughness); pack maps to the selected shader's channel conventions. These are procedural surface approximations, not scanned PBR materials.
- Import UI/Icons as Sprite (2D and UI). Store previews are stylized orthographic renders of the supplied geometry. Branding is original geometric artwork, not actual gameplay imagery.
- WAV clips are mono 44.1 kHz PCM, synthesized rather than recorded. Configure spatial audio and loop points; test seams before looping. No music or voice recordings are included.
- Create prefabs with colliders, gameplay components, interaction anchors and moving-part pivots. The static multipart models do not contain animation clips. The worker proxy is not rigged or skinned. Use procedural animation or replace with a licensed rigged character.
- Do not present concept art as gameplay screenshots. Capture real game screenshots for Uptodown after testing.

## Scope
This pack covers the main construction categories with mobile-friendly starter geometry, but does not guarantee every variant in the master specification. It requires visual refinement, gameplay implementation, Unity import testing and Android device testing. See Documentation/MISSING_ASSETS.md. No external services or third-party downloaded assets were used to create this pack.
