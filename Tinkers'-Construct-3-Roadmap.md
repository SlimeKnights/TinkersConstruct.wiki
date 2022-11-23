## Next build

Features in the next build for 1.18.

### Modifier Worktable

New table block for modifying your tool's modifiers.

* Crafted using seared stone and some rocks for the legs. Rocks affect the texture, can be any stone variant supported by tools
* Can remove modifiers using a wet sponge or liquid venom. This replaces the tinker station recipe
* Can hide modifiers using a potion of invisibility. Hiding can be reverted using a bucket of milk
* Can reorder modifiers using a compass

### Bottles

* Bottles can now be filled with more fluids
* All 5 types of slime (earth, sky, ichor, ender, and blood) can be put into bottles and drunk for special effects
* Magma cream can also be placed in a bottle
* Slime bottles and magma bottles can be created using the relevant congealed block in a brewing stand
* Venom can also be bottled. Drinking grants both strength and poison, or it can be used to remove modifiers

### Modifiers

* Melting modifier now allows using a smeltery or foundry controller as an alternative to the melter.

**Rebalance inventory modifiers**

* Most inventory modifiers got buffed as they were a bit too strict before.
* Pockets
    * Now has 18 slots instead of 9.
    * You can open pockets without sneaking as long as you do not have tool belt or shield strap.
* Tool belt
    * Cheaper for the initial level allowing more early game use, costing iron for the ingot.
    * Now requires slotless modifiers to add additional slots instead of a second ability slot, each using a successively more expensive ingot.
    * If tool belt is combined with shield strap, requires holding control to swap the belt
    * Can now open inventory by sneaking and interacting even without pockets
* Shield strap
    * Now requires an upgrade slot instead of an ability slot
    * Can now open inventory by sneaking and interacting even without pockets
* Pocket chain was removed. For shield strap, just add a second level. For tool belt, use the new slotless upgrades
* Spilling
    * Most metals now have unique spilling effects, many in loose reference to the Cosmere
* No refunds are given for ability slots spent on these modifiers before this update, if you wish to reclaim those slots, use a wet sponge before updating.
* Fix certain modded items being allowed in tool belts that shouldn't, notably custom shulker boxes or Create's tool box. If anything seems to be missed, there is a tag blacklist or a method that mod can override.

### Materials

* Chorus: tier 1 end material with the enderference trait that stops teleportation
* End Stone: New variant of whitestone, making that material available without zinc or tin (though much later game)

### Misc

* Obsidian can now be alloyed using mushroom stew as an alternative to water. 
* Added a config option to force enable recipes using slime crystals, by default they are changed to fallbacks if geodes are disabled
* Enchanted tools no longer have z-fighting when placed on tables.
* All bone materials now can use their respective bone in the part builder. Before bloodbone, necronium, and blazing bone were composite casting exclusive. The bone items of course still require composite casting to create.
* Improve speed of texture lookups by a bit. Does not appear to be significant in most packs, but there were some reports of long load times so I tried to improve it where I could.
* Sand casts, gold bars, and platforms can now be placed in cast chests.
* Fix clear glass not being meltable.

### Books

* Fixed protection's description.

### Technical

* Added modifier icons. Currently just shows in JEI, but will have more uses later.
* Added modifier tags, can be used in modifier match entries in recipes.
* Added material tags, can be used in random material loot tables

## Before 1.19

These are features that we would like in a release before we work on 1.19, or features we are currently working on. This is not to say after these features are done that 1.19 will be the next goal, simply these are things we do not wish to move on without adding. Depending on Mojang's roadmap for 1.20, some of these features may get delayed, the sort below is mostly a priority sort.

### Bows

* Two variants: crossbows (3 parts) and longbows (4 parts)
* Have a distinct set of materials compared to melee/harvest weapons, including some unique materials.
* Will include several new modifiers.
* Arrows will no longer be modifiable, instead many previous arrow modifiers will have an alternative you apply to bows directly (e.g. power on bows replaces sharpness on arrows)


### Fluid Cannon

