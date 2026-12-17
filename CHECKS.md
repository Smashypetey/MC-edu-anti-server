# Education validation — December 16, 2026

Built from the latest Bedrock feature sources with Education-specific player validation, camera/hand hooks, camera layout, launcher package/version guard and world-save locations. Camera stride is 288 bytes; orientation/position/model-view offsets are 48/64/220. Hook entry bytes were checked against the installed Education executable and checked again at runtime.

Passed live on Education package 1.26.3400.0 / file 1.26.34.0:

- Launcher loads the DLL, opens the Education menu automatically and reveals the existing menu on relaunch.
- Connected local player, changing tick counter, valid native camera/input and installed hand hook; reported write errors stayed zero.
- F12 hides the menu from the menu window; the minimap is visible in gameplay and hidden in the tools menu.
- Terrain reader decoded 1,684 saved subchunks with zero unsupported records. Rotating terrain and local seed were visible in the minimap; ore cache was produced.
- Freecam checkbox enables the camera mode; hand hiding was visible and its override counter increased. Freecam was turned off afterward. No block clicks or movement inputs were used.

Passed assertion-enabled native tests compiled against Education sources:

- Player-only aim, reach/retention, world/session release, shared render result, stale-result rejection, fast easing, shortest-angle wrapping, bounded smooth motion and sampled hitbox intersection.
- Camera-relative movement, pose preservation, hand restoration, movement/click forwarding, displayed-camera ESP projection, ore formats/colors/range/scope, connected geometry and invalidation.
- Registry discovery, delayed local readiness and memory-region filtering.
- GPU initialization/shaders, native projection, yaw/pitch, transparent clear and dense ore drawing (32,768 ores / 393,216 edges).

No remote players were loaded, so live player aim and player ESP tracking remain unverified. Camera movement, live mob ESP, flight and block interaction were not exercised in this session. An automated game-window F9 press did not establish a toggle; the menu checkbox did. No every-frame performance guarantee is made. Future game versions require a matching profile.
