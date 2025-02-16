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
  * Movement: `system.movement.walk.bonus` (_note: walk can currently be substituted for swim and fly, modules may add more types_)
  * Carry Limit: `system.encumbrance.carry.bonus`
  * Lift Limit: `system.encumbrance.lift.bonus`