# Elytra Mace Fusion (NeoForge 21.11.42, Minecraft 1.21.11, Java 21)

**Status: source only. It has not been compiled or tested in game.**

## Build
On your computer (JDK 21 and Gradle 9.2.1, internet needed): run `gradle build`.
On GitHub: upload this folder's contents to a new repository (including `.github`),
open Actions, run "Build mod", download the `ElytraMaceFusion` artifact and unzip it.
Either way the JAR is `ElytraMaceFusion-1.21.11.jar` (locally in `build/libs`).

The GitHub build uploads the JAR only if a dedicated server starts with the mod.
This does not test the client, textures or abilities.

## Install
1. Install NeoForge 21.11.42 for Minecraft 1.21.11.
2. Put the JAR in the `mods` folder. For multiplayer, the server and every player need it.

## Play
- Craft: 1 Elytra + 1 Mace, anywhere in a crafting table. Enchantments and damage
  on the two inputs are not carried over.
- Keep it in your main hand. Right-click to fly, Sneak + Right-click to boost.
- Drop more than 1.5 blocks and left-click a target to smash. Bonus: 2 per block, max 40
  (on top of the vanilla mace bonus when not gliding).
- A missed smash can still cause fall or crash damage.
- Gliding wears down durability (800). Repair with Breeze Rods.
- Settings: `elytramace-server.toml` (cooldown default 5 s).

## Limits
Uses the vanilla gliding pose; no custom wing model or animation.

## Test checklist
Craft it; launch from the ground; boost and cooldown; smash a mob from height;
switch items mid-glide; repeat on a dedicated server with two players.
