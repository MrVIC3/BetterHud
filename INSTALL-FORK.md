# BetterHud 2.0.0 fork — Java 25

Based on the latest upstream release, 2.0.0.

The fork creates a dedicated 1.21.11 overlay for resource-pack formats
75–83. It selects the modern fog and uniform-buffer shader branch and
includes the lightmap helper removed from vanilla 1.21.11.
The new overlay reads bundled templates, avoiding stale server shader
overrides, while retaining generated layout positioning and opacity.

Use Java 25. Replace the existing BetterHud JAR, keep the BetterHud data
folder, restart, and run /hud reload. Distribute the rebuilt resource pack.
The Java 25 Bukkit fork workflow supplies the compiled Bukkit artifact.
