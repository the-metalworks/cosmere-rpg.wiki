## Overview

⚠️ This page assumes that you have basic JavaScript knowledge. ⚠️ 

[Hooks](https://foundryvtt.com/api/classes/client.Hooks.html) are callback functions, which allow modules and macros to listen for various events triggered by the system, and see or manipulate data in the process accordingly. Foundry has a number of [built-in hooks](https://foundryvtt.com/api/modules/hookEvents.html). The Cosmere RPG system also exposes a few hooks, which you can leverage for their needs. This page is a list of all of the hooks that get called by the system, and the kinds of data you can expect with them.

_In the case of this being outdated, you can find the system file where hook ids are defined [here](https://github.com/the-metalworks/cosmere-rpg/blob/main/src/system/constants/hooks.ts)._

To eliminate any ambiguity, all hooks have the `cosmere-rpg.` prefix when they're called in Foundry. But for simplicity in this list, that prefix is omitted. When you want to listen for every time a Cosmere RPG hook fires, use `Hooks.on()`. If you want to listen to only the _next_ time that it fires, use `Hooks.once()`.

E.g. You want the next injury created to be permanent, no matter what was rolled:

```js
Hooks.once('cosmere.preApplyInjury', (message, actor, data) => {
    data.type = 'permanent_injury';
});
```

E.g. Whenever damage is applied, you want to determine if an actor's heath would have been reduced beyond 0:

```js
Hooks.on('cosmere.postApplyDamage', (actor, damage) => {
    if (damage.calculated > damage.dealt) {
        console.log(`${actor.name} would have taken ${damage.calculated - damage.dealt} extra damage!`);
    }
});
```

## Damage and Injuries

These hooks correspond to the rolling and application of damage values and injury items.

### preApplyDamage
Fires after the damage total has been calculated (including the target's deflect and damage immunities) but before the damage has been dealt.

Arguments:
- `actor`: the `CosmereActor` to which the damage will be applied.
- `damage`
  - `calculated`: the calculated damage total. Modifying this value will modify the damage that will be dealt to the actor.

### applyDamage
Fires after damage has been dealt to the target.

Arguments:
- `actor`: the `CosmereActor` which took the damage.
- `damage`
  - `calculated`: the calculated damage total, including any changes from `preApplyDamage` listeners.
  - `dealt`: the actual damage dealt, which may be less than `calculated` if the damage would have reduced the `actor`'s health below 0.

### preApplyInjury
Fires before an injury item is going to be created from a chat message.

Arguments:
- `message`: the `ChatMessage` which triggered the event.
- `actor`: the `CosmereActor`, if any, which is going to receive the injury. Can be `null`.
- `data`
  - `type`: the rolled type of injury that will be created.
  - `duration`: the rolled duration for how long the injury will last.

### applyInjury
Fires after an injury has been created from a chat message.

Arguments:
- `message`: the `ChatMessage` which triggered the event.
- `actor`: the `CosmereActor`, if any, which received the injury. Can be `null`.
- `injury`: the `InjuryItem` which was created.

### preDamageRoll
Fires before a damage roll is evaluated.

Arguments:
- `roll`: the relevant `Roll` object.
- `source`: the document that triggered the damage roll.
- `options`: the options used to modify and construct the roll.

### damageRoll
Fires after a damage roll is evaluated.

Arguments:
- `roll`: the evaluated `Roll` object.
- `source`: the document that triggered the damage roll.
- `options`: the options used to modify and construct the roll.

### preInjuryDurationRoll
Fires before rolling the duration for a new injury.

Arguments:
- `roll`: the `Roll` object.
- `source`: the `CosmereActor` from which the roll was triggered.

### injuryDurationRoll
Fires after the duration for a new injury has been rolled.

Arguments:
- `roll`: the evaluated `Roll` object.
- `source`: the `CosmereActor` from which the roll was triggered.

### preInjuryTypeRoll
Fires before rolling from the injury type table.

Arguments:
- `roll`: the `Roll` object.
- `source`: the `CosmereActor` from which the roll was triggered.

### injuryTypeRoll
Fires after rolling an injury type from the table.

Arguments:
- `roll`: the evaluated `Roll` object.
- `tableResult`: the result drawn from the table.
- `source`: the `CosmereActor` from which the roll was triggered.

## Rests

These hooks may fire when an actor undergoes a long or short rest.

### preRest
Fires after confirming a short or long rest.

Arguments:
- `actor`: the `CosmereActor` which is going to be affected by the rest.
- `duration`: the length of rest that the actor is taking, i.e. `"short"` or `"long"`.

### rest
Fires after completing a short or long rest.

Arguments:
- `actor`: the `CosmereActor` which rested.
- `duration`: the length of the completed rest, i.e. `"short"` or `"long"`.

### preShortRestRecoveryRoll
Fires before rolling recovered health during a short rest.

Arguments:
- `roll`: the `Roll` object.
- `source`: the `CosmereActor` which is recovering.

### shortRestRecoveryRoll
Fires after rolling the recovery amount during a short rest, but before the recovery message has been created.

Arguments:
- `roll`: the evaluated `Roll` object.
- `source`: the `CosmereActor` which is recovering.

## Other Rolls

These hooks correspond to other types of rolls in the system, which don't fit into the earlier categories.

### preAttackRoll
Fires before an attack roll, i.e. a skill test to determine if an attack hits, is evaluated.

Arguments:
- `roll`: the `Roll` object.
- `source`: the `CosmereItem` which is being used to attack.
- `options`: the options used to configure and construct the attack roll.

### attackRoll
Fires after an attack roll is evaluated, and before the damage is rolled.

Arguments:
- `roll`: the evaluated `Roll` object.
- `source`: the `CosmereItem` which is being used to attack.
- `options`: the options used to configure and construct the attack roll.

### preAttackRollConfiguration
Fires before an attack roll is configured.

Arguments:
- `options`: the configuration options before they're modified by the user.
- `source`: the `CosmereItem` which is being used to attack.

### attackRollConfiguration
Fires after a user has finished configuring their attack roll, but before the `Roll` object has been created.

Arguments:
- `options`: the configuration options after user modification.
- `source`: the `CosmereItem` which is being used to attack.

### preSkillRoll
Fires before a (non-attack) skill test is evaluated.

Arguments:
- `roll`: the `Roll` object.
- `source`: the `CosmereActor` whose skill is being used.
- `options`: the options used to configure and construct the skill test.

### skillRoll
Fires after a (non-attack) skill test is evaluated.

Arguments:
- `roll`: the evaluated `Roll` object.
- `source`: the `CosmereActor` whose skill was used.
- `options`: the options used to configure and construct the skill test.

### preSkillRollConfiguration
Fires before a (non-attack) skill test is configured.

Arguments:
- `options`: the configuration options before they're modified by the user.
- `source`: the `CosmereActor` whose skill is being used.

### skillRollConfiguration
Fires after a user has finished configuring their skill test, but before the `Roll` object has been created.

Arguments:
- `options`: the configuration options after user modification.
- `source`: the `CosmereActor` whose skill is being used.

### preItemRoll
Fires before an item is rolled, if it does not include an attack.

Arguments:
- `roll`: the `Roll` object.
- `source`: the `CosmereItem` which is being used.
- `options`: the options used to configure and construct the roll.

### itemRoll
Fires after an item roll is evaluated, if it did not include an attack.

Arguments:
- `roll`: the evaluated `Roll` object.
- `source`: the `CosmereItem` which is being used.
- `options`: the options used to configure and construct the roll.

## User Interface

This section is for hooks corresponding to user interface events.

### chatMessageInteracted
Fires when a chat message button is clicked by a user.

Arguments:
- `message`: the relevant `ChatMessage`.
- `event`: the triggering HTML event.

## Data Migration

These hooks track the lifecycle of the version migration process, allowing modules to update their data at the same time as the system performs its own upgrades.

### preMigration
Fires before the data migration process begins.

Arguments:
- `from`: the base version for the migration process, e.g. `"0.2"`.
- `to`: the target version for the migration process, e.g. `"0.3"`.

### migration
Fires after the data migration process has successfully finished.

Arguments:
- `from`: the base version for the migration process, e.g. `"0.2"`.
- `to`: the target version for the migration process, e.g. `"0.3"`.

### preMigrateVersion
Fires before each individual migration runs. These are chained from the base to the target version to ensure full compatibility between versions.

Arguments:
- `from`: the base version for this migration, e.g. `"0.2"`.
- `to`: the target version for this migration, e.g. `"0.3"`.

### migrateVersion
Fires after each individual migration in the chain succeeds.

Arguments:
- `from`: the base version for this migration, e.g. `"0.2"`.
- `to`: the target version for this migration, e.g. `"0.3"`.