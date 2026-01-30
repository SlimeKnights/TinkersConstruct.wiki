# Mantle

Last updated: https://github.com/SlimeKnights/Mantle/commit/09803aae3aac07a31c8303fb0109148421793764

Increased network version to 2. While this was done due to breaking changes on the network, thats not unique to this build; I just keep forgetting to increment network version.

## Data packs

* Added `mantle:soulbound` item tag. Any items in this are kept on the player upon death.
  * Soulbound logic is reusable in mods like Tinkers' Construct by just using the NBT key from `MantleEvents` in `LivingDeathEvent`.
* Added `mantle:elytra_flying` entity condition.
* Added `mantle:has_loot_context_set` loot condition to allow running a global loot modifier on all loot tables of a type (e.g. entity loot tables).

## Utility

* Added `FluidPredicate`, like `ItemPredicate` but for fluids.
* Added helpers for building HTML. Will be used in the future book export to HTML feature. For now consider them unstable.

### Loadable

* Added `LazyRegistryLoadable` for non-vanilla registries such as Forge Registries.
  * Used in `Loadables#FLUID_TYPE`.
* Optimize enum loadable fields when written to the packet buffer.

## Commands

* Added `/mantle hunger` command to add or set hunger levels. I cannot tell you how many times I needed to test a less full hungerbar.

## Books

* Added new linebreak option to force a newline, useful in bulleted lists. Should be more stable than any of the `\n` based approaches. Works in book JSON.
* Added helper to `TextData` for null-safe grabbing of the text contents (as its possible by some means to end up with null text).
* Fix columns in index builder breaking if the last list item was split across lines.

## Translation

* Added Russian Translation (#238, thanks @deaddiesel!)

# 1.20.1

Last updated: 3.11.2 release

# 1.19.2

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/451172af932c9a8a55ac5ad283dbbd4d5e00d208

## Tools

* Fix daggers not being stackable.
* Fix Tinkers' Anvil resetting names set by vanilla Anvil on any modification.
* Fix battlesign using dagger modifier textures.

## Misc

* Fix wrong tooltip color on cheese (#5276).
* Improve stability of fluids in the smeltery drain.
* Fix potion fluid not showing in JEI.
* Fix errors loading generator part textures causing the command to fail with no error output.

# 1.18.2

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/c3038dae25bfd6426f9a6e26f07770d52c150cc7

## Tools

* Fix haste modifier applying twice on harvest tools (#5273)

## Misc

* Fix wrong tooltip color on cheese (#5276).

# Metalborn

Last updated: https://github.com/KnightMiner/Metalborn/commit/017b92b66feb61640702576541e5ec35d51a20b2

## Gameplay

* Make tin ore a bit more common.
* Allow transferring from a stack of held metalminds, which transfers the power then moves the drained metalmind to an empty slot.
  * Result is any combination of matching metalminds can transfer power: stacks in the slot will split while stacks in the inventory will do 1 at a time.
  * For stackable metalminds, they will transfer 1 item on right click if both are full or both are empty. Otherwise will attempt to transfer.
* Relax count restriction on unsealed rings, allowing you to use up to 8 at once. This was changed as they are so difficult to make.
* Holding shift and clicking the tap/store button on a metalmind causes all matching metalminds to do the same.
* Netherite nuggets, invested nuggets, and unsealed rings are now all fire resistant due to the netherite component.
  * Note that netherite metalminds are not fire resistant as that is difficult to do without a custom item.
* Fix shift clicking spikes out of the metalborn inventory not properly updating granted powers or lost max health.
* Fix shift clicking investiture or identity metalminds not updating the state.
* Fix metal forge having no proper tool (#4, #6, thanks @twigtarsier).
* Fixed being unable to transfer power between two unkeyed metalminds when you have identity.
* Fix identity not copying over when transferring nicrosil or a power metalmind into an empty metalmind.
* Fix metalmindds not properly calling the `onStop` hook (#7). This currently has no impact due to the unsealed rebalance.
* Fix some cases of swapping spikes dealing too little damage.

### Satchels

* Satchels are bags which can hold several item stacks.
* Satchels can be opened by right click, either in hand or in the UI like the book.
* The satchel inventory lets you not just add and remove items from the bag, but also access metalmind buttons and slots, making them ideal for swapping out metalminds.
* Satchels can be dyed like leather armor, and if renamed the new name shows in the open UI.
* Satchels come in 4 craftable variants:
  * Bronze: cheapest variant, holds 9 items.
  * Pewter: larger variant, holds 18 items.
  * Steel: immune to damage and despawning when dropped, holds 9 items.
  * Nicrosil: remains in the inventory on death, holds 9 items.
* Additionally, there is a 5th variant called the Mist Satchel.
  * Upon death, all items in the metalborn inventory are placed in a single mist satchel, making it easier to collect and equip the items.
  * Unlike other satchel variants, you can only extract items from mist satchels.
  * Once emptied, a mist satchel will disappear.
* Satchel related config options:
  * Disable mist satchels, restoring previous behavior of dropping each metalmind separately.
  * Enable the satchel whitelist, restricting them to holding rings, bracers, and spikes. Normally they hold any item.

### Soulbound

* Rings and spikes both have soulbound variants, which will remain in the inventory on death.
* For spikes, soulbound requires and echo shard, plus a nicrosil spike and a metal spike filled with the same power.
  * In terms of gameplay, you must kill enough of the correct mob plus spike a player.
  * Remember that invested nuggets exist to change or restore your power.
* For rings, you can craft it using a full identity ring, an empty metal ring, and an ender pearl.
  * You will likely have extra identity rings after storing your identity to make unsealed rings.
  * Unsealed and soulbound are mutually exclusive ring upgrades.

### Power Rebalances

* Pewter:
  * Now grants +0.5 damage per level instead of +1.
  * When tapping health, you immediately restore it. However, you also lose the same number when you stop tapping. e.g. tapping 4 health heals 4 when you start and damages you 4 when you stop. Storing is unchanged.
* Brass and constantan:
  * Tapping heat now no longer ignites you unless you perform a melee attack.
  * The melee attack does half damage when not on fire, and no longer ignites the target (since that made it harder to hit multiple times).
  * Storing heat no longer reduces your melee damage.
* Iron now grants 0.1 knockback resistance per level instead of 0.05, meaning tapping 10 iron metalminds grants full knockback immunity.

## Compatibility

* Use common namespace tags for our entity types for spikes, letting you fill spikes from more enemies.
* Support further Cosmere metals (for use with Allomancy mods):
  * Added support for cadmium, which replaces silver if present.
  * Added support for chromium, which replaces netherite if present. Unlike netherite, chromium supports ferrings.
  * Added support for bendalloy, which replaces rose gold if present.
* Update recipes for bendalloy, nicrosil, and pewter to match the agreed upon Cosmere standards.

## Display

* Nicrosil spikes now show the metal color of the power they grant on the tip to help identify them in a chest.
* Nicrosil spikes and metalminds also now show the metal name in the tooltip, as thats often easier to remember than the ferring name.
* Fix wrong item display for nicrosil spikes.

## Documentation

* Added indexes to each section of the book.
* Added pages on new content: satchels, soulbound spikes, and soulbound rings.
* Clarify the effect of tapping investiture on the book page.
* Metal pages now have booleans to allow appending effects instead of replacing, allowing a mix of generated and manually created effects.
* Fix some potential double newlines with certain line lengths in the effect lists.
