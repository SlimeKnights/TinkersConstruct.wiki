## Next build

Features in the next build for 1.18.

### Shields

**Mechanics**

* Shields are crafted like armor, with two variants
* Shields have a block amount stat, which determines the maximum damage it can block. If an attack does more damage than the max, it is reduced by the stat.
* Shields also have a block angle stat, determining how wide of an area they protect. It ranges from 0 to 90 degrees on both sides (90 degrees is vanilla shields)
* Shields can receive armor, toughness, and knockback resistance. All three stats apply in either hand, even when not blocking

**Modifiers**

* Shields can receive protection modifiers, which work identically to armor. This lets you further increase your protection amount to effectively protect against all 5 main damage types.
* Shields can receive counterattack modifiers as upgrades. They only apply when blocking, but are twice as effective as on armor
* Shields can receive interaction modifiers, which apply on left click like bows.
* Shields can have their wood dyed and their metal embellished, to help them fit your armor set visuals

**Travelers Shield**

* Crafted from copper and wood
* Has 3 upgrade slots, 2 defense slots, and 1 ability slot
* Blocks up to 10 damage per attack, with a block angle of 45 degrees
* Allows the player to move at nearly full speed while blocking

**Plate Shield**

* Crafted from cobalt and wood
* Has 1 upgrade slot, 4 defense slots, and 1 ability slot
* Blocks up to 100 damage per attack, with a block angle of 90 degrees
* Starts with 2 toughness which applies even when not attacking

**Blocking Modifier**

* Blocking is a modifier that can be applied to any held tool, enabling it to block like classic swords.
* Most tools have a block amount off 5 with a block angle of 60 degrees

### Slime Staffs

**Mechanics**

* Slime staffs are tools that do nothing. However, they start with at minimum 2 ability slots to make them do something
* They are not melee tools, but do count as armor (meaning they can get an armor value from diamond, netherite, and alike)
* They support interaction modifiers on both right click and left click. A worktable recipe lets you decide for each modifier where to use it

**Modifiers**

* Slime Staffs can receive any existing interaction modifier, such as blocking, bucketing, pathing, or glowing
* Slime Staffs given spilling use it on interaction, allowing you to apply spilling effects to a target without damaging it
* Slime Staffs can also receive slurping, for applying effects to the player directly
* Slime Staffs are "overslime friends", meaning they can receive overslime without penalty

**Skyslime Staff**

* Made from skyroot, rose gold, and skyslime crystals
* Starts with 5 upgrade slots and 2 ability slots

**Earthslime Staff**

* Made from greenheart, cobalt, and earthslime crystals
* Starts with 2 upgrade slots, 3 defense slots, and 2 ability slots

**Ichor Staf**

* Made from bloodshroom, queens slime, and ichor crystals
* Starts with 2 upgrade slots and 3 ability slots

### Other tools

* Daggers now stack to 2 when undamaged. While stacked, they cannot be used, but they can be modified; ideal for creating matched pairs of daggers.
* Disallow luck on chestplates. Too few people understood that it only worked on unarmed, which is a niche enough usecase that scrapping it in favor of clarity is good
* Fixed some weirdness with using modifier crystals and multi-level recipes such as luck and tool belt
* Fix modifier crystals potentially breaking JEI on servers
* Fix firing a bow with too little velocity deleting arrows
* Fix "fast use item" (used by Tinkers' Things shortbow and the Traveler's Shield) causing super speed in some situations

**Protection Rebalance**

* All conditional protection modifiers now grant 10% protection per level
* Protection now grants a flat 5% per level, and is capped at 1 level per piece. This allows me to increase protection amounts without worrying you will go too high once you have draconic.

**Rebalanced Modifier**

* This is not another rebalance, but rather a modifier called rebalanced.
* Rebalanced grants +1 modifier slot, but you get to choose the type
* All variants require gilded blackstone, or once you are late game dragon scales work just as well
* To add +1 upgrade slot, you need to pay skyslime crystals and rose gold
* To add +1 defense slot, you need to pay earthslime crystals and cobalt. This slot can be placed on most tools, taking advantage of the shield/staff defense slot mechanics
* To add +1 ability slot, you need to pay ichor and queens slime. This also causes you to lose an upgrade slot.
* If you try to apply rebalanced a second time, it will replace the original (meaning any original slots are lost)

### API

* Added new recipe type for a modifier that has different slot requirements each level but the same inputs
* Added improved API for modifiers that are used by charging the tool
* Tool Definitions now support custom modules being registered to them, works similarly to modifier hooks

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


### Sublimery

* Upsidedown smeltery unlocked at the end of the nether
* Created using slimestone (slime on quartz) and queens slime
* Allows melting items into gases, processing redstone, ichor, glowstone, experience, lapis, and dragon's breath
* Can melt entities into experience
* Cannot hold liquids, only gases
* Alloy redstone, glowstone, and lapis to make chromata, a new tier 4 tool material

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

**Teantium Ore**

* Unstable ore of the end
* Will explode if mined improperly
* To properly mine the ore, you need to use the melting modifier and obtain it as a liquid
* If casted into ingots, the ingots will explode after a short time
* To process the ore:
    * Place the teantium ingot in the soul forge, and extract the shaluth and soulsteel souls. This leaves behind hollow
    * Place the two souls back into separate hollow ingots to use
* Shaluth and soulsteel will be tier 4 materials used in alloys. Unstable may be used in other crafting recipes but cannot be used as a material

### More Materials

* Tier 4: Soulsteal, Shaluth, Dragonstone, Hollow
* Tier 5: Alexandrite, Ebonite, Matthium, and KnightSlime

### Later modifiers

**Gardite**

* The ultimate tier modifier. Boosts the tool based on the number of low tier materials

### Soul Forge

* End multiblock, suck the souls out of materials and put into other materials
* Allow for the creation of hollow, soul steel, and other cool tool materials
* New way to add modifiers to tools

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