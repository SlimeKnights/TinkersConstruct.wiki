## Next build

Features in the next build for 1.18.

### Bows

**Variants**

* Crossbows are the small variant, designed for high speed arrow launching and fireworks
* Longbows are the large variant, designed for high damage projectiles

**Materials**

* Bow materials are a distinct set of materials from melee/harvest materials. This means while there are many common materials, there are some unique bow materials and some unique melee/harvest materials.
    * Notably, there are no stone or osmium (compat) bows, while bows uniquely have access to bamboo and aluminum (compat)
    * In total, we have 18 bow materials, plus 5 bowstrings so far. Additional materials are planned.
    * We also have 12 compat bow materials which are enabled if a mod adds the relevant materal
* Bow limbs affect bow durability, accuracy, drawspeed, and arrow velocity (which in turn affects damage)
* Bow grips affect bow durability, melee attack damage, and accuracy
* Bow limbs, grips, and bowstrings all add traits designed with ranged weapons in mind

**Modifiers**

* Support all existing modifiers related to durability
* Most right click interaction modifiers work on bows, but are activated on left click instead
* Experienced and looting are both available, affecting monsters killed by arrows fired from this bow
* Diamond boosts bow projectile damage, longbows can receive power to further boost projectile damage
* Netherite boosts arrow velocity
* Emerald boosts bow accuracy. Trueshot and blindshot increase or decrease accuracy further
* All bows can receive fiery (flame), punch, freezing, piercing (not vanilla), impaling (piercing in vanilla), and necrotic to boost arrows
* Bows can also receive multishot, crystalshot (infinity), and quivers
* Crossbows can receive quickcharge to boost drawspeed and receive sinistral to allow better crossbow dual wielding
* Longbows can receive scope to zoom in on the target

### Modifier changes

* Instead of lustrous (platinum) boosting mining speed of ores (which overlapped a lot with blasting or melting), it now causes ores to drop bonus nuggets
* Zoom is now an upgrade, and can be applied to any tool that supports right click interaction to make it act like a spyglass
* Soulbound now will keep armor and the offhand items in the same slot upon respawn
* Fix deletion bug with shift clicking items into pockets or other inventory modifiers

**Unarmed**

* Chestplates can now receive melee modifiers to boost left click attack without needing to apply unarmed. This means it only costs upgrade slots to have good left click damage
* If you wish to punch with the offhand, you now apply the ambidextrous modifier, any tools that had unarmed applied before this update will automatically receive ambidextrous in its place

### Smeltery

* Smeltery detection logic has been improved to better work with future multiblocks. This shouldn't cause any broken smelteries, but may change the block marked as "invalid" during building
* Pewter now is alloyed from tin +lead if tin is available, for compatibility with Alomancy. If no tin is available, it will continue to use iron + lead.
* Allow casting potions and tipped arrows.
* Fix stack size 1 slimy bottles not returning their bottles when drunk.

### Books & Language

* Guidebooks have all been updated with information on crossbows and longbows
* Big thanks as usual to Shiny for helping keep the books up to date
* Fix various typos and inaccuracies from older content
* Update Japanese Translation (thanks TwelveYO21)
* Update Chinese Translation (thanks Cactusstudent and ChuijkYahus)
* Add a new translation key for the format of a tool name, to allow languages to change the separator or switch the order of the words if desired

### JEI

* Tools in JEI now show variants for binding only materials
* Fix tools in modifier recipes not showing the focused tool (showing all valid tools instead)
* Fix usage on a slimeskull not showing valid modifiers

### Misc

* Slimy ferns and saplings can now be placed in flower pots
* Fix free sponge when removing modifiers using venom
* Fix occasional loss of sponge when using wet sponge to remove modifiers
* Fix AOE block breaking not spawning particles for all the blocks
* Fix item deletion when using a bundle to take items out of the crafting station
* Fix various crashes and otherwise unwelcome behavior when opening our UIs in spectator mode. Please let us know if any blocks do not work as expected.
* Fix modifier log missing texture config being ignored.

### API & Internal

**Rework modifier priority**

* Modifiers with the same priority now fallback to the order they were added.
* As a result of this change, tools that have internal modifiers like tilling now use the craftable one instead as the new modifier overrides it
* Many internal modifiers will also show in the tooltip now instead of being hidden
* You can use the modifier worktable to resort modifiers to choose which modifiers act
* Some modifier priorities may need to be adjusted as part of this change for those that should have consistent behavior
* Firestarter modifier now exposes the `light_fire` tool action. If you make a mod that adds extra behavior to flint and steel, check for that tool action for tinkers compatability. If you do not know how tool actions work, ask on our discord.
* Added block transform modifier hook for addons wishing to add modifiers that run post block transform

**Modifier hooks**

* New mergable system for modifier functions
* Use `registerHooks` to implement the hooks on a modifier
* In the future, will make it easier to write JSON modifiers as we migrate existing hooks
* Currently, all hooks using the old system have been migrated, as well as various new methods
* Pay attention to deprecations on methods to keep track of what has been migrated
* Implement hook fired post block transform (thanks Pyre540)

**Stat type fallbacks**

* Trait JSON now supports two custom internal types, `tconstruct:melee_harvest` and `tconstruct:ranged` which act as a fallback for any stat types in that group.
* If a stat is missing a specific trait set, it will try the fallback before the default traits.
* Addons can register their own fallbacks for custom stat types they add

**Left click modifiers**

* Bows and longbows support running modifiers on left click
* Any interactions that require holding down right click cannot be used on left click, but most other modifiers can be implemented
* You likely will want to migrate any existing interaction modifiers to the new hooks to get support

**Tool tags**

* Deprecated one handed and two handed, that system while nice in theory ended up being too cumbersome
* Added interactable left, interactable right, and interactable armor for the three types of tools that can run interaction hooks. The hooks also now pass a parameter for the type. By default, anything using the deprecated one handed or two handed tags are added to interactable right
* Added ranged tags for bows, longbows, and crossbows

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