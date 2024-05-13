## Next 1.18.2 Update

> *Last updated after [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/c9fca6e05a2ab85fb1f182833a192264d8c26a4e)*

### Tools

* Strong bones and boon of sssss will no longer function if cheated onto a non-helmet. before they partly functioned but some features required helmets.
* Fix conditional mining speed module not checking the holder condition (affects airborne trait)
* Fix being able to cast water on oxidized copper to make oxidized copper
* Fix tank module serializer having the wrong default keys
* Fix extra ingredients in tool recipes being ignored in the tinker station under some circumstances
* Fix feather falling not being marked as an incremental modifier
* Fix part builder not always updating the material value when materials change

### Books

* Fix tool pages in materials and you loading from the wrong folder
* Fix book index links not working for sections with modifiers in multiple groups
* Fix tooltip overlap on material pages

### Technical & API

* Added `ModifierHookProvider`, interface to create modules that don't serialize to JSON. It just adds default hooks so you don't have to manually specify them in the module map builder.
* Added `BasicModifier`, extraction of the base class for `ComposableModifier` which includes a builder for registering a modifier with modules statically.
* Added modifier priority command, to list all modifiers, the hooks they implement, and their priority value. Useful for ensuring hooks run in the right order.
* Moved modifier usage command from `/tconstruct modifier_usage` to `/tconstruct report modifier_usage`. Partly for organization, partly to make tab completion on `/tconstruct modifiers` easier.

### 1.19.2 Backports

#### Planned features

* Backport broken tool item predicate

#### Planned fixes

* Add default value to `ModifierPredicate`
* Add broken tool item property predicate to tinker tools to help addons prepare for 1.19
* Use `no-load` data key to stop sections with no data file from erroring.
* Fix spilling fluid packet not setting handled, which for some dumb reason is something you have to do even though there is no case you would not.
* Fix mob effect module serializing target condition to `entity` instead of `target`.
* Fix conditional melee damage module not serializing attacker condition.
* Fix incremental recipes returning wrong leftovers
* Fix magnetic not triggering on bow firing
* Fix momentum level scaling being broken
* Fix wrong blocking model on broad axes

#### Under consideration

* Added magma embellishement from magma blocks and magma cream
* Add melting ore rate type `none`
* 1.19.2 had a race condition between material render info and tool/tool part models, is this also on 1.18?


## Next 1.19.2 Release

> *Last updated after [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/1465de3d8174d1c1f526789a15e4e6207ab960c8)*

### Plate Armor rework

* Plate armor now has 2 tool parts instead of being made in the crafting table.
* Plating comes in four variants for helmets, chestplates, leggings, and boots and provides the majority of stats.
* Maille has a single variant used for all 4 armor pieces. It has the same set of traits as plating but no stats.
* Plating is made from metals (including gold!) and ceramics (seared stone, scorched stone, or obsidian).
* Maille is made from anything valid for plating plus leather or ancient hide.
* While maille can be created in the part builder and via casting, plating can only be created via casting. To aid this, sand casts can now be created in the part builder by placing sand in the pattern slot. This is in addition to creating them in casting tables.
* All available materials have traits that are effective on armor, full list coming soon to the book.
* Since golden is now added to plate via the gold material, you can no longer apply golden to plate armor.
* Since plate can be created with overworld materials in the tinker station, its now covered in puny melting instead of fantastic foundry.

#### Shields

* Plate shields are now created by casting molten metal or stone on a shield core
* All non-composite variants of armor plating work as the casting
* Shield cores can be made out of wood, including bamboo, nahuatl, and the new blazewood
* Shield cores just provide traits, while shield plating provides durability, toughness, and knockback resistance
* To reduce recipe overlap, travelers shields are now made from leather and patterns instead of copper and wood. As a result, they now use wood embellishments for the inner layer and dye the outer layer

### Protection Modifier rebalance

