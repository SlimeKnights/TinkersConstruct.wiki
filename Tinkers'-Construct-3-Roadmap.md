## Next 1.18.2 Update

> *Last updated after [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/c9fca6e05a2ab85fb1f182833a192264d8c26a4e)*

These features will also be included in the first 1.19.2 release.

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


## First 1.19.2 Release

> *Last updated after [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/2ebc2453a6112d88c98993fd3a7c35634942e6f6)*

Any changes marked <sup>TODO 1.18</sup> are planned for 1.18 as well. Changes marked <sup>1.18?</sup> are being considered for inclusion in 1.18.

### Blood rework

After thinking it over for awhile, blood does not really have a good place in TiC 3. Originally in TiC 1, blood was a slime substitute with a few funny plans, but mostly was a placeholder for future content that never got implemented. TiC 3 has so many ways of obtaining slime that a slime substitute is less necessary, and most of its plans were scrapped.

* Removed blood slime variant, including the blood block, blood balls, congealed slime, and the blood fluid.
* The fallback for mob melting is now liquid soul (also obtained from melting soul sand). Figured 1 underutalized fluid is better than 2.
* Blood embellishments still exist, crafted using bloodshroom planks. Other slimy planks craft the appropriate embellishment.
* Blood cake now uses honey in place of blood, providing much nicer flavor.
* Piggybackpacks are now crafted using skyslime on a saddle.
* Blood foliage (such as bloodshrooms) is unaffected, except getting the word "slimy" replaced with "bloody".
* Blazing blood is also unaffected by this change.

#### Meat soup

* Edible animals such as cows, pigs, rabbits, fish, and sheep melt into meat soup instead of blood.
* Can be poured into wooden bowls to use as a food, or used with modifiers such as slurping.
* Since its just farm animals, there are no downsides to eating it unlike blood.
* Used in alloying pig iron alongside honey and iron.

#### Venombone

* Replaces bloodbone as we need blood for bloodbone
* Created by pouring venom (from melting spiders and spider eyes) on bone or bone tool parts.
* Stats are the same as bloodbone used to be, putting it in tier 2 melee.
* Trait boosts damage when poisoned, higher levels of poison grant more damage.
* Consider drinking liquid venom, which grants poison and strength.
* Raging (bloodbones trait) will return on a different material in the future.

### Smeltery

* Ducts (the filtered drain) are crafted using gold instead of cobalt. This is to free up cobalt for use in the sublimery (and allow earlier access to filtered drains).

### Tools

* Added magma embellishement from magma blocks and magma cream.<sup>add to 1.18?</sup>
* Added mangrove as a new wood variant
* Removed slime slings, they were replaced by flinging, springing, bonking, and warping (from 1.18). Apply to a slime staff for the most comparable experience.


#### Slime Staff aesthetics

* Slime staffs no longer receive metal embellishments.
* Instead, they receive wood embellishments using 2 planks and a pattern, which changes the wood variant of the handle.
* Dyeing now changes the color of the crystal (previously was the handle).
* The metal band is now the part of the texture which remains the same regardless of embellishments and dyeing (was the crystal before).
* This should overall allow better matching your staff look to the modifier thematics, and also sets up wood embellishments for future content.

### World

* Added ichor cake, it is currently uncraftable but that will change in the future.
* Skyslime islands no longer spawn with congealed earth slime in the lakes, instead having just congealed skyslime.
* Blood islands no longer spawn with congealed blood, instead having just congealed ichor. The lakes also now have magma blocks at the bottom.
* Removed the earthslime mob, it only existed to work around a Minecraft limitation that prevented us from spawning vanilla slimes on the islands. Forge has a new API that fixed that. Only change in behavior is vanilla slimes cannot spawn with armor.

#### Emberbark

* The end slime island trees have been revamped
* Trees are now styled after mangrove trees, meaning leaves no longer drop saplings, but can be bonemealed to grow "propagules".
* Trees also notably will grow enberbark roots under the stem, which can grow though congealed slime making slimy enderbark roots.
* Slimy enderbark roots can also be created by casting slime onto enderbark roots, and can be used as a slime dirt alternative. They may get more uses in the future.
* Enderbark is now used to craft enderslime staffs, and works as a slimewood material variant.

