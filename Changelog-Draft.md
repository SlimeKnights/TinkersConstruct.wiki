# Mantle

Last updated: 1.11.44 release

# 1.20.1

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/349d05562166d9780a4eb0ce29b9965318571341

## Tools

* Scythes no longer require being "fully charged" to use their AOE attack. Means you can "spam click" low damage AOE if you must.
* When right clicking with armor piece in hand, it only opens inventory if you are sneaking, using the standard armor swap when not sneaking.
* Plate shields and ancient tools now support tool recycling in the part builder, like other tools.
* Piglins will now sometimes barter tool parts.
* Damaging tools now uses venom, magma, lava, and blazing blood instead of potions of harming.
* Fix some pickadze modifiers being the wrong shape ([#5372](/SlimeKnights/TinkersConstruct/issues/5372))
* Fix negative slots not displaying (indicates a tool that did not migrate well).

### Travelers Materials

* Travelers gear now has material variants.
* Material is chosen by the type of ingot used to craft the travelers armor piece.
* Materials apply plating stats at 75%, plus plating traits.
* Since this effectively gives travelers 1 extra modifier slot, they start with 1 less upgrade slot. Old travelers gear will automatically receive rose gold as its material to prevent breaking.
* Can change the material used by casting molten metals on the travelers gear (like shield part swapping). Plate armor also now supports this feature to swap the primary plating.
* As a result of this change, the golden modifier was removed since only slimesuit still uses it. You can still get golden as a material trait for travelers, plate, and now piglin/piglin brute slimeskulls.

### Fluid Effects

* Ichor now places blocks instead of breaking blocks. This effect was previously on ender. Ichor's previous "break any block" effect is replicatable by enderslime.
* Ichor's entity effect is now slow falling instead of levitation, as levitation now has a potion from tinkers.
* Ender now interacts with the target block using the item in either hand. Allows for some neat long ranged interactions.
* Enderslime no longer places a block if it could not break a block. It also now applies returning to entities, causing them to return to the original location before the teleport after a few seconds.
* Fluid projectiles now go up if lighter than air.
* Less than full levels of explosive fluid effects now have a smaller effect, even if normally fixed.
* Fix extinguish fire, random teleport, and calcified fluid effects running on simulate (notably when you start drinking with slurping).([#5395](https://github.com/SlimeKnights/TinkersConstruct/issues/5395))

### Modifiers

* Added brush modifier, allows the tool to brush suspicious sand and gravel.
* Tank capacity is now shown in the modifier list instead of the stats list.
* Slinging and springing now have their effects scaled by knockback attributes, notably including ricochet.
* Feather falling now costs 15 feathers per level instead of 40.
* Overslime recipes now restore a bit more overslime, and can be applied with bottles in the crafting table. In addition, enderslime can be used to apply overslime.
* Increase max level for boundless from 1 to 2, allowing up to 95% protection with a single shield.
* Workbench modifier is now slotless instead of an upgrade.
* Scope and zoom both work on any tool now.
* Fix piglin heads being unavailable in severing ([#5365](/SlimeKnights/TinkersConstruct/issues/5365))
* Fix antitoxin applying when the player is not poisoned ([#5364](/SlimeKnights/TinkersConstruct/issues/5364))
* Fix several interaction modifiers not showing the toggled information in the tooltip.
* Fix reflecting not damaging shields.
* Fix crystalshot crystal not being able to be applied if crystalshot was previously removed from the tool and had a variant of random.
* Fix inventory not syncing after opening a tinker's container via the inventory. Also increase allowed list of containers for the function.
* Fix blast protection protecting against the wrong damage types.
* Fix too much slime being consumed when restoring overslime with overworked.

### Bows

* Flinging, springing, bonking, and warping all now work on bows and can be stacked with other modifiers such as spitting.
* Zoom and scope similarly work on any tool now and stack in the same way, for super zoom bows.
* Longbows now show the arrow being used in their model while drawing back. This includes when they have no arrow for sling modifiers.
* Crystalshot no longer takes priority over arrows in the inventory.
* The new barebow modifier allows preventing the bow from using inventory arrows. Useful in combination with a sling modifier (to make a bow not for arrows), crystalshot (to prefer crystals), or bulk quiver (to use the quiver over inventory).

## Materials
* Hepatizon now costs 1 quartz per craft (2 ingots instead of 4).
* Seared and scorched now cost 1 brick per unit of material instead of 2, and half a brick for composite casting. Means you lose a bit more stone from the composite recipe but get cheaper parts overall.
* Slimesteel and cinderslime blocks now push entities when pushed by pistons. Finally replaces the missing bloodslime behavior.
* Slimesteel and cinderslime now use solid render type for the metal part; should reduce graphical glitches.
* Crumbling now grants +1 mining speed instead of +0.5. Since this is typically used for ineffective blocks, it means a single level doubles your mining speed against the wrong block.
* Recurrent protection (hepatizon's armor trait) now performs a flat reduction of half the damage you took instead of a percentage. Higher levels scale up the duration of this effect.
* Moved non-nether wood material variants (specifically oak, spruce, birch, jungle, acacia, dark oak, mangrove, and cherry) as they did not quite fit my newer vision of material variants. For those who enjoyed them, they are now in [Tinkers' Wood](https://slimeknights.github.io/projects/#tinkers-wood), which is either available or soon to be available on all modding sites.

### Slimeskin

* New maille exclusive material created from casting earthslime on leather.
* Has the overgrowth trait like slimewood, which was previously not available to armor.

### Ancient

* New loot exclusive material found primarily on ancient tools, though also available via bartering.
* Grants the tool +1 ability slot at the cost of reduced speed.
* Repaired with ancient debris.
* Has a lovely ancient debris palette.
* Rarely obtainable on plate armor via bastions.

### Treated Wood

* New compatibility for Immersive Engineering (or any mod adding creosote oil).
* Crafted from treated wood planks or casting creosote oil on wood.
* Positioned in tier 2 general.
* Trait is preserved, which grants +15% durability and +15% repair efficiency. 

## Smeltery

* Tank comparators now show 0 only when the tank is empty, having a minimum of 1 when there is fluid inside. 15 likely means completely full.
* Increases melter capacity from 12 ingots to 24 ingots to more closely resemble tanks.
* Lighter than air fluids now render at the top of the melter, alloyer, and alike.
* Moving fluids via tank items and UI tank areas now plays fluid sounds.
* Spider eyes now produce 250mb of venom instead of 50mb.
* Wither bones can now be purified into regular bones by casting milk on them.
* Ichor melting now produces 200mb ichor byproduct but only 10mb blazing blood. This is to address it being a little too easy to farm blazing blood from ichor geodes.
* Fix no min unit for the steel part of chainmail melting.
* Fix part casting swapping not validating the tool, causing -1 upgrade slots in some circumstances.
* Fix possible loss of stacked fluid tank when interacting with a full inventory or the first slot in the hotbar.
* Fix emptying smeltery tanks not updating liquid heights.
* Fix channels being unable to move lighter than air fluids ([#5387](https://github.com/SlimeKnights/TinkersConstruct/issues/5387)).

### Fluid Cannon

* New tank variant that can fire contained fluids as projectiles or interact with an adjacent block.
* Adjacent block interaction behaves like splashing, while the projectile behaves like spitting.
* Can be used to perform most fluid modifier effects, such as damaging monsters, breaking blocks, placing blocks, pulling blocks, and applying effects.
* Comes in two variants:
    * **Copper**: made from copper and seared bricks, more conservative on fluid usage.
    * **Cobalt**: made from cobalt and scorched bricks, fires stronger projectiles by consuming more fluid.
* Can hold a single item stack, which is used with fluid effects such as ichor (place blocks) or ender (interaction).
* Notably does not count as a player, which means it does not count as a player kill and some interactions are restricted.

### Casting Tank

* New block created from copper and seared stone.
* Special tank with an item slot, which will be automatically filled or drained when an item is added.
* Designed to allow filling and emptying bottles, bowls, buckets, and copper cans using the smeltery automatically.
* Supports hopper, faucet, and channel interactions to move items and fluids.
* Notably awkward with tools, use the Tinker Tank for that.

### Tinker Tank

* New block created from scorched stone and obisidan plates.
* Special tank that redirects all fluid calls to the item inside.
* Designed to allow filling tools using the smeltery automatically.
* Supports hopper, faucet, and channel interactions to move items and fluids.
* Notably does not support copper cans or buckets, use the casting tank for that.

## Gadgets & World

* Dispensers can now shoot shurikens, glowballs, and EFLNs.
* Added new cobalt textures, thanks to @moon-st0ne! ([#5398](https://github.com/SlimeKnights/TinkersConstruct/pull/5398))

### Slimy Confections

* Slime bottles have new unique effects
    * Earth bottles now grant experienced instead of luck.
    * Sky bottles now grant ricochet instead of jump boost.
    * Ichor bottles grant levitation instead of absorption.
    * Ender bottles grant enderference instead of levitation.
    * Magma bottles now light the drinker on fire instead of applying fire resistance.
    * All slime bottles now apply slowness II instead of slowness I.
* All slime bottles now have a matching potion, brewed using a congealed slime block. These work as splash potions and in fluid modifiers.
* Slime bottles now stack to 16.
* Slime bottles now can be used to apply overslime, both in the tinker station and crafting table.
* Slimy cakes got brand new powerful effects.
    * Earth cake now grants bouncy.
    * Sky cake now grants double jump.
    * Ichor cake now grants anti-gravity and is craftable. It is also upsidedown.
    * Ender cake now grants returning, causing you to teleport to the location of the cake when the timer runs out. Each slice adds 30 seconds to the timer.
* Swimming in slime also grants the new effects:
    * Swimming in earthslime grants bouncy.
    * Swimming in skyslime grants ricochet.
    * Swimming in enderslime grant enderference.

## Tables

* Books can now be opened by right clicking from the inventory.
* Removed chiseled bookshelves from the crafting station whitelist as they are buggy when shift clicked. ([#5361](/SlimeKnights/TinkersConstruct/issues/5361))
* Fix wrong name on the tool forge.
* Fix crafting station not properly scaling up maps ([#5360](/SlimeKnights/TinkersConstruct/issues/5360))

## Compatibility

* Add protections for other mods filling stacked fluid containers ([#5383](/SlimeKnights/TinkersConstruct/issues/5383))
* When farmer's delight is installed, you can now cast wheat dough using water on wheat.

### Immersive Engineering

* Added treated wood as a material (covered above).
* Added fluid effects for IE fluids:
    * Mostly mirror their chemthrower effects
    * Concrete places a block
    * Plant oil is edible, but nauseating
    * Herbicide removes plants
    * Many of the fluids grant Immersive Engineering status effects.
* Updated chemthrower for Tinkers' fluids to just redirect to our fluid effect registry
    * Runs off three different tags to direct block, entity, or both effects. We notably make the distinction so we are not spamming lingering clouds as IE fires very small fluid amounts often.
* Immersive Engineering steel tools now melt in the smeltery.

### JEI

* Improve display of material variants in melting, composite casting, and the part builder.
* Modifier slots now act as an "ingredient" in JEI, allowing lookup on recipes for the slot type and usages of the slot type.

## Language

* Added translation keys for projectiles.
* Added armor builders for multiply stats and material stats for datagen.
* Fix some missing traits on the slime suit book pages.
* Fix many typos in books.

## Technical

* Energy handler modifier now shows energy in the modifier list.
* Allow right click interaction on tanks if the tank is empty.
* Fluid effect context now uses a builder instead of a ton of constructor overloads.
* Render items now use the new per block state `mantle/model/item_lists/` instead of the old property invariant `mantle/model/render_items/`.
* Added fake registry entry API to help with datagen.
* Persistent data now applies to all living entities instead of just players.
* Added additional debug errors when a static modifier and a dynamic modifier have the same ID.
* Relax bow and crossbow requirements to be fired by a player.
* Fix item capability data getting lost on tool modification ([#5310](https://github.com/SlimeKnights/TinkersConstruct/issues/5310))
* Fix rarity module being clamped to vanilla rarities ([#5405](https://github.com/SlimeKnights/TinkersConstruct/issues/5405)).
* Fix wrong pack version for generated part textures.
* Added new material tag blacklist for ancient tool material options.

### Hooks

* Implement display name hook on basic modifier instead of composable. Allows static modifiers via the builder to use it.
* Added using tool modifier hook, allowing modifiers to trigger behavior when the tool is being used for any reason.

### Creative

* Creative slot and modifier crystal right click application is now limited to creative only, though a config option was added to restore the earlier behavior of allowing operators in survival. Both interactions also play a sound now.
* Tinkers commands now default the namespace of material, modifier, and alike to `tconstruct`, making it easier to tab complete.
* Added tooltips to command arguments.

### JSON

* Attribute module `unique` key now defaults to the modifier ID if unset. Default is reasonable provided you don't have two modules adding attributes of the same type to a single modifier.
* Improved debug information for modifier errors.
* Modifier slot module now supports setting a flat amount instead of just each level.
* Migrated material repair due to a modifier to a new modifier hook.
* Attribute modules have a new tooltip field, allowing overriding the default attribute tooltip to either not display, or display as a percent or flat value despite the operation.
* Added logical operators to postfix expressions, including equal, greater than, less than, and approximately equal.

#### Fluid Effects

* Added alternatives: runs all effects in the list, stopping at the first that consumes fluid.
* Added sequence: runs all effects in the list until one does not consume fluid.
* Added offset block: block fluid effect that offsets the target position in the direction of the side hit. Used to target non-solid blocks.
* Added set block: places a block at the target block or entity.
* Added area mob effect: applies an effect to all mobs in the target area.
* Added Weather - weathers copper blocks.
* Added remove block - removes a block without dropping items (unlike break block).
* Mob effect fluid effects now treat unset time as infinite.

#### Predicates

* Added material predicates, used in JSON to add conditions on material matching tags, fixed IDs, and alike. Now used in `RandomMaterial`, along with the material ingredient.
* Added block at feet entity predicate - matches entities standing in the given block.
* Added bush block predicate - matches blocks that extend `BushBlock`.
* Added "can be replaced" block predicate - matches blocks that can be replaced by another block on placing.

### Attributes

* Migrated most "armor stats" to attributes, as they are functionally the same thing (but attributes work in more places).
* `tconstruct:player.use_item_speed`: ranges from 0 to 1 with a default of 0.2 for the movement speed multiplier when using an item. Used by melee protection and unburdened.
* `tconstruct:generic.protection_cap`: ranges from 0 to 0.95 with a default of 0.8 for the maximum percentage granted by protection modifiers. Used by boundless.
* `tconstruct:generic.jump_boost`: ranges from 0 to 100 with a default of 0 for the bonus height added to jumps. Used by leaping.
* `tconstruct:player.critical_damage`: ranges from 0 to 100 with a default of 1 for the critical hit multiplier to apply. Used by dragonborn.
* `tconstruct:generic.knockback_multiplier`: ranges from 0 to 100 with a default of 1 for the amount to multiply all knockback received by. Used by ricochet.
* `tconstruct:player.mining_speed_multiplier`: ranges from 0 to 100 with a default of 1 for the multiplier on all mining. Used by haste.
* `tconstruct:player.experience_multiplier`: ranges from 0 to 100 with a default of 1 for the multiplier on gained experience. Used by experienced.
* `tconstruct:generic.crouch_damage_multiplier`: ranges from 0 to 100 with a default of 1 for the multiplier on attack damage when crouching. Used by shulking.
* `tconstruct:generic.bad_effect_duration_multiplier`: ranges from 0 to 100 with a default of 1 for the multiplier on duration of negative effects. Used by magic protection.
* `tconstruct:generic.good_effect_duration_multiplier`: ranges from 0 to 100 with a default of 1 for the multiplier on duration of beneficial effects. Unused by modifiers, but mirrors bad effect duration.
* `tconstruct:generic.bouncy`: ranges from 0 to 1with a default of 0. If 1, the entity will bounce upon landing instead of taking fall damage provided the are not sneaking. Used by bouncy.
* `tconstruct:player.jump_count`: ranges from 1 to 100 with a default of 1. Determines how many times the player may jump (in air after the first) before having to land again.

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