* All 5 protection types now use wood patterns as the base instead of obsidian panes.
* Projectile protection is now made from iron instead of amethyst bronze.
* Blast protection is now made from obsidian instead of emerald.
* Projectile protection now boosts knockback resistance instead of reducing mob visibility.
* Melee protection's secondary ability now boosts movement speed when using shields or bows instead of attack speed.
* The emerald modifier now grants toughness instead of knockback resistance.
* Durability reinforcements now use emerald instead of iron.

### Modifiers

* Modifier crystals and modifiers in JEI now show the modifier description in the tooltip
* Fix a few armor modifiers applying to held modifiers when they shouldn't, such as magnetic
* Fix double jump not working
* Fix magnetic not triggering on bow firing
* Fix momentum level scaling being broken

### Chain removal

* Removed chain tool material
* For melee/harvest tools, the existing rose gold binding replaces it
* For bows, the new rose gold bowstring replaces it. Created by casting molten rose gold on string tool parts
* For the cool palette, the new wrought iron material variant replaces it. Wrought iron requires pouring molten glass on iron.

### Book

* Plate armor was moved to puny melting alongside travelers
* Puny melting, mighty smelting, and fantastic foundry now have sections on armor materials. Puny melting is notably both tier 1 and 2 (since you cannot create armor without casting)
* Encyclopedia now has 1 section per material type (melee/harvest, ranged, armor) instead of 1 per tier per type
* Encyclopedia no longer uses advancements to unlock sections; all start unlocked. This is because after merging materials, only modifiers were left unlocking making the feature a little lack-luster
* Material pages will n o longer show composites from themselves (e.g. casting water on copper to get oxidized copper)

### Misc

* Furnaces, brewing stands, melters, and foundries are now blacklisted from the side inventory for crafting stations and tinker stations. 
* Silky cloth is now crafted by pouring rose gold on cobwebs
* Severing on spiders now can drop cobwebs
* Updated slimes to work with frogs
* Fix small tool models having z-fighting in some cases
* Fix small tool models not processing material luminosity
* Fix stray slimeskulls having no face texture
* Fix platforms defaulting to waterlogged when placed with commands

### API

* Cleanup material ingredient, now supports material tags (though the change that led to this refactor ended up being reworked, so material ingredients are still not used to their potential)
* Use data generator to create cast and tool part models since they are mostly just repetition of a texture name
* Multiblocks (e.g. the smeltery) now store their positions in NBT relatively. This should make them friendlier to being relocated by things like structure blocks.
* Material sprite generator now supports animated materials
* Protection module builder now defaults to `CAN_PROTECT`
* Modify damage hook no longer requires shields to be blocking, as that is almost never the case in that hook
* Fix ordering of part sprites in the material generator being inconsistent for tool models

#### Models

* Added a builder for part models for datagen
* Tool brokenness is now handled via an item override instead of being special cased in the tool model. This should simplify modifier model code and give more flexability, though its a bit more JSON
* Added a data generator to help make broken and blocking models for tools, since they are all the same general structure.
* Unknown materials now render as an outline instead of solid white.
* Tool models now pass unknown instead of null for missing materials.
* Item display on blocks (casting, crafting station, etc.) now use custom transform types allowing you to change how they display in resource packs.

#### Modules

* `ModifierModule#defaultHooks` moved to `HookProvider#defaultHooks` to make it easier to find for tools. Unfortunately static interface rules forbid that being an easy reference update.
* Move `TooltipDisplay` to `BasicModifier` since it was weird the modifier used an enum defined in a subclass.
* Renamed `ModifierHookMap` to `ModuleHookMap` and `ModifierHook` to `ModuleHook` for the sake of tool modules.
* Renamed `TinkerHooks` to `ModifierHooks`, they are now registered to `ModifierHooks#LOADER`.

#### Tool Definitions

