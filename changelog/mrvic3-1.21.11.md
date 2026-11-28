# Minecraft Java 1.21.11 pack generation

This Java 21 branch starts from upstream 1.14.1.

Minecraft 1.21.11 uses pack format 75. Generate a dedicated
betterhud_1_21_11 overlay for formats 75–83 and end the older overlay at 74.
Use the modern fog and uniform-buffer branch in both text shader stages.

The new overlay reads bundled templates directly so stale text.vsh or
text.fsh files from another BetterHud build cannot reintroduce the legacy
FogColor declaration, linear_fog call, or missing sample_lightmap import.
Generated layout cases, opacity and text effects still pass through the
normal shader compiler. Existing overlays use their previous template path.

Install the Bukkit JAR, retain the BetterHud configuration and assets,
restart the server, then run /hud reload. Distribute the newly generated
pack or rebuild the merged pack. No per-pack patch script is required.

This branch targets Minecraft 1.21.11 and Java 21.
