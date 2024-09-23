## Next 1.18.2 Update

> *Last updated after [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/c9fca6e05a2ab85fb1f182833a192264d8c26a4e)*

### Tools

* Sand casts can now be created in the part builder
* Fix extra ingredients in tool recipes being ignored in the tinker station under some circumstances
* Fix part builder not always updating the material value when materials change

### Modifiers

* Modifier crystal and modifiers in JEI both now show the modifier description.
* Strong bones and boon of sssss will no longer function if cheated onto a non-helmet. before they partly functioned but some features required helmets.
* Make magnetic run after firing a bow.
* Made revitalizing cheaper, and removed the max level.
* Mob disguise (slimeskull traits) are now a bit stronger and support multiple levels (not that we use it currently, 1.19.2 does)
* Fix magnetic modifier running when tools are held.
* Fix conditional mining speed module not checking the holder condition (affects airborne trait)
* Fix incremental modifier recipes having backwards leftover calculation.
* Fix tank module serializer having the wrong default keys
* Fix feather falling not being marked as an incremental modifier
* Fix a couple of modifier recipes that require durability being available to tools that lack durability.
* Fix temperate not working properly on bows

### Smeltery

* Part casts now show the material cost in the tooltip.
* Fix a couple of compat recipes for Ceramics containing invalid byproducts.
* Fix being able to cast water on oxidized copper to make oxidized copper
* Fix spectators being able to change the order of smeltery fluids

### Misc

* Modifier variant names (e.g. rebalanced or embellishment) now show in JEI recipe.
* Added a new recipe category for tool recipes (thanks paypur!)
* Blacklisted various crafting blocks as valid "side inventories" for the crafting station and part builder. This works around an issue with output slots and in most cases this is not the desired block for the connection.
* Fix platform blocks defaulting waterlogged to true (affects setblock)
* Fix slimy leaves suffocating players.
* Fix mud brick slabs and stairs having no proper tool.
* Fix wrong blocking model on broad axes
* Fix potential crash if a modifier model exists on large but not small or vice versa

### Books & Language

* Merged the melee/harvest material sections into a single section. Also merge the ranged material sections into a single section. This keeps the index to a much more manageable size.
* Encyclopedia pages no longer require advancements to unlock. The above change meant too few sections still used this feature, and ultimately there was not much gained by it.
* Material pages no longer list composites from the material to itself (e.g. oxidized copper from copper)
* Many typos fixed, too many to list
* Fix tool pages in materials and you loading from the wrong folder
* Fix book index links not working for sections with modifiers in multiple groups
* Fix tooltip overlap on material pages

### Translation

* Update zh_tw localization (thanks StarlightCraft!)
* Update Japanese translation (thanks koh-gh!)
* Update Turkish Translation (thanks imsi32!)
* Update Chinese Translation (thanks Cactusstudent and ChuijkYahus!)

### Technical & API

* Add default value to `ModifierPredicate`
* Added `ModifierHookProvider`, interface to create modules that don't serialize to JSON. It just adds default hooks so you don't have to manually specify them in the module map builder.
* Added `BasicModifier`, extraction of the base class for `ComposableModifier` which includes a builder for registering a modifier with modules statically.
* Added modifier priority command, to list all modifiers, the hooks they implement, and their priority value. Useful for ensuring hooks run in the right order.
* Moved modifier usage command from `/tconstruct modifier_usage` to `/tconstruct report modifier_usage`. Partly for organization, partly to make tab completion on `/tconstruct modifiers` easier.
* Properly mark empty book sections as `no-load`, prevents possible weird errors.
* Material render info will now skip stitching fallback textures that are never used by any material.
* Modifier recipes now take advantage of the cached tool instance to speed up recipe matching. Likely won't be noticable, but every little bit helps.
* Fix a potential race condition when loading material textures
* Fix log spam from spilling fluid packet not properly setting handled (why does the API even require this?)
* Fix ordering of tool part sprites in the texture generator not being consistent, causing the file to "randomly" change. Order is now consistent, but it might cause the order to swap when you run datagen.
* Fix wrong recipe serializer in ageable severing recipes
* Fix wrong generics on material registry get tag values
* Fix modifier slot module ignoring its conditions (was unused but existed in datagen)
* Fix mob effect module serializing target condition to `entity` instead of `target`.
* Fix conditional melee damage module not serializing attacker condition.
* Fix HasMaterialPredicate not serializing index
* Fix tank capacity module scale capacity being ignored

## Next 1.19.2 Release

> *Last updated after [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/0243464a71905a95b46ec88eeaa6e19de903deef)*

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