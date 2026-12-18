# Minecraft Education tools

Supports Windows x64 **Education package 1.26.3400.0 (file 1.26.34.0)**. Open a world, then run **EducationLauncher.exe**, keeping EducationTools.dll and TerrainReader.exe beside it. Run the launcher again after each Minecraft restart. Relaunching reveals the existing menu without loading a second DLL.

- **F12:** show/hide menu.
- **F7:** toggle colored ore outlines.
- **F9:** freecam; WASD follows the camera, Space/Shift moves vertically, and the hand hides.
- **F6:** experimental local flight; servers may correct it.
- **F4:** toggle player aim lock; default range is 3 blocks. F4 is reserved for aim while the tools are loaded.

Aim lock chooses the closest loaded player's hitbox in any direction, including behind you. Distance is measured from your eye to the nearest hitbox surface. It moves the mouse left/right/up/down toward the target using fast easing, tiny smooth aim-point variation, shortest-angle turning and feedback calibration for mouse sensitivity. The controller uses a 4 ms timer (nominally 250 updates/second), with each axis capped at 6 mouse counts per update near alignment, doubled to 12 when combined yaw/pitch error exceeds 10 degrees and fractional accumulation for small corrections. Above 10 degrees of combined yaw/pitch error, correction gain and speed limits double. At or below 10 degrees, the original fine correction applies. Correction speed scales with angular error: large turns are fast and corrections near alignment are small. Pending mouse packets are accounted for to prevent batched overshoot, and a sensitivity-aware resting band suppresses tiny alternating corrections. Aim-point variation is reduced. Actual timing depends on Windows scheduling. It injects relative mouse motion only: no movement keys, clicks, position/velocity changes, or direct player/camera-angle writes. Minecraft handles the resulting view turn normally, so WASD follows normal Minecraft look behavior. Aim stops in menus/chat, outside Minecraft focus, while freecam is active, or when no target is within range. Aim starts off when the DLL loads. Inverted mouse controls are not supported.

The minimap rotates with your direction and shows loaded players with names and Y coordinates. Player ESP and named mob ESP have adjustable sizes; hostile mobs are red and passive mobs blue. Mob aim is removed. Overlays hide in menus. Sizes cannot load players or mobs beyond data the game provides.

Terrain, seed and ores come from a temporary copy of a saved local world. Joined-server terrain/seed/ores are unavailable. Saved data can lag mining/placement until Minecraft saves and the reader refreshes. Ore range is independently adjustable from 8–256 blocks, including depth. Eleven ore filters save automatically. Same-type touching ores use exact connected-vein outlines, batched GPU geometry and depth testing so near lines cover far lines. No every-frame performance guarantee is made.

Freecam does not extend block reach or suspend gravity, damage, existing velocity or server movement. Close the tools menu before interacting with Minecraft. Settings save in Overlay.ini in this folder.

## Download and run

Download [MinecraftTools-Education.zip](MinecraftTools-Education.zip?raw=true), extract it, and run EducationLauncher.exe after opening a world. The archive includes the runtime files, complete source, build scripts and licenses.

## Building and tests

Run build.cmd in an MSVC x64 tools prompt, or set ZIG_EXE to Zig 0.13.0 and run build-zig.cmd. TerrainReader.exe uses Python 3.12, Amulet-LevelDB, pefile and PyInstaller. Assertion-enabled optimized tests require -UNDEBUG. Source, build scripts and third-party licenses are included in the ZIP. See CHECKS.md for validation limits.

## License

Project code uses the MIT license in LICENSE. Bundled components retain their own licenses; see THIRD_PARTY_NOTICES.txt. This project is not affiliated with Mojang or Microsoft.
