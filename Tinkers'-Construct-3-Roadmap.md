## Near future breaking changes

This section notes some upcoming changes to 1.18 that may break addons. These will be done as part of 1.18.2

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