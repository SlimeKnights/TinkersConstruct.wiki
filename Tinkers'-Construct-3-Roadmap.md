## Next build

Features in the next build for 1.18.

### Modifiers

* Added depth strider, works like the vanilla modifier
* Make soul speed more consistent with vanilla
* Crystalshots go ding instead of twing
* Prevent enderporting arrows from teleporting you if the arrow is in another dimension
* Bows, armor, and flint and brick now get luck instead of looting. Turns out giving them looting led to an accidental exploit with modifier slots
* Merge tool and armor haste into one modifier
* Merge tool and armor knockback into one modifier
* Projectiles now ignite targets for longer at higher levels of fiery
* Speedy now works on held tools, though is not craftable still
* Fix insatiable not properly boosting ranged damage
* Fix crash on removing tool belt

**Modifier crystals**

* New item for applying a modifier without paying its standard item cost
* Useful for modpack makers if they want to gift modifiers without them having other uses
* Can be obtained by extracting enchantments from books or enchanted tools in the modifier worktable
* Can also be obtained by extracting modifiers from a tool, as an end game version of modifier removal

### Tools

* Flint and brick now has 1 level of scorching
* Mattocks now have sticky instead of knockback
* Fix crossbows shooting fireworks too low
* Fix longbow model holding the longbow at the wrong spot

### Smeltery

* Smeltery controllers, seared drains, seared ducts, and seared chutes all support crafting from any seared to get the texture
* Foundry controllers, scorched drains, scorched ducts, and scorched chutes all support crafting from any scorched block texture
* All of the above also have a 3D model now (which it turns out made it easier to implement the above feature)
* There is a new config option if you wish to show just one variant of each in JEI, just like the tables or anvils

### World

* Slimy dirt can now be casted using liquid slime on dirt
* Slimy dirt can now be blasted to produce slime crystals

### Advancements

* Added bamboo to material master
* Update abilities for ability advancement
* Fix material master using the wrong variant of bronze

### Language

* Remove square brackets from trick quiver selection notification
* Rename weapon categories to melee
* Mention bows in lightweight tooltip
* Fix grip stat tooltips being wrong
* Fix impaling having the wrong tooltip
* Fix wrong quick charge max level
* Fix shield strap saying its an ability

### Data Packs

* Stat boost modifier can now assign tool actions
* Added `tconstruct:fast_item_use` volatile flag, will be used later for travelers shields
* Added mob effect modifier, for a modifier that adds effects on melee, ranged, or armor counter
* Added tags for making metal or slime based items embellishable more easily, and for dyeable armor
* Added recipes for cobalt and enderslime embellishments, not any use in the base mod but useful for addons
* Added config option for repair kit quality
* Added recipe type for a material to repair tools with a modifier

### JSON Things Compat

* Can add tinkers items using JSON Things
* Supports adding tool parts, repair kits, tools, bows, crossbows, and armor
* More information can be found [on our wiki](https://github.com/SlimeKnights/TinkersConstruct/wiki/Tinkers'-JSON-Things-Plugin)

### API

* Added enchantment to modifier mapping. By default we support vanilla, Cyclic, Ensorcellation, and Wall Jump
* Added modifier predicates, used in many recipes related to modifiers. Will likely migrate `ModifierMatch` to something similar in the future.
* Worktable recipes now include additional context in some hooks
* Add method to register crossbow item predicates
* Fix typo in ID for repulsive
* Change ID for the Worktable modifier tab to strongly encourage it to show after modifiers

## Before 1.19

These are features that we would like in a release before we work on 1.19, or features we are currently working on. This is not to say after these features are done that 1.19 will be the next goal, simply these are things we do not wish to move on without adding. Depending on Mojang's roadmap for 1.20, some of these features may get delayed, the sort below is mostly a priority sort.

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