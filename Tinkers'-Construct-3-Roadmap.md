## Final 1.16 build

1.16 is currently planned to receive at least 1 more build with a few features and bug fixes. The following are possible 1.18 features to get backported into the final build.

### General

* Consider smooth basalt blast furnace recipe
* Fix bone models having the wrong display properties

### Smeltery

* Casting recipe for magma from blazing blood
* Craft seared reinforcement using scorched stone as well
* Deprecate blank gold casts. Recipe usages move to either gold ingots or any cast variant now
* Marked seared blocks as "fire" to mob pathing when the smeltery is active, should prevent pathfinding from accidently killing pets

### Tools

* Adjust slimeskull durability so repair makes more sense (committed)
* Move keybinds to their own control category (committed)
* Looting on chestplates is now an upgrade instead of an ability, and properly requires unarmed
* Added two new binding only materials: ancient hide and darkthread
* Allow wood tool parts to be crafted using bamboo
* Fix armor enchantment glints
* Fix random material deserializer in tool loot condition (committed)

### Modifiers

* Added protection as a new ability modifier. Grants 6% general protection at level 1 on each piece, and 4% at level 2 or more.
* Diamonds now only give +250 durability on armor, as vanilla armor seems balanced at lower durability
* Autosmelt has a new recipe using coal and a blast furnace
* Add four new embellishment types: debris & obsidian for plate, and clay & honey for slimesuit
* Consider backporting Killager and emerald tweaks
* Update interaction modifier recipes to use cobalt
* Fix some modifiers causing you to have 3 hands when holding a map (committed)

### World

* Add config option for dragon scale drop
* Allow configuration over both spacing and separation of slime islands, should reduce chance of many islands in a small area
* Fix some trapdoor variants not orienting properly
* Fix skyslime grass on enderslime dirt having the wrong model

### Textures

* Recolored old copper textures and used for hepatizon, as that one never got proper textures
* Nahuatl now uses wood textures as a base, and several repair kit only materials use rock or wood (committed)

### Book

* Correct header for weapon abilities in mighty smelting

### API

* Data loaders now have timers so we know if any are taking excessive amounts of time
* Modifier recipes now support stacks of modifiable items. Not used internally, but an addon requested it

## Near future breaking changes

This section notes some upcoming changes to 1.18 that may break addons. Ideally most of them will be done before the next alpha.

### Dynamic modifiers

Allows modifiers to be registered using JSON. Will change how a lot of current modifiers are structured, and will mean any code doing modifier ID lookups or syncing modifier lists over the network will need to change.

## Before release

This section contains features that we want done before marking the mod as release. It will ensure the mod has most of the content Tinkers' Construct is known for and few unfinished features.

### Documentation

**Datapacks**

* Document material creation

### Resources

**Worldgen**

* Update ender slime island foliage to a chorus like plant
* Add purple end slimewood variant. No logs, just planks will be available

### Tools

**Possible tool types**

Tools that I would like to include, but may not make it before the first beta

### Crafting

* Modifier workstation
    * Allows modifying modifiers on a tool, such as changing key modifiers or changing visual order

### Tools

**Tool types**

* Bows
* Crossbows
* Shield
* Battle Sign

**Materials**

* Tier 1: Chorus (partially implemented as slimeshells use it to repair)
* Tier 1: Split flint into variants, notably basalt but possibly a couple more. Needs a name for the base material
* Tier 2: End Stone
* Tier 4: Bauxite

**Modifiers**

* Mending
    * New general ability
    * Requires something from the end to craft, or maybe soul forge
    * Tool repairs on XP pickup
* Blocking
    * Battle sign ability as a modifier
    * If used on a battle sign, upgrades to full blocking like shields
* Bow modifiers

### Ore

* Add bauxite ore to the end

### Smeltery

* Ability to pour non-forge fluid containers into tanks and drains
    * Implement using a datapack registry (possibly recipes) to produce a mapping from itemstack to fluid + container.
    * Possibly allow the inverse, or leave that to datapacks.

### Compat

* Immersive Engineering compat between spilling and chemical thrower

## Long term content

This section just describes some content that will be in the mod eventually, but is after the mod is officially marked as release. Most of this content will not be included until 1.17+.

### Smeltery

* Smeltery interface (possibly)
    * Allows accessing the UI fluid tank
    * Comparator signal for tank level
    * On pulse, switches fluid order (bottom to top? Top to bottom?)

### Crafting

* Soul Forge
    * Include new book or add to nether book
* End Smeltery (upside down/gasses)
* "Smeltery sandwich"

### Tools

**Tool types**

* Boomerang
* Spear
* Fishing Rod

**Modifiers**

* Throwing
* Charge attack modifier

**Materials**

* Tier 3: Dragonstone, Hollow
* Tier 4: Soulsteel
* Tier 5: KnightSlime, Ebonite, Alexandrite

**Part Builder**

* Add part forge? the tier 3 version for crafting large parts
* Better sorting in UI

### Resources

**Worldgen**

* Ichor slimes
* Ichor slime islands?