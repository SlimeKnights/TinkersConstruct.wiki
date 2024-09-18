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

> *Last updated after [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/dbd6678989b6ad5cceb122631fe1fe5a3c7d5eb7)*

### Modifiers

* Soulbound now is crafted using echo shards instead of totems or nether stars. Should make it more available and ties in nicely with the new worldgen.
* Added soul belt, a pants modifier that causes your entire hotbar to remain with you on death.
* Added swiftsneak modifier, works just like the vanilla enchantment. Applied using sculk sensors.
* Unburdened (bamboo's trait) now works on armor, useful for addons.
* Modifier variant names now show in JEI.
* Chorus as a shield material now grants enderclearance instead of enderference. Instead of preventing the attacker from teleporting, it randomly teleports the attacker.
* Fixed wrong icon for reinforced modifier
* Fix splashing and blocking being applied to tools that lack durability.
* Fix some potential cases for tools with no durability to get damaged, causing them to "break".
* Fix whitestone's stoneshield not functioning.
* Fix soulspeed not functioning.
* Fix melting modifier duplicating the stored fluid under some circumstances.

**Rebalanced (trait)**

* Rebalanced now has a new variant, trait, crafted using enderslime and manyullyn.
* Tools with materials with this modifier will copy the traits of the main tool part on the tool (typically one of the heads).
* Causes slimestaffs to grant 1 level of reach (reference to enderslime staffs starting with reach as a trait)
* Flint and brick grants another level of scorching.
* Slime boots grant another level of leaping.
* Slimeshells grant another level of shulking.
* Other tools (notably travelers gear and slimelytras) have no traits that could be copied, so they don't support this variant of rebalanced.

### Tools

* Modifier extraction now works using a crystal of the appropriate type with a wet sponge. Works like the dragon breath recipe, but is type specific and pre-end.
* Extracting enchantments via enderslime crystals now returns the tool minus the one enchantment instead of clearing all enchantments.
* Travelers gear now starts with the tanned trait, reducing durability loss.
* Added stone parts for plating to make cast creation easier. These stone parts cannot be used to create armor, but otherwise work like other tool parts (made in the part builder, can create casts).
* Fix shields being held too high when blocking.

### Smeltery

* Allow casting by dumping a fluid item into a casting table. Also allows fluid pickup using the same method. On the odd chance you wanted the fluid item in the table, you can do so via hoppers or a scorched table.
* Make part swapping casting repair tools.
* Part casts now show material cost in the tooltip.
* Fix spectators being able to change fluid order in a smeltery.

**Improved entity melting**

* Zombies and husks now melt into iron
* Drowned now melt into copper
* Piglins and zombified piglins now melt into gold
* Frogs and shulkers now melt into potions of leaping
* Bats and glow squids melt into potions of night vision
* Phantoms melt into potions of slow falling
* Ghasts and axolotls melt into potions of regeneration
* Polar bears, panda bears, ravagers, and zoglins melt into potions of strength
* Striders melt into potions of fire resistance
* Dolphins, foxes, horses, donkeys, mules, llamas, and ocelots melt into potions of swiftness
* Turtles melt into potions of the turtle master
* Squids and pufferfish melt into potions of water breathing

### Misc

* Added a new JEI category for tool crafting in the tinker station or anvil (thanks paypur!)
* JEI now shows variant names of swappable modifier recipes, such as rebalanced.
* Correct disguise modifiers always showing "I" after the level, since they typically have just 1 level.
* Fix slimy leaves being able to suffocate players
* Fix JEI crafting table transfer failing if a table has a side chest


### Translations

* Update Japanese translation (thanks koh-gh!)
* Update zh_tw translation (thanks StarlightCraft!)
* Update Turkish Translation (thanks imsi32!)

### Technical

* Added option to tool modifiers to force rendering of a modifier model. Useful mainly for those that display extra data such as tanks.
* Remove special casing of bamboo in swords, since Forge added support for this via tool actions.
* Added new modules for "wrench instant breaking", which make a block break as fast as possible without instant break. This may get used in a future tool, though that design is not yet finalized.
* Improve efficiency of modifier recipes matching for many recipes.
* Introduce LazyToolStack to make it easier for recipe outputs to work. This introduces a small API break for modifier worktable recipes. Will eventually be updating modifier recipes with this change on 1.20.


## Next Actions

### 1.19.2 TODO

> See also [#5064](https://github.com/SlimeKnights/TinkersConstruct/issues/5064)

Our next target is 1.19.2 as it seems to be more popular than 1.19.4. 1.20 will be considered after we have a 1.19 port. We currently have the code mostly ported, but it is not well enough tested for a release. In addition, we have some content and API changes we want to make before a release, which is not limited to what is described in this section.

* Move away from named section transformers in books.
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