### Datapacks and resource packs

* Fluid ingredients referring to static fluids now use the key `fluid` instead of `name` for consistency with item ingredients and fluid stacks.
* Use `no-load` data key to stop sections with no data file from erroring.<sup>TODO 1.18</sup> Apparently this was a problem on 1.18 but it did not produce visible errors?
* And, Or, Any, and Inverted predicates are now registered under `mantle` instead of `tconstruct` for all types.
* Simplify JSON for variables: mining speed, melee damage, and conditional stats all automatically have access to tool variables now. Mining speed now automatically has access to conditional stat variables.
* Defaulting fields in JSON will now often not include the default in our provided resources (e.g. most uses of `mantle:any`)
* Ore melting recipes can now specify ore rate types of `default` (same behavior in byproduct as not specifying) and `none` (no boost on the fluid or byproduct from ore config). Note if you are just going to `none` or `default` everything, you might as well not use the ore loader.
* Removed `tconstruct:tool` predicate in favor of the improved `tconstruct:tool_stack` predicate.

#### Tags

* Moved `tconstruct/modifiable/melee_or_harvest` to `tconstruct/modifiable/loot_capable_tool` as all recipe usages got switched to compound ingredients (as we wanted more fine grained control between unarmed and ranged also wanting many modifiers). You probably should migrate to fine grained control instead of the loot tag unless doing loot.
* Removed `tconstruct:tooltips/water` as we did not end up encountering any other bottleable water variants, the default behavior handles buckets and milibuckets.

#### Models

* Fallback textures for large tool models with no parts are now `large_tool` and `large_broken` instead of `tool_large` and `tool_broken`
* Replaced `CopperCanModel` with `FluidContainerModel`. Its basically a specialized version of forge's fluid container model, ditching covers (which we don't need) but handling fluid stacks and static fluid tints.
* Moved fluid textures from `textures/block/fluid/` to `textures/fluid` and organized into folders.
* Fluid textures are now controlled by files in `mantle/fluid_texture/` instead of the block model, means JSON exists for powdered snow and potion fluids now.
* Bow and crossbow charging states are now under `tconstruct:charge` and `tconstruct:charging` instead of the pull IDs. This is for consistency with non-bows.

#### Worldgen

* Slime islands are now registered in JSON, this allows modifying them or adding your own islands more easily.
* Cobalt ore and geodes are now registered in JSON, meaning their config options were removed. Forge has documentation on how this registration works which is applicable to modpack makers.

### API and technical

* Datagen now sorts the keys due to a change Mojang made. This may cause some files with trivial updates when you regenerate data.
* Casting recipes now pass their serializer in as a constructor parameter to handle basin/table recipes instead of using subclasses and factory methods.
* Ditch various registry migrations, including materials, items, fluids, etc. from 1.16 and 1.18 features. We assume if you are updating, you are updating from the latest 1.18 build.
* Migrate many serializers to the new Mantle Loadable API
* Seared and scorched blocks no longer have block entities when not in a smeltery structure unless they were using it for other data (e.g. tanks for the fluid). This makes them a bit faster on world load/save when used for decoration.
* Fix spilling fluid packet not setting handled, which for some dumb reason is something you have to do even though there is no case you would not.

#### Models

* `MaterialRenderInfo.TintedSprite` now contains emissivity (renamed luminosity).
* Simplify quad getting on `MaterialModel`, notably means `ToolModel` should create fewer quads during model baking.
* Added `BakedUniqueGuiModel`, common logic between `TankModel` and `ToolModel`. There is a more advanced version in forge though its very bulky to construct.
* Models no longer stitch the fallback texture if they have a unique texture. Likely will have no impact on addons as fallbacks are only used if the unique texture is missing, but maybe someone was doing something weird.
* Fix race condition between material render info and tool/tool part models.<sup>needed on 1.18?</sup>

#### Tools

* Removed tool modifier slot migration from the old NBT format, you should only update from recent 1.18 builds.

#### Modifiers

