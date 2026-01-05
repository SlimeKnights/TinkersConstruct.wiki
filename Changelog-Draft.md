# Mantle

Last updated: 1.11.95 release

# 1.20.1

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/cfdb7387da7fa6a54a1807e9f897eb521b99b8fe

## Tools

* Reduce fishing rod damage slightly (multiplier reduced from 2 to 1.5) as it was a bit too close to bow damage.
* Give staffs all 1 level of reach, to set them apart from barebows.
* Arrows now support the velocity stat from traits, multiplying by the bow velocity.
* Fix barebow still firing arrows in creative on longbows.
* Fix tools with too much NBT being unable to open their UI. This does make it less resilient to laggy servers, so we provided a config option for the older behavior.

### Modifiers

* Relax restrictions on enderporting teleporting - the multishot fix accidently broke some desired functions including teleporting using crystalshot
* Adjust priorities to ensure that bounce runs before explosive on arrows (gunpowder + slimewood will bounce three times then explode).
* Allow shields and battle signs to receive offhanded and nohanded.
* Allow collecting to pull "creative only" arrows out of the sky, such as from skeletons (#5562).
* Grapple now requires slimesteel instead of cinderslime.
* Smelting modifier now uses the `ProjectileWithPower` interface for smelting time from projectiles.
* Flip side hit for exchanging for better slab placement.
* Reduced extra projectiles at higher levels of spitting from +2 per level to +1 per level, on account of them being so good by ignoring iframes.
* Fix possible dupe and deletion bug when killing yourself with a ballista or thrown tool.
* Fix incremental modifier recipe not running the validation hook.
* Fix projectile hit merger not calling the newest version of the hook.
* Fix conditional stat module not using multiplier in tooltips (affects dragonborn notably, see #5565)
* Fix bonking syncing motion for the wrong entity.

#### Blockade

* New modifier for anything that supports blocking or parrying.
* Grants +100% block amount per level.
* Costs obsidian panes to apply, plus 1 upgrade slot.

#### Blunted

* Slotless modifier which disables melee attacks on tools such as staffs or fishing rods.
* Useful to allow using left click modifiers when close to a mob.

#### Smelting Revamp

* Smelting modifier now includes input and output slots.
* The input slot now supports up to stack size 64.
* The output slot only supports removing items, and will receive smelted items like a furnace.
* At higher levels, all slots smelt instead of just the first slot.
* Max level is now 4.

#### Sling Modifiers

* Now have new modifier hooks allowing other modifiers to respond.
* Allows traits such as momentum, insatiable, and valiant to apply if their conditions are matched. Similarly, restrictions from traits such as crystalbound now work.
* Fix flinging and slinging not properly responding to knockback resistance (as it doesn't sync by default). There is a config option in case the syncing breaks something.
* Fix sling modifiers with too little force still triggering.

### Materials

* Tweak ductile (steel) stats:
  * Now grants 5% melee damage instead of 8% (since it also grants durability).
  * Now grants +0.25 power instead of +5% power (stronger when power is less than 5).
  * Handle stats now properly boost melee damage instead of melee speed (got swapped accidently from the design doc).
* Cactus now works as a bowlimb and arrow shaft material. It grants +10% velocity at the cost of damaging you when an arrow is fired.
* Reduce extra drop chance from autosmelt+ (fiery) from 25% to 20%, to better match up with melting pan multipliers.
* Featherweight (aluminum), lightweight (cobalt), and heavy (lead) now all add their ranged stats instead of multiplying, to better match the book descriptions. This will be slightly stronger on tools with low stats, but slightly weaker on tools with high stats.
* Lightweight (cobalt) now grants 8% mining speed and attack speed instead of 7%.
* Buffed momentum (hepatizon) similarly to the recent insatiable buff:
  * Mining speed bonus is now granted after mining just 10 blocks instead of 32.
  * Effect duration of mining speed is now longer against high hardness blocks, and has a minimum duration.
  * Drawspeed bonus comes from firing just 10 arrows instead of 16.
* Maintained (bronze) now grants +8% velocity per level instead of +5%.
* Valiant (knightmetal) now properly gets 4x effect against "small armor" mobs such as slimes.
* Allow more of our alloys to be used to create and feed beacons.
* Molten netherite fluid effect now causes "impact damage", making it exempt from most protection types (other than melee and projectile).
* Molten hepatizon now does cold damage instead of magic, so travelers is immune to it.
* Tag damage types from twlight forest to work better with modifiers.
* Fixed part swapping with economical (wooden arrows) not consuming the arrow properly.
* Fixed stalwart (knightmetal armor) not scaling with trait level.
* Fixed wrong harvest tier on steeleaf (#5552).
* Fixed tooltip on insatible (manyullyn, #5558) and momentum (hepatizon).
* Fixed swapped legging and chestplate armor values on aluminum (#5570).

## Tables

* When crafting a crafting station from a part builder or tinker station, the crafting station now copies its texture.
* Fix "cannot shape" showing on part builder recipes for ammo, which allow shaping even "not craftable" materials.
* Fix backwards metal and bricks on tool forge recipe.
* Fix fake storage blocks not being able to craft the tool forge recipe.

## Smeltery

* Scorched casting blocks now have a tweaked model and recipe to make their different behavior more apparent.
* Fix composite casting for tool crafting showing some invalid bases (e.g. seared stone showed a stone shield plating).
* Fixed casting basin selection box having the wrong leg shape, and having weird holes in the side that no one wants to click through (they are just pretty).
* Fix melting recipe for golden knife from farmer's delight (#5517)

## World

* Allow terracubes to spawn anywhere, same weight as endermen.
* Allow smelting metal shards (steel, cobalt, and knightmetal) into nuggets in a furnace/blast furnace.
* Desaturated ichor slime dirt a bit, as it was notably brighter than other variants.

### Slime Islands

* Skyslime islands now have a 25% chance to spawn with greenheart trees, for variety.
* Ocean slime islands now have a 50% chance to spawn as a skyslime variant. Same as the floating variant except no vines.
* Enderslime islands now have a 50% chance to spawn with ichor dirt.
* Both earth and sky ocean slime islands have a 50% chance of greenheart and a 50% chance of skyroot trees.
* These changes overall allow disabling the sky islands and using the ocean islands for tinkers progression. See the new `/mantle remove structure_set` command if you wish to disable either island set.

### Geodes

* Ichor geodes now have a chance to spawn with cobalt shards.
* Ichor geodes now have less tolerance to air, so you will see fewer floating geodes in the nether.
* Earthslime geodes now have a chance to spawn with steel shards.
* Skyslime geodes are now a little larger and spawn a little deeper, should prevent some of the really ugly spawns in rivers and alike.
* Both skyslime and earthslime geodes are a bit less common as we believe the ocean islands are the better alternative for packs that dislike sky islands.

## Documentation

* Fluids in JEI/creative that match a tool material are now no longer hidden if that material is available. Allows modpacks to reenable compat materials with a different recipe without the need to add blocks/items (as we have the fake blocks).
* Above is also true for necronium bones.
* Make all tooltips that talk about conditional projectile power use "power" instead of "damage".
* Updated ability master advancement.
* Hide tool forge joke recipe from JEI, as it confused players who did not get the joke.
* Fix ammo pages showing casting and composite - ammo materials override to part builder.
* Fix more typos in various places.
* Fixed higher levels of multilevel recipes showing wrongly in JEI.
* Simplified Chinese Translation Update by @Don-Trueno (https://github.com/SlimeKnights/TinkersConstruct/pull/5555)

## Technical

* Added a command to generate a tag to fully hide disabled fluids from JEI.
* Added recipe removal command preset to remove nugget smelting, mirroring the preset for ingot smelting.
* Debug log dumps of materials are now sorted alphabetically instead of being in hashmap "random" order.

### Data Packs

* Added multilevel incremental modifier recipe. Basically like multilevel and incremental rolled into one.
* Allow material stats to be marked as optional, suppressing the error if the serializer is absent (#5557).
* The damage on unequip module (used in entangled) now lets you specify a different damage type.

#### Tags

* Materials
  * Added material tag `tconstruct:compatibility_metals/blocks`, which lets a material have a fake storage block without an anvil (for non-alloys).

# 1.19.2

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/451172af932c9a8a55ac5ad283dbbd4d5e00d208

## Tools

* Fix daggers not being stackable.
* Fix Tinkers' Anvil resetting names set by vanilla Anvil on any modification.
* Fix battlesign using dagger modifier textures.

## Misc

* Fix wrong tooltip color on cheese (#5276).
* Improve stability of fluids in the smeltery drain.
* Fix potion fluid not showing in JEI.
* Fix errors loading generator part textures causing the command to fail with no error output.

# 1.18.2

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/c3038dae25bfd6426f9a6e26f07770d52c150cc7

## Tools

* Fix haste modifier applying twice on harvest tools (#5273)

## Misc

* Fix wrong tooltip color on cheese (#5276).