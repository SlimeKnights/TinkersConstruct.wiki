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

## Misc

* Synchronize the tag preference comparator cache (SlimeKnights/TinkersConstruct#5289)
* Added new constant and helper for the common namespace. Currently set to `"forge"`, but in the future will be changed to `"c"`. Using the constant will simplify migration.
* Deprecated `TagHelper` for removal, all its utilities were redundant to some in `NbtUtils`.
* Deprecate `IdExtender` for removal. Its primary function is now on resource locations, except for `wrap` which is now in `JsonHelper`. Was also just way overengineered.
* Work around bad mixins into the food property getter (SlimeKnights/TinkersConstruct#5291)
* Migrate away from google immutable collections towards Java immutable collections in many places.
* Fix crash running `/mantle book export_images` with enchanted items.

# 1.20.1

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/800a973eaa009348ec1e8ef254e0d737eae5181a

## Tools

* Plate armor default random materials now goes up to tier 2, since tier 1 is so small on armor.
* Switch tinker station recipes to using `LazyToolStack` for results, reducing the amount of NBT parsing required.
* Cleanup usages of `ModDataNBT`, migrating `NamespacedNBT` to use it.
* Fix daggers not being stackable.
* Fix Tinkers' Anvil resetting names set by vanilla Anvil on any modification.
* Fix battlesign using dagger modifier textures.

## Smeltery

* Switch to using fluid output for all fluid recipes. Shouldn't require any changes in Java datagen to support; JSON format is guaranteed backwards compatible.
* Improve stability of fluids in the smeltery drain.
* Fix fluid highlight in GUIs not rendering.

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

## Misc

* Switched the side inventories from a blacklist to a whitelist. For more details, see [the update primer](https://slimeknights.github.io/posts/2024/12/31/1.20-update-primer/#side-inventory-whitelist).
* Added budding blocks to `forge:budding`.
* Tools and tool parts added through JSON Things now have material variants shown in the creative tab/JEI. Requires a JSON Things update to 0.9.7 or later.
* Added protections against mods hacking the dye color enum. Its a really messy way to add more dyes that is guaranteed to break mods; but at least we can avoid it breaking our books.
* Fix wrong tooltip color on cheese (#5276).
* Fix errors loading generator part textures causing the command to fail with no error output.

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