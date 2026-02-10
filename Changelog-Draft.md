# Mantle

Last updated: 1.11.104 release

# 1.20.1

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/baada87bd489c7804b2c62f2cf94ba056d057f14

## Tools

* Improve performance of dropping indestructible tools.
* Allow any damage type that bypasses invulnerability to kill indestructible tools.
* Fix missing material textures for cast fishing rod reel (#5591).
* Fix thrown tools not updating their appearance when something changes on hit (#5584).
* Fix longbows not rendering the broken override when firing broken tools.
* Fix tools storing inventory out of order, causing some inconsistencies with modifiers such as bulk quiver.

### Slimeskull

* Added dragon slimeskull.
  * Crafted from enderslime on a dragon head.
  * Trait is dragonheart, which caps damage taken to `max_health - 2 * level` after armor. Effectively means you cannot be one shot from mostly full health.
* Piglin slimeskull now wiggle the ears as you walk.

## Modifiers

* Restore previous behavior of padded affecting all sling behavior instead of just knockback. Other behaviors remain the same:
  * Velocity still only scales power of slings.
  * Knockback resistance and ricochet still only scale the knockback of flinging and springing.
* Tanned no longer consumes 2 durability when stacking modifier effects such as thorns, enderporting, or necrotic.
* Modifiers now have the ability to bypass reinforcements, extra durability bars, and tanned.
  * Notably, glowing now bypasses overslime, frostshield, and reinforcements.
* Tweak recipes for sling modifiers (flinging, springing, bonking, and flinging) to use different types of vines.
* Revert pierce to -1 armor per level, as -2 turned out to be too strong. The effect remains a duration though instead of instantaneous. 
* Make harvest and glowing have a priority of 1, so modifier sorting can prioritize them.
* Blunted tools now squeak if attempting to melee a target.
* Reflecting on shields now costs an upgrade slot for levels 2 and 3.
* Fix bucketing not calling the new forge fluid vaporizing hook.
* Fix bucketing modifier disparity with vanilla buckets when pouring on a replaceable block (#5597).
* Fix glowing consuming the ammo or durability when it failed to place.
* Fix recipe conflict between expanded and multishot on war picks (#5606).
* Fix being unable to break glows or fires on harvest or melee weapons. The logic was only supposed to affect left click staffs.

### Migration to JSON

Migrated many modifiers to JSON:

* No configuration: harvest (from scythes and kamas), blocking, firestarter, and bucketing.
  * Note blocking and bucketing have some configuration via other modules such as tool stats.
* Autosmelt: new autosmelt module allows configuring the chance of extra drops on fiery.
* Shears:
  * Shears module allows configuring the base value, plus multipliers on expanded and higher levels of shears.
  * Shears and silky shears both support higher levels for AOE instead of needing a separate modifier.
  * Silky AOE shears is now deprecated, as 2 levels of silky shears recreates the same thing.
* Expanded, multishot, fireprimer, and reflecting: all make use of the volatile int module with new keys.
  * Fireprimer now works the same as expanded, meaning it expands other modifiers on flint and brick such as tilling.
* Sweeping edge: allows configuring the percentage of damage added per level.
* Nearsighted and farsighted: FOV module allows configuring the amount increased or decreased per level.
* Soulspeed: dedicated module is effectively a copy of the constant enchantment module, expect show a tooltip of the current effect.
* Tanned: uses the new tool damage range module.
* Flinging, springing, boning, and warping: uses new modules to control force and drawtime multipliers plus other stats:
  * Flinging and springing use sling leap, which also contains some extra height configuration. Requires the drill attack modifier tag to support that behavior.
  * Bonking uses sling knockback.
  * Warping uses sling teleport.
* Flamewake: supports setting the radius scaling.
* Tasty: edible module allows configuring durability usage, counter chance, and the representative item (for diet).
  * Additionally, added tool stats for configuring the amount of hunger and saturation restored.
* Fluid modifiers: all use the tool stat module for configuring capacity per level.
  * Slurping: allows configuring the slurp duration and the effect strength.
  * Splashing: allows configuring the effect strength.
  * Spitting: allows configuring the shots per level. Effect strength uses power.
* Solar powered: uses existing formula modules for high configuration.
* Cosmetic modifiers:
  * Trim, dyed, and embellishment all use new dedicated modules for their function.
  * Embellishment notably allows a tool to have multiple embellishments using the swappable modifier recipe.
  * For recipes, dyed and trim are still hardcoded as otherwise you just get a recipe conflict.
  * In armor models, can notably specify alternatives to these modifiers.
* Necrotic: migrated as necrotic (using lifesteal module) and restore (using lost health module). Both modifiers can configure durability usage and restore percentage.
* Experienced: removed hardcoding of experience boost to modifier ID. Now uses volatile float module to set that amount.

### Enderference

* The enderference potion effect now allows more projectiles to hit the target.
* Arrows have their enderman logic moved from bows to the potion effect, meaning you can hit a target with a non-enderference weapon after they get the effect.
  * Note that this requires making some strong assumptions about arrows to work. There is a tag blacklist in case the assumption proves to be wrong for a modded arrow type.
* Fluid projectiles, thrown tools, and shurikens all now can damage enderferenced endermen.
* Fixed a few cases of ranged damage not being marked as ranged, such as spilling on thrown tools or fishing rods.

## Materials

* Trigger momentum upon throwing tools.
* Allow crafting pig iron bows. Tasty trait will eat as you pull back the bow.
* Valiant (knightmetal) tweaks:
  * Now based on the mobs "armor coverage", giving it better support for mobs with less equipment.
  * On melee, does 1.6 damage per level instead of 2.0.
  * On ranged, does 0.8 power per level instead of 1.0.
* Lightweight (aluminum bows) no longer debuffs protection, but also does slightly less drawspeed and accuracy boost.
* Knightmetal's fluid effect now does 3 pierce damage instead of 4.
* Necrotic bone shield cores now grant "Restore".
  * Its the same effect, but split to fix an exploit with unarmed chestplate receiving necrotic.
  * Slightly buffed numbers, now granting a 25% chance of restoring 25% health per level.
* Fix insatiable showing its power tooltip on javelins (which do not use power).
* Fix recipes with both needed and value set above 1 showing unexpected stack sizes in JEI.
* Fix spectral projectiles preventing explosive.
* Fix enderporting damaging fishing rods on cast instead of on teleport.
* Fix pierce and impact damage not being marked as melee damage for spilling or splashing.

### Knightslime

* Introduce knightslime as a new tier 4 end material.
* Alloyed from cobalt, obsidian, and enderslime.
* Contains brand new textures as the previous palette was too similar to amethyst bronze.
  * All textures from before it was added have been repurposed.
* Knightslime's fluid effect causes an explosion that does not harm blocks and causes no damage, but does more damage than other explosions.
* On general and ranged tools, its trait is overwield: Boosts melee speed, mining speed, drawspeed, and velocity at the cost of consuming extra overslime per action.
* On armor, its trait is overshield: Boosts protection at the cost of consuming extra overslime per hit.
* Both overshield and overwield boosts are canceled when the tool is out of overslime.
* Since knightslime now uses overshield, ichor's trait was changed godspeed: Grants +2.5% attack speed, +5% movement speed, and +7.5% mining speed.

### Manyullyn

* Redesigned its traits entirely to better suit its cost.
* Previously, manyullyn had insatible and kinetic, which while good traits had tough activation conditons.
* New melee/ranged trait is ambush, which grants +1 damage when you are at full health and +0.6 damage when the target is at full health.
* New armor trait is warded, which reduces incoming damage by 1 per level after armor when health is full, to a minimum of 1.

### Nicrosil

* New compatibility alloy available from tin, nickel, or chromium.
  * Recipe will vary based on the presence of tin, chromium, and nickel.
  * If both nickel and chromium are available, alloying both with some quartz gets nicrosil.
  * Without chromium, diamond is substituted.
  * Without nickel, tin is substituted to mirror metalborn.
  * This is changed compared to the previous version which used iron instead of diamond.
* On melee/ranged, it grants insatiable, boosting melee damage and power on consecutive hits.
* On armor, it grants kinetic, turning taken hits into melee damage.
* Both traits fit the idea of storing up power for later release.

### Redstone

* New arrow head material crafted from redstone dust or blocks.
* Trait is supercharged, which boosts the projectile's velocity.
* This increases it's range and increases the damage of arrows and fishing rods.

### Stat Tweaks

Tweaked many ranged material stats to make materials more inline with their tier Mostly buffs as a lot of materials seemed a little undertuned, especially those that have high velocity. A few small nerfs for materials overtuned, mostly to accuracy.

Drawspeed:
* Amethyst bronze, ancient, bronze, lead, steel (+10%)
* Fiery, manyullyn (+15%)
* Knightmetal (-5%)

Accuracy:
* Amethyst bronze, constantan, knightslime (+5%)
* Bronze (+10%)
* Electrum, nahuatl (-5%)

Additionally, pewter's stats were just wrong compared to the design docs, so returning it to that:
* Limb: +10% velocity
* Grip: -15% accuracy, -5% durability

## Smeltery

* Allow melting seared and scorched lamps into the respective stone type.
* Frogs eating terracubes now drop seared lamps.
* Update Immersive Engineering chemical thrower compatibility for new fluids.
* Added architect's palette nubs to platform connections (#5610).

## World

* Armored slimes now report 100% armor coverage when wearing their helmet.
* Remove recipe for crafting magma cream from tinkers slime. Decided magma is specifically earthslime.
* Fix swapped earth and sky geode crystal blocks in slime spawning tags.

## Documentation

* Mention knockback scaling of sling modifiers on knockback encyclopedia page.
* More minor typo fixes across books and tooltips.
* Notably fixed descriptions of flint and stone's traits in the book, which were not fully updated with the throwback update changes.

## Textures

* Improve texture of steel blocks using the now unused texture from knightslime.
* Change cinderslime palette to include more orange.
* Create new textures for cinderslime ingots and nuggets. These textures were originally meant for knightslime before its visual overhaul.

## Technical

* Switch to Mantle's soulbound logic instead of using our native logic. Is functionally the same but is now deduplicated with Metalborn's logic.
* Make `DynamicModifier` extend `StaticModifier`, allowing future modifier JSON migrations without changing the field type (causing a binary break).
* Relocate some JSON modifier IDs from `TinkerModifiers` to `ModifierIds`.
* Resorted modifier fields on `TinkerModifiers`. This should have no impact on addons, so if something you were using is missing do put in an issue report.
* Restore ability for non-harvest tools to run harvest hooks, as we used this functionality on firestarter and glowing.
* Batch fluid removal in JEI, making it slightly more efficient.
* Added helper to `ModifierCondition` to change the min or max level.
* Added helper to `IToolStackView` to check if its the same instance as an item stack.
* Added new equipment iterator, to iterate modifiers on all 4 armor pieces in priority order.
  * This means a modifier with low priority is guaranteed to run last across all 4 pieces, letting a modifier do things like zero out protection without another armor piece increasing it later.
* Include rotation in modifier teleport packet (#5623)
* Fix `finishHarvest` being called with too many blocks when a block is failed to be removed.
* Fix a few cases where armor modifier hooks are called on armor in the wrong slots.

### Books

* Fix certain line lengths of bullet points (e.g. on modifier or tool pages) causing a double line break.
* Fix modifier pages showing recipes where no tool matches the filter.

### JSON

* Added chance fields to severing recipe JSON. Replaces the previous tag for "rare mobs".
* Added new tags for bypassing various types of durability reducing modifiers.
* Blunted now properly works on melee weapons, though no current plans to allow that combination. Could use the module to recreate sponge from 1.12.
* Tool "has modifier predicate" now properly sums all matching modifier levels if multiple match a tag or complex predicate.
  * For efficiency, has a quick exit if the range matches all levels or just 0 (absent).
* Allow adding `tconstruct:empty` to modifier tags, for the sake of durability modifier tags (which use empty to mean "tool itself").

#### Modifier Modules

* Added many new modules used in migrating specific modifiers to JSON.
* Added volatile float module, like volatile int but for different usages in code.
* Added tool damage range module to restrict durability loss to within a particular min and max level.
* Added flat damage reduction to reduce damage either before or after armor. Used in warded and dragonheart.
* Added the "show interaction source" module to show interaction sources on right click related modules.
  * Separated out of many modules to avoid it showing twice when a modifier has multiple types of interaction.

#### Variable

* Added effective mining speed variable, to change a number based on whether the context is effective.
* Allow light level variables to specify no type to take the max between block and sky.
* Added variable range predicates:
  * Matches when the variable is between the given values.
  * Support open, closed, right open, and left open matches.
  * Supports tools, entities, and block states.
* Fix sky light in light level variables not being corrected for time of day.

### API

* Added `IMaterialRegistry#getStatsOrDefault`: returns the stats for the passed material, or the default stats if they are undefined.
* Added modifier context to tool damage util methods.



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

# Metalborn

Last updated: 1.0.1 release
