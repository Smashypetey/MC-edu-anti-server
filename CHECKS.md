# Education client validation - December 17, 2026

Supports Education package 1.26.3400.0 (executable 1.26.34.0), Windows x64.

The current DLL was rebuilt successfully. Assertion-enabled aim tests passed for closest-player selection in all directions, hitbox reach, angle wrapping, mouse direction, easing, bounded variation, smaller corrections near alignment, a resting band and pending-packet compensation. Threshold checks passed: 10 degrees retains the fine correction limit, while errors above 10 degrees double correction gain and speed limits (up to 12 mouse counts per axis). The controller uses a nominal 4 ms timer; scheduling and rendering determine actual response.

Native camera/freecam/input/ore regression tests passed for the shared implementation before the final aim-only adjustments. F4 input tests cover one toggle per press and consumption of the key so it does not also open Minecraft's Social panel.

Live mouse response and F4 behavior were verified on Bedrock using the shared controller. This Education build has not been live-tested in this session. The final adaptive correction and 10-degree threshold passed automated tests but have no new live convergence measurement. Inverted mouse look is unsupported.

Aim injects relative mouse motion only and pauses in menus/chat, outside game focus, or during freecam. It does not inject clicks or movement keys. Terrain/seed/ores require saved local-world data; joined-server data is unavailable. Saved data can lag world changes. No every-frame performance guarantee is made.
