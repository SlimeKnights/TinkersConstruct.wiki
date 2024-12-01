This page is in the process of getting migrated to the SlimeKnights Documentation.

<table>
  <thead><th>Table of Contents</th></thead>
  <tbody><td>

- [General](#general)
  * [ResourceLocation](#resourcelocation)
  * [Ingredient](#ingredient)
  * [FluidIngredient](#fluidingredient)
  * [EntityIngredient](#entityingredient)
  * [SizedIngredient](#sizedingredient)
  * [ItemOutput](#itemoutput)
  * [FluidStack](#fluidstack)
  * [Tick](#tick)
- [Unique](#unique)
  * [ModifierEntry](#modifierentry)
  * [ModifierMatch](#modifiermatch)
  * [SlotCount](#slotcount)
  * [RandomItem](#randomitem)
</td>
</table>

## General

These value types are defined either by vanilla Minecraft or by Mantle. Many of them are covered on [Mantle's wiki](/Mantle/wiki/Recipe-Components).


### ResourceLocation

See the [SlimeKnights Documentation](https://slimeknights.github.io/docs/json/basic-types/#resource-location).

### Ingredient

See the [SlimeKnights Documentation](https://slimeknights.github.io/docs/json/ingredients#item-ingredients).

### FluidIngredient

See the [SlimeKnights Documentation](https://slimeknights.github.io/docs/json/ingredients#fluid-ingredients).

### EntityIngredient

See the [SlimeKnights Documentation](https://slimeknights.github.io/docs/json/ingredients#entity-ingredients).

### SizedIngredient

See the [SlimeKnights Documentation](https://slimeknights.github.io/docs/json/ingredients#sized).

### ItemOutput

See the [SlimeKnights Documentation](https://slimeknights.github.io/docs/json/basic-types#item-output).

### FluidStack

See the [SlimeKnights Documentation](https://slimeknights.github.io/docs/json/basic-types#fluid-stack).

### Tick
1/20th of a second.

## Unique

These value types are defined as part of Tinkers' Construct.

### ModifierEntry

Full name and level of a modifier to be added.

#### Keys

* `name` ([Modifier](#resourcelocation)): Full modifier name.
* `level` (integer): Level of the modifier to be added, defaults to 1. 

#### Example

Represents 1 level of the silky modifier:
```json
{
  "name": "tconstruct:silky"
}
```

Represents 2 levels of the leaping modifier:

```json
{
  "name": "tconstruct:leaping",
  "level": 2
}
```

### ModifierMatch

Modifier match is a simple way for a recipe to specify the required modifiers. It supports two forms: entry and list

#### Entry

Same format as [ModifierEntry](#modifierentry). Represents a single modifier that must be present and the minimum level.

In addition to all the keys specified by the two types, the top level ModifierMatch supports one extra key:
* `error` (String): The translation key of the error to shown if the ModifierMatch fails. Only available on the top level.

#### List

Matches if the required number of items in the matches.

**Keys**:

* `options` (array): List of ModifierMatch objects.  Can be either an entry or another list.
* `matches_needed` (integer): The amount of matches from the list required.
    * Setting to 0 is effectively a Boolean true
    * Setting to 1 is effectively an OR condition
    * Setting to the size of the list is effectively an AND condition
    * Setting to a value larger than the list size is a Boolean false 

#### Examples

Matches 2 or more levels of the expanded modifier. Errors with the specified key.

```json
{
  "name": "tconstruct:expanded",
  "level": 2,
  "error": "recipe.tconstruct.modifier.ender_expander_requirements"
}
```

Matches any two of the diamond, emerald, and netherite modifiers:
```json
{
  "options": [
    {
      "name": "tconstruct:diamond",
      "level": 1
    },
    {
      "name": "tconstruct:emerald",
      "level": 1
    },
    {
      "name": "tconstruct:netherite",
      "level": 1
    }
  ],
  "matches_needed": 1,
  "error": "recipe.tconstruct.modifier.gardite_requirements"
}
```

### SlotCount

See the [SlimeKnights Documentation](https://slimeknights.github.io/docs/json/slot-types#slot-count).

### RandomItem

Represents an item with a random chance and stack size. Can be constant (always returns the given item), range (returns between `min` and `max` items), or chance (has a `chance` percent chance of the result).

#### Keys

* *All keys from [ItemOutput](#itemoutput)*
* `chance` (float): Number between 0 and 1 for the percent chance of this item.
* `min` (integer): Minimum number of items to produce. Maximum will be the count of the item
* `max` (integer): Alias for `count` as `min` and `max` looks cleaner than `min` and `count`.