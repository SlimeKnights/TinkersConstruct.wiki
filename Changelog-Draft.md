# Mantle

Last updated: https://github.com/SlimeKnights/Mantle/commit/693a093d3732cf96ea7d3534ef67197c8e7d34a4

***Requires updating Tinkers' Construct to 3.9.1 or later. Do not report any crashes caused by using a too new Mantle with an older Tinkers' Construct alpha.***

## Recipes

* Simplified usages of `FluidObject` with common tags. See [the update primer](https://slimeknights.github.io/posts/2024/12/31/1.20-update-primer/#fluid-object-tags) for more information.
* Improve helpers on `FluidObject` to simplify datagen.
* Introduced `FluidOutput`, for tagged outputs in fluid recipes. Works like `ItemOutput` but for fluids. Used notably on fluid transfer, and several Tinkers' Construct recipe formats.
* `ItemOutput` now supports NBT on tagged output, plus has new Java helpers for `copy()`, `getCount()`, and `isEmpty()`.
* Fix fluid ingredient network serializing of empty and flowing fluids.

## JSON Parsing

* Introduce loadables for arrays, both primitive types and object arrays.
* Added `LongLoadable`, `DoubleLoadable` and `CharacterLoadable` for remaining primitive types not yet supported. For `short` and `byte` use `IntLoadable`.
* All collection loadables now have `emptyField` to create a field that defaults to empty.
* Introduce `defualtField` overload to `ColorLoadable` that sets the default to white.
* `SetLoadable` now supports quick builder for `mapWithValues`.
* Propigate context into `StringLoadable`
* Introduce `LegacyField` to allow making a loadable field support a legacy name. `LoadableField` now has a key parameter in `get` in the abstract method to make this work.
* Deprecate for removal most variants of `JsonHelper#parseList`. Added a couple loadable variants as the preferred API.
* Deprecate for removal `ModelHelper#vectorToJson` and `ModelHelper#arrayToVector`, see `Vector3fLoadable`
* Deprecate for remove `ModelHelper#arrayToObject`, see `FloatArrayLoadable`.
* Data map loader now supports changing how it merges, and supports passing in context in the static helper.

## Misc

* Synchronize the tag preference comparator cache (SlimeKnights/TinkersConstruct#5289)
* Added new constant and helper for the common namespace. Currently set to `"forge"`, but in the future will be changed to `"c"`. Using the constant will simplify migration.
* Deprecated `TagHelper` for removal, all its utilities were redundant to some in `NbtUtils`.
* Deprecate `IdExtender` for removal. Its primary function is now on resource locations, except for `wrap` which is now in `JsonHelper`. Was also just way overengineered.
* Work around bad mixins into the food property getter (SlimeKnights/TinkersConstruct#5291)
* Migrate away from google immutable collections towards Java immutable collections in many places.
* Fix crash running `/mantle book export_images` with enchanted items.

# 1.20.1

Last updated: "Implement catalysts in alloy recipes"

## Tools

* Plate armor default random materials now goes up to tier 2, since tier 1 is so small on armor.
* Switch tinker station recipes to using `LazyToolStack` for results, reducing the amount of NBT parsing required.
* Cleanup usages of `ModDataNBT`, migrating `NamespacedNBT` to use it.
* Tool parts now show trait descriptions when pressing Control.
* Cobalt, amethyst bronze, hepatizon, manyullyn, pig iron, rose gold, slimesteel, queens slime, and all 4 slime crystals are now armor trim materials.
* Armor trim models now tint the base texture instead of using a missing texture for missing trim material/pattern combos, plus missing material item textures ([#5303](https://github.com/SlimeKnights/TinkersConstruct/issues/5303)).
* Added advancement for collecting all ancient tools.
* Fix daggers not being stackable.
* Fix Tinkers' Anvil resetting names set by vanilla Anvil on any modification.
* Fix battlesign using dagger modifier textures.

### Swasher

* Newest ancient tool.
* Located in buried treasure and shipwrecks, plus the hands of drowned. Can also be found while fishing.
* Has a tool head, a handle, and a bow grip, giving it two melee/harvest traits and a ranged trait.
* Starts with spitting and spilling.
* Has 3 upgrade slots and 1 ability slot.

## Modifiers

* Netherite now requires a smithing template in addition to an ingot, but no longer requires diamond.
* Restore melee protection to not protecting against fall. 1.19 did not do that, we just had a stray comment suggesting it did.
* Projectile hit hook now returns a forge ImpactResult instead of a boolean for entities, to respond to the new event parameters.
* Fix severing and other loot modifiers not working in the offhand or on projectiles correctly ([#5283](https://github.com/SlimeKnights/TinkersConstruct/issues/5283)).

## Smeltery

* Switch to using fluid output for all fluid recipes. Shouldn't require any changes in Java datagen to support; JSON format is guaranteed backwards compatible.
* Improve stability of fluids in the smeltery drain.
* Melting fuel now has speed separate from temperature, allowing high temperature low speed fuels and vice versa.
* Solid melting fuel is now controlled by JSON. There is still only one temperature and rate for all items but modpack makers can change it.
* Alloy recipes now support catalysts. Notably used to alloy obsidian from water and lava without consuming the water.
* Fix fluid highlight in GUIs not rendering.
* Fix casting table redstone click sometimes playing when a recipe swapped slots.

## Books

* Fix some index page icons being slightly transparent.
* Fix repair kit showing "missing material" texture on its page.
* Fix encyclopedia descriptions for melting pan and war pick being too long.

## JEI

* Switch to using JEI's `c:hidden_from_recipe_viewers` tag to hide unimplemented fluids. Should keep them hidden from various mod compat if they properly use the tag.
* Moved a few JEI utilities from being nested in `JEIPlugin` to their own class locations.
* Increased minimum JEI version to the beta we require that ensures entity melting works. Apparently JEI has not marked a build as release in awhile.
* Fix potion fluid not showing in JEI and potion buckets not showing in creative.
* Fix smeltery fluid lookups being upsidedown.

## Texture improvements

* Added new melting pan textures, including a charged state.
* Updated tough collar textures.
* Improve vein hammer grip texture.
* Improve slime metal sword guard.
* Improve shading on plate armor and maille.
* Improve gold palette.
* Make endstone the default variant of whitestone.
* Fix some large plates not using slimewood or slimemetal texture variants.
* Ancient tools no longer have unique textures generated for material variants, as those are unobtainable in survival on ancient tools.

## Texture generation

* Migrated `MaterialRenderInfo` to loadables. This may lead to some import/method name changes but shouldn't break any of the builders.
* Material render info now support a `parent` field, which will copy properties from the listed material render info (like models)
* Material render info now has a generator field to mark it as a variant.
* Part sprites can be marked as skipping variants.
* Improved texture sprite provider to use builders for sprite properties. Notably also lets tools stop supporting animations.

## Misc

* Switched the side inventories from a blacklist to a whitelist. For more details, see [the update primer](https://slimeknights.github.io/posts/2024/12/31/1.20-update-primer/#side-inventory-whitelist).
* Added budding blocks to `forge:budding`.
* Tools and tool parts added through JSON Things now have material variants shown in the creative tab/JEI. Requires a JSON Things update to 0.9.7 or later.
* Added protections against mods hacking the dye color enum. Its a really messy way to add more dyes that is guaranteed to break mods; but at least we can avoid it breaking our books.
* Updated JSON Things support, so tool and tool part variants show in Creative/JEI
* Added support to the enchantment to modifier mapping for optional modifier or enchantment IDs.
* Fix wrong render type on snowy slimy dirt.
* Fix startup log error related to our sound credits.
* Fix wrong tooltip color on cheese (#5276).
* Fix errors loading generator part textures causing the command to fail with no error output.
* Fix tank models not always respecting fluid amount.
* Fix potential error on not-JEI loading JEI's API at the wrong time in our GUIs.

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