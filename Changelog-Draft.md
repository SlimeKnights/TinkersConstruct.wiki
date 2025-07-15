# Mantle

Last updated: https://github.com/SlimeKnights/Mantle/commit/2fda3e397fbffda225eed2675d17146f11a3b986

## Books

* Added `AbstractBookItem` for creating a basic book with right click open functionality.
* Added `BookScreenOpener` to make it easier to reference `BookData` methods in item classes.
* Added `ContentPageIconList` from Tinkers' for an index with icons.
* Added `uniformFont` option to `appearance.json` to use the compact unform font in the book.
* Added helpers to `BookScreen` to fetch the uniform and enchanting table fonts.
* Fix title font centering wrongly when using custom book fonts.
* Fix missing shadow on book cover titles.

## Combat

* Introduce `CombatHelper`.
  * Methods for creating damage sources.
  * Method for attacking with a tool in offhand.
  * Tool action for bypassing weapon knockback.
  * Helper to fetch main hand attribute from stack in the "wrong slot".
* Remove the need to mark the offhand cooldown tracker as active.

## Utility

* Added `metalborn` to the default tag preferences list.
* Make `SmartItemHandlerSlot` more compatible with JEI slot expectations.
* Added `LogicHelper.orElseNull` to resolve a lazy optional to null if absent.
* Make `layers` in `mantle:item_layer` optional, as the model is useful for anti-z-fighting. Make `LayerData#DEFAULT` public to help with layer datagen.
* Fix `DamageSourcePredicate#CAN_PROTECT` not checking `DamageTypeTags#BYPASS_EFFECTS`.

## Network

* Added option for network version to be set to ensure exceptions on version mismatch.
* Improve exception logging for failed packet decoding.

# 1.20.1

Last updated: 3.10.1 release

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