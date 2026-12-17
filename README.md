# Minecraft Education tools

For Windows x64 Education package **1.26.3400.0**, executable version **1.26.34.0**. Open a world and run **EducationLauncher.exe**, keeping EducationTools.dll and TerrainReader.exe beside it. The launcher checks the edition/version and opens the menu; running it again reveals the existing menu. Reload after restarting Minecraft.

Includes the current Bedrock menu features adapted to Education:

- F12: show/hide menu. Overlays hide in game menus and the tools menu.
- Rotating top-right terrain minimap, player dots, names and Y coordinates; adjustable size and span.
- Player ESP and named mob ESP (hostile red, passive blue), with adjustable box/label sizes.
- Player-only aim lock with configurable reach, fast easing and tiny smooth variation within the sampled target hitbox. Mob aim is removed. Menus, chat and freecam pause aim.
- F9: independent freecam; WASD follows the camera, Space/Shift moves vertically. Hides the hand and preserves player look. Gravity, existing velocity and server movement still apply.
- F6: experimental local creative-style flight. Servers may correct local motion.
- F7: colored ore outlines, exact connected-vein boundaries, near/far depth order, eleven filters and an independent 8–256 block radius including depth.

Minecraft must have keyboard focus for game hotkeys. Features can also be switched using menu checkboxes. Settings save separately in this folder. Close the tools menu to interact with the game. Freecam does not extend normal block reach.

Terrain, seed and ores require a saved local world. The reader uses a temporary database copy; saved data can lag changes until Minecraft saves and the reader refreshes. Joined-world terrain, seed and ores are unavailable. Larger overlay ranges cannot load players or mobs beyond data supplied by the game. Network/render delays can affect moving-target alignment.

Build with build.cmd in an MSVC x64 tools prompt, or set ZIG_EXE to Zig 0.13.0 and run build-zig.cmd. TerrainReader.exe uses Python 3.12, Amulet-LevelDB, pefile and PyInstaller. Keep assertions enabled with -UNDEBUG for optimized test builds. See CHECKS.md for observed validation and limitations.

## Download and run

Download **MinecraftTools-Education.zip** from this repository and extract it, then open a world and run **EducationLauncher.exe**. The archive includes the complete source, build scripts and third-party notices. Alternatively, download all three runtime files (EducationLauncher.exe, EducationTools.dll, TerrainReader.exe) into one folder.

## License

Project code is available under the MIT license in LICENSE. Bundled third-party components retain their own licenses; see THIRD_PARTY_NOTICES.txt. This project is not affiliated with Mojang or Microsoft.
