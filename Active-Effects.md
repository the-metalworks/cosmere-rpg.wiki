## Overview
Active Effects can be used on any 'item' in the game. This is a [Foundry feature](https://foundryvtt.com/article/active-effects/) that allows you to modify values on 'actors' in a safe manner that's easy to toggle on and off. These can be used to emulate the benefits of certain conditions (such as Enhanced on a specific attribute) or manage passive bonuses from certain abilities which have specific requirements to apply (such as the increase to defenses provided by Customary Garb).

## Finding Out What To Modify
You can expose the data-model of an actor by opening your console and running the following code (replacing the placeholder with the id string of an actor you wish to view): `game.actors.get('placeholder');`

Most of the content you will want to view is in the `system` sub-object, so you may wish to simply insert `.system` between the `)` and `;` to reduce the number of keys that your console is filled with. (That would be `game.actors.get('placeholder').system;` for anyone confused.)

You can get the id of an actor by opening its sheet and clicking the button that appears like a book with a globe on it, that says "Copy Document UUID" when you hover it. Then, after pasting, remove the `Actor.` part of the id. (ex. `Actor.0QBuuE1i7ipzbjjq` becomes `0QBuuE1i7ipzbjjq`.)

You'll also, generally speaking, want to use the `bonus` field where applicable, rather than the `value` field, as there is no guarantee modifying the final value will not result in errors.

### Commonly Used Keys
Below is a list of commonly used keys for quick reference, in no particular order. (_note: these are subject to change as the data-model is updated, but we will try to keep this document up-to-date as well_)
* Resources: 
  * Max Health: `system.resources.hea.max.bonus` 
  * Max Focus: `system.resources.foc.max.bonus`
  * Max Investiture: `system.resources.inv.max.bonus`
* Defenses: 
  * Deflect: `system.deflect.bonus`
  * Physical Defense: `system.defenses.phy.bonus`
  * Cognitive Defense: `system.defenses.cog.bonus`
  * Spiritual Defense: `system.defenses.spi.bonus`
* Attributes: 
  * Strength: `system.attributes.str.bonus`
  * Speed: `system.attributes.spd.bonus`
  * Intellect: `system.attributes.int.bonus`
  * Willpower: `system.attributes.wil.bonus`
  * Awareness: `system.attributes.awa.bonus`
  * Presence: `system.attributes.pre.bonus`
* Derived: 
  * Senses: `system.senses.range.bonus`
  * Movement: `system.movement.walk.rate.bonus` (_note: walk can currently be substituted for swim and fly, modules may add more types_)
  * Carry Limit: `system.encumbrance.carry.bonus`
  * Lift Limit: `system.encumbrance.lift.bonus`

## Modifying Values
To modify the desired field, you will often want to input some kind of formula in the value field, and choose the appropriate mode to apply that value to the specified field.

### Value Formulas
The value field for an effect can be very similar to the same formulas issued to Foundry's roll command (`/r` or `/roll` in the chat window). However, an added benefit of effects being applied to actors is that an actor's system data is exposed to these formulas.

#### Operators
These formulas can have a few traditional arithmetic operators:
* `+`: addition
* `-`: subtraction
* `*`: multiplication
* `/`: division
* `%`: modulo (remainder from division)

Additional mathematical functions are also available for use, including (but not limited to):
* `sqrt()`: square root
* `pow()`: exponent
* `min()`: get the minimum of multiple values
* `max()`: get the maximum of multiple values

More math functions can be found from the official `Math` documentation, which you can find [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math#static_methods).
For more information on constructing Roll formulas in Foundry, you can consult the official documentation for [basic](https://foundryvtt.com/article/dice/) and [advanced](https://foundryvtt.com/article/dice-advanced/) dice.

#### System Data Retrieval
To reference an actor's system data, you can use the `@` symbol before the key. The key itself should omit the `system` prefix. For example, if you wanted to reference an actor's current Investiture, `system.resources.inv.value` would be referenced as `@resources.inv.value` in the formula. Additional fields are available beyond the default system data for an actor, because the available fields are given by an actor's roll data.

These additional fields include:
* `@attr.<attribute id>`
  * This is a shorthand reference to an actor's attribute value.
  * E.g. `@attr.str` will resolve to the actor's currently evaluated Strength.
* `@skills.<skill id>.mod`
  * There is also a simplified format for skill retrieval, where mod is just a number, rather than needing to retrieve the mod's value separately.
  * E.g. `@skills.sur.mod` will resolve to the actor's current Survival modifier.
* `@scalar`
  * The scalar field provides a scaling value for an actor's unarmed damage or the powers on their sheet.
  * `@scalar.damage.unarmed`: Retrieve's the actor's unarmed attack damage, scaled according to their Strength.
  * `@scalar.power.<power id>.die`: Retrieve the scaled die size for the given power.
  * `@scalar.power.<power id>.effect-size`: Retrieve the scaled `effectSize` for the given power.