* Now uses modules and hooks instead of a bunch of hardcoded fields. This provides a lot more flexibility as addons can more easily define custom tool behavior.
* Notable hooks granting new functionality: volatile data, material repair and missing materials
* Material repair for non-multipart tools is notably defined using `MaterialRepairModule`
* Tool definition random material tier is now part of the default material module
* Tool definition stat provider is now part of the material stat or part stat module.
* With the above changes, tool definitions no longer directly contain data, its all handled by JSON.
 In the future, this set of changes may allow "global tool definitions" which add extra modules to all tools. Allows things like a global trait, a global stat multiplier, or adding behavior to existing tools.

#### Tool Stats

* Material stats (additive and multipliers) are now applied at the same time as modifier stats.
* This means a handle multiplier will now multiply modifiers, e.g. a mining speed multiplier will affect haste.
* Goal was partly simplicity of API, but mostly just reducing the difficulty in explaining the formulas.
* On average tools will likely be a bit stronger due to this change.
* Its possible handles will get further changes in the future to make bow limbs and handles more consistent.
* Modifier stat builder now supports fetching a partially built stat
* Tool stats can now access the modifier stat builder object on final stat build.

#### Material Stat Types

* Now use loadables instead of GSON for parsing, should reduce boilerplate for packet buffers and allows reusing a single class for multiple types.
* Bowstrings and bindings are both part of `StatlessMaterialStats` now, attempted to deprecate the old locations but it was not always feasible.
* Handle stats now uses a builder instead of a bunch of with methods.
* Material stats are now handled by the stat object directly.
* Removed `MaterialStatsBuilder` and `IToolStatsProvider` due to the above. As a result, any stat types can be combined on a tool.
* Tools now use stat scales instead of weights for parts, which allows going above 1 in the total amount notably. See [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/95e35906ccf333c25624611fcc0894de4f88545e) for more details.

#### Materials

#### Tool context

* No longer contains stats due to the stat rework changes above.
* No longer contains volatile data, as that was only populated for a single hook.
* Added a new tool stack predicate for predicates wanting that additional context.
* All usages of `ToolRebuildContext` in hooks are now `IToolContext`

#### Modifiers

* Volatile flag modifier now supports conditions, used to migrate offhanded to JSON
* Overslime friends is now a modifier tag instead of a volatile flag
* Overslime capacity is now a tool stat, allowing migrating overcast and overforced to JSON
* As a result of this, overcast now multiplies overlord
* Process loot hook now takes modifier entry as a parameter. Still not sure what I'm going to do with that one...
* Protection enchantment subtraction is now a new module instead of part of the protection module. Reduces JSON boilerplate with repeating the enchantment settings.
* Armor level and armor stat modules can now be used in JSON, due to a registry of standard types. This means modifiers such as haste are now defined in JSON
* Added effect immunity module, implements mithridantism


## Next Actions

### 1.19.2 TODO

