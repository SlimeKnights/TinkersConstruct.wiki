# Mantle

Last updated: 1.11.95 release

# 1.20.1

Last updated: https://github.com/SlimeKnights/TinkersConstruct/commit/c07da89219a584711387d6a15e37968980514cd9

## Tools

* Tweak how sling modifiers handle knockback. Now knockback attributes and padded only scale the bonus from knockback itself. Produces a more reasonable upper bound and penalizes players wearing knockback resistance less.
* Limit max level of spitting to 3, as spitting's bypassing iframes lead to some insane damage when uncapped.
* Restore former max level to boundless. Dual wielding still lets you reach it.
* Improve block animations for shields in third person.
* Improve throwing animations for javelins and swords in third person.
* Fix a few cases of non-ranged tools getting ranged stat bonuses.
* Fix melting pans not showing the charge + block animation.

## Smeltery

* Fix faucets, channels and alike being broken by flowing fluids.

## World

* Fix terracubes spawning in mushroom islands and the deep dark (#5574)

## Documentation

* Added new informational pages to mighty smelting:
  * Interacting with tool tanks
  * Basic tips for tools and abilities
  * "The Thruul Method" of tool design
* Fix perfect aim being granted on any bow or 100% accuracy arrows.
* Fix reference to unarmed modifier in encyclopedia (all chestplates have unarmed attacking now).

## Data packs

* Add variable support to sling force module. Currently just uses the conditional stat variable context, so it has access to holder but not target.
* Added modifier level tool variable, which lets you fetch a modifier level as a variable.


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