* Added `CureOnRemovalModifier`, common logic between a couple slimeskull traits.
* `IncrementalArmorLevelModifier`, `ScaledArmorLevelModifier`, and `TotalArmorLevelModule` were migrated to either `ArmorStatModule` or `ArmorLevelModule`, based on your goal.
* `InteractionModifier` was migrated into the existing `ShowOffhandModule`
* `HasteModifier#HASTE` is now a percentage boost instead of the total haste level.
* Added default value to `ModifierPredicate`<sup>TODO 1.18</sup>
* Enchantment modifiers now take advantage of the new forge hook. This means they will be available to other mods looking for enchantments, and they will no longer overwrite enchantment NBT.
* Looting hook and enchantment hook now have an armor hook that contains slot context, instead of reusing the tool hook.
* Fix mob effect module serializing target condition to `entity` instead of `target`.<sup> TODO 1.18</sup>
* Fix conditional melee damage module not serializing attacker condition.<sup> TODO 1.18</sup>
* Removed `FAST_USE_ITEM` flag, as the toolstat exists.
* Removed `IncrementalModifier#getScaledLevel` as `Modifier#getEffectiveLevel` exists.
* Removed the non-chargeable variant of "General Interaction" hooks, you are now required to use the chargeable variant which has been renamed to `GENERAL_INTERACT`. This simplifies implementation notably by removing the return on the finished using methods.
* Removed capability variant of drawspeed, since we moved to a NBT variant. See bows for an example of how to use the new method.
* Removed `TankModifier`, use `TankModule` instead. Note some helpers were ditched as they were just less efficient ways of manually working with the tank.
* Removed old module API (that is, `Modifier#getModule(Class<T>)`).
* Removed all methods on modifier that have been migrated to a modifier hook or another form. With the exception of `processLoot`, remaining methods are not getting migrated to hooks.
* Removed all modifier classes for modifiers migrated to JSON

#### Utility relocation/renaming

* Many deprecated constructors/methods were removed, check for an alternative with different paramters.
* Many classes where repackaged, notably modifier hooks. A reimport may be needed for static usages/custom modules but the functionality should still be there.
* `TooltipKey and `SafeClientAccess` were moved to Mantle.
* `IJsonPredicate` was moved to Mantle, this notably means the IDs for many predicates are now under Mantle.
* `ModifierUtil`: Looting and harvest enchantment static helpers were moved to the related modifier hook interface.
* `ToolDamageUtil`: Removed durability display hooks as they exist in the durability display interface
* `ValidatedResult` was replaced with `RecipeResult<ItemStack>`, though some usages were migrated to nullable components as they did not use the result.
* `TagNotEmptyLootCondition` -> `TagEmptyLootCondition`
* `StatPredicate` -> `StatInRangePredicate`

## Next Actions

### 1.19.2 TODO

> See also [#5064](https://github.com/SlimeKnights/TinkersConstruct/issues/5064)

Our next target is 1.19.2 as it seems to be more popular than 1.19.4. 1.20 will be considered after we have a 1.19 port. We currently have the code mostly ported, but it is not well enough tested for a release. In addition, we have some content and API changes we want to make before a release, which is not limited to what is described in this section.

* Implement fluid physics now that Forge has an API for it.
* Mud cleanup, since vanilla has mud now. Consider a blood fluid with an in world flowing form, but that is not strictly needed.
* Move away from named section transformers in books.
* Migrate tool definition data fully to hooks, will make it easier to support merging in the future.
* Move recipe modifier restrictions (e.g. requirements on netherite) to a modifier hook and implement in JSON.
* Cleanup spilling effect API
* Move material registration to loadables instead of GSON static classes.
* Fix or remove EFLNs, they have been broken in their explosion logic for too long.

### Long term support

We are considering one last 1.16.5 bug fix release with some of the bugs that have been compiled since that version. 1.18.2 will continue to receive support as well.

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

**Better Enderslime Islands
* New plant variant.
    * Currently thinking a variant of chorus that can grow upsidedown or rightside up.
    * Will replace both the trees and the vines.
    * Somehow will include a variant of wood.
* Possibly bridges? Don't know, not a worldgen guy, but I hear jigsaw blocks are neat.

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