* Uses bow stats to shoot balls of fluid
* Projectiles are less affected by gravity than bows, but have limited range
* Effects on hit applied based on fluid type used, same registry as spilling, slurping, and all the others

### Shields

* Two variants for the two armor sets
* Travelers shield: a lightweight shield that requires precise timing to block stronger blows but does not significantly affect travel speed.
* Plate shield: a heavy shield that can defend against most damage at the cost of movement speed while blocking.
* Shields will behave similarly to armor, with one variant but many modifier options.
* Slimesuit instead of a shield will receive slimestaffs.

### Slimestaffs

* New handheld tool made from slimewood and slime crystals
* Starts with 2 ability slots, and can be modified with various interaction based abilities, but does not work as a melee weapon.
* Will be able to use an interaction ability on left click.
* Currently planned to replace slimeslings, all current slimesling abilities will become new ability modifiers (meaning they will also work on your sword or pickaxe!)

### Ancient Tools

* Unique tools that appear as loot and cannot be crafted.
* Tools will have unique combos and each be obtained in a unique way.
* Each tool features a randomized head material which determines stats and repair material. They can additionally be modified, and may start with some random modifiers.
* Each tool combines two functions in a way not previously seen in craftable tools
* New tools include:
    * War Pick: a cross between a pickaxe and a bow, can be discovered in illager outposts or raids
    * Knight's Shovel: the shovel wielded by one of the greatest warriors of the past, found in dungeons or in the hands of zombies
    * Battle Sign: The Zisteaonian combat shield of legend, found in nether fortresses and pigmen hands
    * Ancient Trident: a throwable high range weapon, found in deep sea chests and wielded by drowned
    * And more!
* Expect the tools to be slightly stronger than craftable tools on average, at the cost of having less flexibility of materials.
* Tools will have some randomized stats balancing them in favor of one of the two functions.

### Modifiers

**Blocking**

* Not sure you need me to explain what this does
* Will be weaker than a shield, probably comparable to pre-combat update blocking

## Later future content

This section contains more long term features. Many of these features may not make it until 1.19 or later.
This section contains features that we want done before marking the mod as release. It will ensure the mod has most of the content Tinkers' Construct is known for and few unfinished features.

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

**End Ore**

* Names pending
* Unstable ore of the end
* Will explode if mined improperly
* To properly mine the ore, you need to use the melting modifier and obtain it as a liquid
* If casted into ingots, the ingots will explode after a short time
* To process the ore:
    * Place the unstable ingot in the soul forge, and extract the negative soul. This leaves a positive ingot behind
    * Place the negative soul into a hollow ingot to produce a negative ingot
* Unstable, negative, and positive are all temporary names
* At least one of the three will look like bismuth. Google pictures of it, it looks awesome
* Negative and positive will be tier 4 materials used in alloys. Unstable may be used in other crafting recipes but cannot be used as a material

### More Materials

* Tier 4: Soulsteal, Shaluth, Dragonstone, Hollow, Chromata
* Tier 5: Alexandrite, Ebonite,  Matthium, and KnightSlime

### Later modifiers

**Gardite**

* The ultimate tier modifier. Boosts the tool based on the number of low tier materials

### Soul Forge

* End multiblock, suck the souls out of materials and put into other materials
* Allow for the creation of hollow, soul steel, and other cool tool materials
* New way to add modifiers to tools

### Sublimery

* Upsidedown smeltery unlocked at the end of the nether
* Created using slimestone (slime on calcite) and queens slime
* Allows melting items into gases, processing redstone, ichor, glowstone, experience, lapis, and dragon's breath
* Can melt entities into experience
* Cannot hold liquids, only gases
* Allow redstone, glowstone, and lapis to make chromata, a new tool material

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

**Spitting**

* Helmet modifier to spray fluid on your enemies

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

## Weird ideas that need more work

**Smeltery interface**
    * Allows accessing the UI fluid tank
    * Comparator signal for tank level
    * On pulse, switches fluid order (bottom to top? Top to bottom?)