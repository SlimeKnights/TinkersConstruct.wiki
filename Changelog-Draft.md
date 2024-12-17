Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/e6c461723bf7f4150a7ef6707d6e4a9e4341c808

## Ancient Tools

* New tool variant which must be found in loot instead of being crafted.
* Designed as a strong tool variant with a little less freedom of design. In addition, each ancient tool has very unique functions.
* Materials on the tool are randomized, and part swapping is not supported. However, modifiers may still be applied.
* Ancient tools get twice the levels of the traits on the tool, and get more slots from rebalanced.
* All ancient tools can be bought from wandering traders.
* Currently 2 ancient tools are in the mod.

### War Pick

* Cross between a pickaxe and a crossbow.
* Has two materials - a tool head (melee/harvest) and a limb (ranged).
* Found in mineshafts, pillager outposts, woodland mansions, and sometimes in the hands of vindicators.
* Can also be obtained from a toolsmith villager as a hero of the village reward.

### Battlesign

* Cross between a sword and a shield.
* Has two materials - a tool head (melee/harvest) and a shield plating (armor).
* Found in bastions, and sometimes in the hands of piglins.
* Can also be obtained from bartering.

## Tools

* Parts tooltip list now shows the stat type name next to the material name for materials that don't have a part.
* Fix animated sprite transformer not being registered, prevented using the generate part textures command to make blazewood properly.
* Fix some tools not registering item colors properly, which potentially affects modifier models

## Modifiers

* Deprecated modifier salvage having nullable slots, all salvage does is apply modifier slots.
* Fix some severing recipe variants not syncing to client properly.
* Fix freezing fluid effect consuming wrong amount of fluid when a mob is already frozen.
* Fix mob effect fluid effects possibly increasing the duration of a high level mob effect.

## Smeltery

* Molding recipes now properly ignore count on the output, since the table cannot store stack sizes above 1.
* Remove broken recipes for golden bricks from Ceramics, they just cost too little gold.
* Fix molting recipe lookup running twice when the player's hand is empty.

## Command

* Added `/materials` command to query material stats, traits, and modify materials on a tool. For more info, see the [SlimeKnights Documentation](https://slimeknights.github.io/docs/commands/tinkers/#materials).

## Resources

* Loot table modifications that were previous done in code (e.g. modifying the spawn chest) are now JSON controlled.
* Render types are now controlled by block models instead of in code.
* Stained clear glass now has its color set in the block model instead of in code.
* Protection modifiers are now all defined in JSON, adding new modules for the secondary effects.
* Inventory modifiers now use modifier modules instead of specialized modifier serializers. This means all modifier serializers are now migrated.