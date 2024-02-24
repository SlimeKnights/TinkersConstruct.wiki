## Next build

Features in the next build for 1.18. This list was last update after [this commit](https://github.com/SlimeKnights/TinkersConstruct/commit/7cc4a7360c8e7ec873b48d629784b68f0b541dad).

### Tools

* Renamed "Attack Damage" to "Melee Damage" to make it more clear it does not affect arrows
* Renamed "Projectile Damage" to "Projectile Power" as some new modifiers use the stat for non-damage reasons
* Renamed "Harvest Tier" to "Mining Tier" as all melee stats started with "Melee", so it makes sense mining stats start with "Mining"
* Excavators now apply the "bonk" particle on attack, from frypans in TiC 2
* Pickadzes no longer get bane of sssss for free, and mattocks no longer get sticky. This was partly done as sticky is being removed, and partly as both tools do so many harvest things that the melee trait feels kinda tacked on.
* Kamas once again start with tilling like they did in 1.16. This means either a mattock or a kama lets you till, giving a bit more flexability in getting that important modifier. If you manually added tilling to your kama, consider salvaging it using the modifier worktable
* Fix indestructible tools despawning after 10 minutes

#### Enderslime Staff

* New staff variant made from enderslime crystals, nahuatl, and netherite. Repaired with nahuatl
* Starts with reach 2, 3 upgrade slots, 1 defense slot, and 2 ability slots
* Higher block amount than other staffs save earthslime staffs
* Recipe may change as future content gets implemented

### Modifiers

* Emerald now grants a 50% repair bonus (sorta like the cultivated modifier)
* Many ranged modifiers got the applicable tag adjusted to allow new modifiers to use the applicable modifiers. Some got broadened from `BOWS` to `RANGED`, some the opposite, and some special cased to allow staffs specifically.
* Disallow applying a swappable modifier recipe (e.g. rebalanced) if that variant is already on the tool
* Scope now works on crossbows and on staffs that are charging up
* Bucketing now has the default priority, so you can reorder it more freely
* Fix tool belt salvage not having a max level
* Fix too little fire protection on staffs and shields. The fire tick time reduction from fire protection requires modifying the vanilla enchantment, which is tied behind a config option just in case it breaks something.
* Fix spilling effects not properly applying partial levels after level 1
* Fix vanilla enchantments added via modifiers sometimes receiving arbitrarily inflated values on tools

#### Sling Modifiers

* Added flinging, causes you to launch away from the targeted block (like earthslime slings)
* Added springing, causes you to leap forward in the air (like skyslime sling)
* Added bonking, causes the targeted mob to fly away (like ichor sling). On melee tools, bonking deals damage when targeting (like frypans in TiC 2)
* Added warping, causes you to teleport forwards
* All sling modifiers support using power and velocity to boost the distance, and can reduce draw time with quick draw
* Flinging, springing, and bonking also are boosted by knockback, for when they are used on melee tools
* In 1.19, slime slings will be removed in favor of these new modifiers.

#### Counter attack

* Fiery and freezing now both work on armor as new counterattack effects
* Freezing also works on melee tools now
* Sticky is no longer craftable, will likely be removed in 1.19 as its just inferior freezing
* Wetting now only applies if the damage is not blocked, notably meaning you won't consume fire resistance potions from fire damage if the effect is active.

#### Spitting

* Launches fluid from the tools tank as a projectile that behaves like llama spit
* Projectile applies an effect to the target
* Can be applied to any tool that interacts on right click (mostly melee weapons and staffs)
* Higher levels launch more fluid like multishot
* Staffs can receive power to boost the amount of fluid in each shot (which makes the effect stronger)
* Staffs can also receive velocity to boost the speed and range, and drawspeed to fire faster
* Staffs can receive punch to boost the knockback of the fluid

#### Blocking

* Can now be applied to longbows and crossbows to block while you charge up. Don't ask how you shoot straight from a sideways bow.
* With tools that have modifiers that charge up (like sling modifiers or spitting), blocking can be applied to block as it charges.

#### Piercing rework

* Costs pointed dripstone instead of cactus
* Instead of dealing extra damage that ignores armor, now cancels 1 point of armor per level
* Grants a flat melee damage boost of 0.5 per level
* Reduced max level to 3; by combining vein hammers and bone that means a max of 9 levels
* Renamed to pierce to better disambiguate from the vanilla enchantment
* Thorns no longer grants piercing to unarmed attacks, unarmed uses the same pierce modifier as tools now.
* Old behavior still exists under the ID `tconstruct:piercing`, with the new behavior under `tconsturct:pierce`. This also means old tools will still be using the old version of the modifier, you can use the modifier worktable to manually migrate if desired.

### Smeltery

* Made powdered snow a fluid so you can store it in tanks. May get a use in recipes in the future
* Added tinted seared glass and tinted scorched glass, can be used to build a smeltery/foundry with windows without letting light through, because that might be useful
* Added seared soul glass and scorched soul glass, can be used to build a smeltery/foundry but can also be walked though to make easy doors into the structure
* Pistons now break seared tanks instead of being blocked, and dispensers can place seared tanks. Has some neat potential smeltery automation.
* Fix scorched glass not being registered to its block entity properly. This could possibly cause issues breaking a foundry with a large window after a reload, however the lack of reports suggests that it somehow did not break anything?
* Fix some recipes using tanks allowing filled tanks, causing the fluid to get consumed instead of the tank itself

### Guide

* Modifier pages no longer show "missing modifier" if the modifiers recipe is removed, should make the book more usable if packs change recipes.
* Filtered the tool lists on many modifier pages to show only tools relevant to the topic for modifiers that have different effects based on tool type. For instance, fiery works differently on bows vs swords, so now the bow page displays just bows in the tool preview.

#### Advancements

* New Advancement: Netherite Tier - create a tool with the netherite harvest tier
* New Advancement: Perfect Aim - create a bow with 1.0 accuracy
* New Advancement: One Shot - create a melee weapon that does 21+ flat damage
* Goal of these was mostly to test out some new datapack tool predicate features, will be useful in the loot modifier hook rework
* Updated existing advancements with new materials and modifiers

### Misc

* Added support for Diet. Tasty now counts as eating Tinkers Construct bacon, while slurping fluids are all mapped to their related food item (with blood mapped to bottle o' blood and molten pig iron mapped to bacon).
* Fix "large" cobalt ore veins averaging 4 blocks instead of 6 making cobalt *slightly* less common than it should be
* Fix fluids tagged as water getting turned into water bottles (as the vanilla tags unfortunately do not represent water with mods)
* Fix a crash with "School of Magic" which is entirely their fault (returning null from a vanilla nonnull method), but given its a trivial fix and that mod seems to be dead figured I might as well patch it 
* Fix multiple overlapping sounds when shift clicking in part builders or tinkers stations/anvils

### Books

* Book sections on tools and modifiers now load pages based on item tags/modifier tags, meaning its possible for addons to add new pages to the books.
* Presently supported sections include materials and you (small tools), puny smelting (upgrades and slotless modifiers), mighty smelting (broad tools, abilities and defense modifiers), tinkers gadgetry (slimestaffs), and the encyclopedia (all 3 tool types, armor, and all 4 modifier types).
* Fix many typos across the books and language, probably added some new ones

### Translation

* Update Japanese translation (thanks koh-gh!)
* Update Korean translation (thanks Sn0w0wl and gisellevonbingen!)
* Update Ukrainian translation (thanks BetaCarotina!)
* Update Chinese translation (thanks ChuijkYahus!)
* Note that due to the timing of the translation updates and other book changes, even updated translations may still need some additional work. We are looking into a better way to process translations to make it easier to contribute and to get the updates faster.

### Technical

* Advanced tooltips now show material and modifier IDs for tools (though modifier IDs is locked behind config since its pretty bulky)
* Migrated aqua affinity to the vanilla enchantment, the APIs that implemented it before are now deprecated for removal in 1.19
* Starting modifier slots from the tool are now stored in volatile data instead of persistent data. This means they will automatically update if the datapack changes, and are guaranteed to be added to new tools no matter how they are created
* To make the above change work without breaking old tools, the item stack NBT `tic_persistent_data` has been renamed to `tic_persistent`. This will automatically be migrated, but the semantics of the two are slightly different so it may be worth updating code that uses the name directly.
* In recipes that support material variant inputs (e.g. composite casting), you can now use `mod:name#default` to match only `mod:name` with no variant (as `mod:name` ignores variants).
* Diamond, Emerald, and Netherite no longer apply larger effects at higher levels. This was done as it makes the modifiers a bit more efficient and we never used the higher levels in the mod.
* Skyslimes now use the modifier tag `tconstruct:slime_defense` to select protection modifiers that randomly appear on their helmets at higher difficulties.
* Adde

#### Composable modifiers

* New modifier serializer intended to replace almost all existing serializers
* Instead of having a serializer per behavior, the composable serializer handles common properties and has a registry of modules that can be added
* Modules can do things like add enchantments, add stats, add attributes, add modifier slots, etc.
* Many conditional stat modifiers are migrated to this system by taking advantage of formulas and serve as examples until we get the documentation written. These are expressed in [reverse polish notation](https://en.wikipedia.org/wiki/Reverse_Polish_notation), at this time whether we add a standard infix formula parser is undecided.
    * Formulas can take advantage of variables to give them more flexability. Loosely speaking, a variable is just an additional property from the world, tool, or other context included in the formula. Variables allows us to load those properties only for modifiers that need them.
    * We choose reverse polish notation as its much simpler to parse, and internally most infix formula parsers store the formula as reverse polish so we needed that logic anyways.
    * If you do not understand how to use it, feel free to ask for help on our discord.

#### Modifier hooks

* Many methods on `Modifier` have been migrated to the modifier hook API
* Once everything is migrated, this should make it easier to both combine modifier effects and migrate them to dynamic modifiers for flexibility

#### Modifier traits

* Modifiers can now automatically add another modifier whenever they are applied
* Main usecase is getting around technical restrictions for hardcoded modifier effects
* Can also be used for dynamically added modifiers, such as from an Iguana Tinker Tweaks style random modifier kit

### Mantle

These changes are part of the next Mantle build, many of which impact Tinkers.

#### Content

* Added a command to clear book cache without doing a full resource pack reload, should make writing and translating books more efficient.
* Fix long words causing issues in generated indexes in books.
* Fixed issue showing retexturable recipes in JEI caused by JEI changing their API in the middle of a major version.

#### Datapacks

* Added item predicates: work similarly to ingredients but only care about items, not item stacks, for use in modifiers
* Added damage predicates: match a damage source, used in many modifiers
* Added several new block and living entity predicate types. Block predicates notably got an any predicate.
* Added helpers for reading a blockstate from JSON and writing a blockstate to JSON.
* Changed fluid transfer logic to process JSON overrides before forge fluid API. In nearly every case an item will not be both (most notably we include no JSON matching fluid API using items), but this allows modpacks to override buggy behavior and will run a bit more efficiently.
* Inverted predicates are now written more compactly in JSON. The old format should continue to work, post a bug report if any JSON stops working after this update.

#### Technical

* Added additional common loaders for generic loader registries, including enum, nested, registry entry, registry set, resource location, and string. Some of these were previously in Tinkers' Construct
* Fix fluid tooltip cache not clearing on tag reload
* Fix a crash when dumb mods return null particle textures


## Ancient Tools

Ancient tools may possibly come to 1.18, but will more likely be added in a later update.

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


## 1.19 reworks

This section contains some general changes targeted at the first 1.19 build.

* Ducts (the filtered drain) will be crafted using gold instead of cobalt. This is to free up cobalt for use in the sublimery (and allow earlier access to filtered drains).

### Blood removal

After thinking it over for awhile, blood does not really have a good place in TiC 3. Originally blood was a slime substitute with a few funny plans, but mostly was a placeholder for future content that never got implemented. TiC 3 has so many ways of obtaining slime that a slime substitute is less necessary, and blood does not have enough uses in the main mod.

Blood removal will have the following consequences:

* New liquid: mud
    * Will integrate with some of the new vanilla mechanics related to mud.
    * Potential usage in obtaining dirt as well.
    * Zombie mobs will melt into mud in the smeltery (as they have all that mud from the graves they climbed out of!)
* New liquid: meat soup
    * Replaces aspects of blood as a food, in a way with less questionable morality.
    * Will be used in alloying pig iron alongside iron and honey.
    * Comes exclusively from melting edible meat (raw or cooked) in a smeltery or melting meat producing farm animals.
    * Can be casted into a bowl to eat, or onto a bone to produce hambones.
* Smeltery fallback: liquid soul
    * Liquid soul is an existing fluid from melting soul sand, used in casting soul glass
    * This allows obtaining soul glass earlier, but since liquid soul is not castable into soul sand its not a huge progression break.
    * Notable mobs using the fallback is players.
* New material: hambone
    * Replaces bloodbone as the tier 2 weapon material.
    * Same stats as bloodbone had, but the trait will be changed to Ravenous, which grants damage boost on low hunger.
    * Raging will be reused as a trait for one of the [Sublimery](#Sublimery) materials.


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