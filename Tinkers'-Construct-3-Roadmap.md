## Final 1.16 build

1.16 is currently planned to receive at least 1 more build with a few features and bug fixes. The following are possible 1.18 features to get backported into the final build.

### Tools

* Update slimeskull durability to make repairing less expensive
* Fix custom armor not always showing the enchantment glint
* Fix plate armor being repaired with manyullyn instead of cobalt

### Materials

* Added config to disable dragon scale drops
* Added darkthread, a binding only composite of obsidian and string that grants a tool looting
* Added ancient hide, a binding only composite of ancient debris and leather that grant a tool fortune
* Tweak textures of nahuatl by using wood as a base
* Tweak textures of several materials that only exist as repair kits
* Fix invariant being backwards
* Fix random material deserializer crashing (used for tools in loot tables)
* Fix bone items having wrong orientation in hand
* Fix some compat material recipes not disabling properly when the material is not present

### Modifiers

* Added protection modifier, a new ability providing general protection. Together with the defense slot modifiers, armor can now reach levels of protection comparable to netherite armor
* Added clay and honey as embellishments for slimesuit
* Added obsidian and debris as embellishments for plate armor
* Move tinkers keybindings to their own category
* Diamond now only boosts armor durability by 250 instead of 500 to be more inline with vanilla diamond armor
* Improve tooltips on several modifiers, notably adding a tooltip to temperate
* Fix extra hand when holding map with some armor modifiers

### Modifier recipes

* Netherite embellishment now costs nuggets instead of ingots
* Exchanging and autosmelt can now be added to all harvest tools instead of just "primary" harvest tools
* Players now have a higher drop rate of heads from severing, making it possible to get 100% drop rate with the right modifiers
* Interaction modifiers such as tilling and pathing now use cobalt instead of netherite scrap in the recipe
* Allow creating seared reinforcement using scorched stone, for nether runs
* Looting on chestplates is now an upgrade, and now properly requires unarmed to make it more clear it only affects unarmed attacks
* Make autosmelt recipe a bit cheaper, making it possible with overworld resources
* Fix toolbelt having a max of level 1

### Smeltery

* Discourage mobs from pathfinding into an active smeltery or foundry
* Cast chest can now be crafted using any cast type. This is more consistent with the recipe in 1.18, where blank casts no longer exist
* Add recipes for casting magma using blazing blood and slime

### World

* Fix skyslime grass on ender dirt having the wrong texture
* Fix trapdoor textures orienting wrongly when opened

### Books

* Improve page for repair kits
* Fix some typos in books

### Data

* Added timers to data loaders to keep track of how fast they load
* Make model caches concurrent, I am told some performance mod causes a crash if they are not concurrent, and its a trivial fix
* Make modifier recipes support stackable tinker tools. We don't use this feature internally, but an addon requested it
* Tool stat JSON have better merging logic across multiple datapacks. Now instead of needing to provide all stats, you only need to provide the ones you change. For example, you can change the harvest level of a material without being forced to override its durability, attack damage, and mining speed
* Make texture scanners less likely to fail if the order of resource loading changes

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