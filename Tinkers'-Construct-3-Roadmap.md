## Final 1.16 build

1.16 is currently planned to receive 1 more build with a few features and bug fixes. The following are possible 1.18 features to get backported into the final build.

### General

* Add gold, iron, copper, and cobalt platforms, a new decorative block with unique connection behavior
* Add gold bars
* Fix bone models having the wrong display properties

### Smeltery

* Deprecate blank gold casts. Recipe usages move to either gold ingots or any cast variant now
* Marked seared blocks as "fire" to mob pathing when the smeltery is active, should prevent pathfinding from accidently killing pets
* Added geore support for smeltery melting

#### Ores

* Foundry byproduct amount config option

#### Automation

* Scorched basin and table now require a cast to perform recipes, making it better for composite automation
* Gold platforms and gold bars can be used as a "blank cast" in scorched basins and tables
* Casting tables now swap the input and output when applied a redstone pulse. Helps with automating cast creation or swapping casts
* Casting tables have better comparator behavior
    * Signal strength of 0 means empty
    * Signal strength of 1 means it has a cast
    * Signal strength of 2-10 means a recipe is in progress with between 0% and 99% fluid required
    * Signal strength of 11-14 mean the recipe is cooling, from 0% to 99% cool
    * Signal strength of 15 means the recipe is done cooling an has an output

### Tools

* Adjust slimeskull durabilities so repair makes more sense
* Move keybinds to their own control category
* Fix random material deserializer in tool loot condition

### Modifiers

* Added protection as a new ability modifier. Grants 6% general protection at level 1 on each piece, and 4% at level 2 or more.
* Consider splitting haste into mining and attack speed, using another item as a temporary recipe
* Diamonds now only give +250 durability on armor, as vanilla armor seems balanced at lower durability
* Improve performance of modifier hooks a bit
* Autosmelt is not crafted using blazing bone
* Fix some modifiers causing you to have 3 hands when holding a map

### World

* Allow configuration over both spacing and separation of slime islands, should reduce chance of many islands in a small area
* Fix some trapdoor variants not orienting properly
* Fix skyslime grass on enderslime dirt having the wrong model

### Textures

* Recolored old copper textures and used for hepatizon, as that one never got proper textures
* Nahuatl now uses wood as a base, and several repair kit only materials use rock or wood

### Book

* Correct header for weapon abilities in mighty smelting

### API

* Data loaders now have timers so we know if any are taking excessive amounts of time
* Modifier recipes now support stacks of modifiable items. Not used internally, but an addon requested it

## Near future breaking changes

This section notes some upcoming changes to 1.18 that may break addons. Ideally most of them will be done before the next alpha.

### Tooltip colors

Modifier and harvest level tooltip colors are extracted, changing a lot of the modifier constructors. Change is relatively straightforward, but was not practical to do without a breaking change.

### Material variants

Allows materials to be specified as `<modId>:<name>#<variant>` (or `<modId>:<name>` for the default variant) to give a material with one set of stats and traits multiple texture and name variants. A prime example of this is rock, which has stone, granite, andesite, diorite, etc. as variants.

Variants can also have different recipe usage, such as melting bronze tool parts into either tinkers or tin bronze.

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
* Added purple end slimewood variant. No logs, just planks will be available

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

* Bow modifiers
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