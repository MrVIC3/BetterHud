# Java 21 fork for Minecraft 1.21.11

This branch adds a dedicated resource-pack overlay for Minecraft 1.21.11.
It uses the modern fog and uniform-buffer shader interfaces and reads its
templates from the plugin JAR, avoiding stale shader overrides from older
installations.

## Installation

1. Stop the Paper 1.21.11 server and back up the BetterHud folder.
2. Replace the existing BetterHud Bukkit JAR with this fork's Bukkit JAR.
3. Keep the existing BetterHud configuration, layouts and assets.
4. Start the server and run /hud reload.
5. Distribute the newly generated pack, or merge it with the other server
   resources before distributing it.

The server uses Java 21. Existing files in BetterHud/shaders still apply
to the older client overlays. The 1.21.11 overlay always uses the bundled
templates, while retaining generated HUD positions, opacity and effects.

The Java 21 Bukkit fork workflow creates a downloadable Bukkit artifact.
To build locally, use JDK 21 and run
./gradlew :bootstrap:bukkit:shadowJar.

The generated vertex and fragment templates were compiled and linked
against the actual Minecraft 1.21.11 shader includes using OpenGL.
Client rendering still needs in-game verification.