> See also [#5064](https://github.com/SlimeKnights/TinkersConstruct/issues/5064)

Our next target is 1.19.2 as it seems to be more popular than 1.19.4. 1.20 will be considered after we have a 1.19 port. We currently have the code mostly ported, but it is not well enough tested for a release. In addition, we have some content and API changes we want to make before a release, which is not limited to what is described in this section.

* Implement fluid physics now that Forge has an API for it.
* Mud cleanup, since vanilla has mud now. Consider a blood fluid with an in world flowing form, but that is not strictly needed.
* Move away from named section transformers in books.
* Fix or remove EFLNs, they have been broken in their explosion logic for too long.
* Figure out what to do with creative modifiers. Possibly ditch them as their true use is handled by commands and they get misused in poorly made modpacks too often.

### Long term support

We are considering one last 1.16.5 bug fix release with some of the bugs that have been compiled since that version. 1.18.2 will continue to receive support as well.

## Sublimery

The sublimery is currently targeted for an early 1.19 build, likely before the first stable 1.19 release.

* Upside-down smeltery unlocked at the end of the nether.
* Created using slimestone (slime on quartz or calcite) and cobalt.
* Allows melting items into gases, processing redstone, ichor, glowstone, experience, lapis, and dragon's breath.
* Can melt entities into experience.
* Cannot hold liquids, only gases.

### Upsidedown Casting

* Inverted faucets and casting channels will be made out of quartz bricks from casting molten quartz.
* Instead of having a casting basin and a casting table, will just have 1 casting block, name pending.
    * This is partly for thematics, as gas infusing a block or item does not make sense in an open block.
    * This is partly for visuals, as both current casting blocks would make items inside difficult to see when upsidedown.
    * This is partly for gameplay, as there will just be fewer gas casting recipes.
* In addition, slimestone may be used for some new channel variants to allow pumping fluid upwards or gas downwards.

### Fluid extraction

* Slimestone will be used to create a new block that extracts fluid from an item into an adjacent tank. Unlike melting, this is designed for items that have an explicate container (e.g. a bucket).
* Another block for filling a fluid container from an adjacent tank will also likely be included.
* Both blocks will extract or fill on a redstone pulse, and allow hopper interaction to place the container inside and extract it.

### New materials

* Chromata
    * General tier 4 material alloyed from redstone, glowstone, and lapis.
    * Trait will relate to light in some way, details to be decided.
* Slimebronze
    * Harvest tier 4 material alloyed from ichor, redstone, and copper. Since it requires both liquids and gases, an alloyer will be required to make this.
    * Trait will increase drop rates of "dust" ore blocks (redstone, lapis, etc.) by consuming additional overslime.
* Lifebone
    * Weapon tier 4 material composite from pouring liquid experience on bones.
    * Trait is raging (previously belonging to bloodbone) which increases tool damage at low player health.


## Ancient Tools

Ancient tools are being considered for 1.19, but may be held off until 1.20.

* Ancient tools are unique tools that appear as loot and cannot be crafted.
* Each type of tool will have a unique method of obtaining.
* Each tool features a randomized head material which determines stats and repair material. They can additionally be modified, and may start with some random modifiers.
* Each tool combines two functions in a way not previously seen in craftable tools.
* New tools potentially include:
    * War Pick: a cross between a pickaxe and a bow, can be discovered in illager outposts or raids
    * Knight's Shovel: the shovel wielded by one of the greatest warriors of the past, found in dungeons or in the hands of zombies
    * Battle Sign: The Zisteaonian combat shield of legend, found in nether fortresses and pigmen hands
    * Ancient Trident: a throwable high range weapon, found in deep sea chests and wielded by drowned
    * Boxing Gloves: chestplate ideal for unarmed combat
    * Metal Wings: does what it says on the tin
    * And more!
* Expect the tools to be slightly stronger than craftable tools on average but weaker than a well designed crafted tool.
* Tools will have some randomized stats balancing them in favor of one of the two functions.


## Soul Forge

The soul forge at earliest will come in 1.19, though 1.20 or later is more likely.

* End multiblock, suck the souls out of materials and put into other materials.
* Allow for the creation of hollow, soul steel, and other cool tool materials.
* New way to add modifiers to tools, replacing embossments from 1.12.

### Soul Staff

* Originally, enderslime staffs were going to get 3 starting soul slots, however further consideration suggested a new staff was better suited.
    * The addition of the soul forge will lead to enderslime staffs starting with 1 soul slot.
* Crafted from a hollow gem, hollow ingots, and whatever in hollow seems most like wood.
* Starts with 2 upgrade slots, 2 ability slots, and 3 soul slots.

### Teantium Ore

* Unstable ore of the end
* Will explode if mined improperly
* To properly mine the ore, you need to use the melting modifier and obtain it as a liquid
* If casted into ingots, the ingots will explode after a short time
* To process the ore:
    * Place the teantium ingot in the soul forge, and extract the shaluth and soulsteel souls. This leaves behind hollow
    * Place the two souls back into separate hollow ingots to use
* Shaluth and soulsteel will be tier 4 materials used in alloys. Unstable may be used in other crafting recipes but cannot be used as a material

### Tool materials

* Dragonstone
    * Tier 3 material made used as the building block for the soul forge.
    * Composite from dragons breath and endstone.
    * Trait will increase tool speed against all blocks (even ineffective) at the cost of loss of block drops (like blasting in 1.12).
* Shaluth
   * Tier 4 material made from splitting teantium.
* Soulsteel
    * Tier 4 melee material made from splitting teantium.
    * Temporarily lowers the targets max health at the cost of consuming the attackers XP.
    * If the attacker runs out of XP, their max health will lower.
* Re'dar
    * Tier 4 harvest material made from casting liquid teantium on quartz, then shaping it in the part builder.
    * Causes explosions when mining blocks.
* Hollow
    * Tier 4 special material made from removing the soul from metals.
    * Grants the tool 1 additional soul slot.
* KnightSlime
    * Tier 5 general material alloyed from enderslime, shaluth, and dragonstone.
    * Converts picked up XP into overslime.
* Ebonite
    * Tier 5 weapon material made by forging the souls of blazing bone, lifebone, and soulsteel.
    * Charges as the player takes wither damage, then unleashes powerful effects based on the charge.
* Matthium
    * Tier 5 harvest material alloyed using soulsteel and some undecided gases.
    * Temporarily boosts mining speed after attacking, and boosts attack speed after mining.
* Alexandrite
    * Tier 5 special material made by forging the souls of diamond, emerald, and shaluth.

### Modifiers

* Hollow gem
    * Grants a tool an additional soul slot.
* Gardite
    * Modifier in a composite using rainbow slime and likely a hollow gem.
    * Applies a stat boost to the tool based on how many low tier materials it contains.
* Soul slots
    * Obtained using either hollow gems, or the hollow material.
    * Can be filled with souls from various materials, granting their trait.
    * May have additional methods of adding more soul slots at the cost of applying curses to your tool.

## Other future content

This section contains ideas with no direct target on the roadmap. They may get included at random times among other features discussed above.

**Smeltery interface**

* Allows accessing the UI fluid tank
* Comparator signal for tank level
* On pulse, switches fluid order (bottom to top? Top to bottom?)

### Worldgen

**Ichor Islands**

* Ichor slimes?
* Ichor slime islands?
* Would all be on the ceiling
* Geodes may partially replace this, not sure

### Throwing weapons

**Boomerangs**

* Replacement for shurikens
* Way to deal melee damage from far away
* Should come back, hopefully

### Ammo

* Bring back multipart ammo reworked
* No durability and no modifier slots, but 2 materials granting material traits
* Exist as shurikens and arrows
* Will have a curated set of materials to ensure each one is unique

### Improved Plate Armor

* Make plate armor from 2 tool parts: armor plating (variant for helmet, chestplate, leggings, and boots), and armor mail
* Will have a curated set of metal materials to ensure each one is unique
* Port over Makeshift Armor from Tinkers' JSON Things to act as the base for the casts.

### Future modifiers

**Mending**

* Consumes experience fluid from the tools tank to repair the tool
* Replaces mending moss
* May end up being a trait of one of the tier 4 or 5 materials

**Some modifier with a cool name**

* Consumes experience orbs to fill the tool's tank with XP
* Pairs well with mendings, hint hint
* You may also wish to pair some tanks with mending, goal is for mending to take fewer slots than unbreakable but more than overslime

**Throwing**

* Shiny is obsessed with this modifier
* Will be cool, but will never live up to Shiny's expectations
* Ideally will have different effects based on the tool

**Dual Harvesting**

* Like dual wielding, but for harvest
* Will let you harvest blocks with the tool in the offhand in some way. May just clone the 1.12 logic, may require you to hold right click.

**Charge attack**

* Way to upgrade broad tools by granting them a special ability on holding right click

**Quick ability**

* Way to upgrade small tools by granting them a non-combat ability on pressing right click