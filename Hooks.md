# Overview

⚠️ This page assumes that you have basic JavaScript knowledge. ⚠️ 

[Hooks](https://foundryvtt.com/api/classes/client.Hooks.html) are callback functions, which allow modules and macros to listen for various events triggered by the system, and see or manipulate data in the process accordingly. Foundry has a number of [built-in hooks](https://foundryvtt.com/api/modules/hookEvents.html). The Cosmere RPG system also exposes a few hooks, which you can leverage for their needs. This page is a list of all of the hooks that get called by the system, and the kinds of data you can expect with them.

_In the case of this being outdated, you can find the system file where hook ids are defined [here](https://github.com/the-metalworks/cosmere-rpg/blob/main/src/system/constants/hooks.ts). Additionally, many named types on this page are not expanded; you can search the repository for those types to find their definitions, and the values you can access from them._

To eliminate any ambiguity, all hooks have the `cosmere-rpg.` prefix when they're called in Foundry. But for simplicity in this list, that prefix is omitted. When you want to listen for every time a Cosmere RPG hook fires, use `Hooks.on()`. If you want to listen to only the _next_ time that it fires, use `Hooks.once()`.

E.g. You want the next injury created to be permanent, no matter what was rolled:

```js
Hooks.once('cosmere-rpg.preApplyInjury', (message, actor, data) => {
    data.type = 'permanent_injury';
});
```

E.g. Whenever damage is applied, you want to determine if an actor's heath would have been reduced beyond 0:

```js
Hooks.on('cosmere-rpg.applyDamage', (actor, damage) => {
    if (damage.calculated > damage.dealt) {
        console.log(`${actor.name} would have taken ${damage.calculated - damage.dealt} extra damage!`);
    }
});
```

# Actors

## Damage

These hooks correspond to the application of damage values to `CosmereActor`s.

### preApplyDamage
Fires after the damage total has been calculated (including the target's deflect and damage immunities) but before the damage has been dealt.

Arguments:
- `actor: CosmereActor` - the actor to which the damage will be applied.
- `damage: DamageValues`
  - `calculated: number` - the calculated damage total. Modifying this value will modify the damage that will be dealt to the actor.

### applyDamage
Fires after damage has been dealt to the target.

Arguments:
- `actor: CosmereActor` - the actor which took the damage.
- `damage: DamageValues`
  - `calculated: number` - the calculated damage total, including any changes from `preApplyDamage` listeners.
  - `dealt: number` - the actual damage dealt, which may be less than `calculated` if the damage would have reduced the `actor`'s health below 0.

## Injuries

These hooks fire in the process of applying an injury to a `CosmereActor`.

### preApplyInjury
Fires before an injury item is going to be created from a chat message.

Arguments:
- `message: ChatMessage` - the message which triggered the event.
- `actor: CosmereActor | null` - the actor, if any, which is going to receive the injury.
- `data`
  - `type: InjuryType` - the rolled type of injury that will be created.
  - `duration: number` - the rolled duration for how long the injury will last.

### applyInjury
Fires after an injury has been created from a chat message.

Arguments:
- `message: ChatMessage` - the message which triggered the event.
- `actor: CosmereActor | null` - the actor, if any, which received the injury.
- `injury: InjuryItem` - the created item.

## Resting

These hooks may fire when a `CosmereActor` undergoes a short or long rest.

### preRest
Fires after confirming a short or long rest.

Arguments:
- `actor: CosmereActor` - the actor which is going to be affected by the rest.
- `duration: RestType` - the length of rest that the actor is taking, i.e. `"short"` or `"long"`.

### rest
Fires after completing a short or long rest.

Arguments:
- `actor: CosmereActor` - the actor which rested.
- `duration: RestType` - the length of the completed rest, i.e. `"short"` or `"long"`.

# Item Hooks

These hooks correspond to the use and activation of `CosmereItems`.

## Using an Item

Whenever an item is used, regardless of whether it has a roll attached or not, these hooks activate.

### preUseItem

Fires before using an item. Allows for the modification of on-use consumption.

Arguments:
- `item: CosmereItem` - the item in question.
- `options: CosmereItem.UseOptions` - the configured options for using the item.

### useItem

Fires after an item has been used and its side effects are resolved.

Arguments:
- `item: CosmereItem` - the item in question.
- `options: CosmereItem.UseOptions` - the configured options for using the item.

## Item Modes

Some items apply modality to actors, which can be activated or deactivated. These hooks fire when those modes are changed.

### preModeActivateItem

Fires during the `preUpdateActor` cycle, after determining which modality item applies for the actor's new mode. Note that whether this hook is called at all is predicated on the existence of the item.

Arguments:
- `item: CosmereItem` - the item whose mode is being activated.

### modeActivateItem

Fires during the `updateActor` cycle, after an item's mode has been activated.

Arguments:
- `item: CosmereItem` - the item whose mode was activated.

### preModeDeactivateItem

Fires during the `preUpdateActor` cycle, after determining which modality item applies for the actor's old (current) mode. Note that whether this hook is called at all is predicated on the existence of the item.

Arguments:
- `item: CosmereItem` - the item whose mode is being deactivated.

### modeDeactivateItem

Fires during the `updateActor` cycle, after an item's mode has been deactivated.

Arguments:
- `item: CosmereItem` - the item whose mode was deactivated.

## Goal Progression

These hooks correspond to the progression and completion of goals.

### preProgressGoal

Triggered when a goal is going to be progressed towards completion.

Arguments:
- `item: CosmereItem` - the goal in question.
- `newProgress: number` - the actual progress that is going to be set.

### progressGoal

Triggered when a goal has progressed towards completion.

Arguments:
- `item: CosmereItem` - the goal in question.

### preUpdateProgressGoal

Triggered before a goal's progress is updated. Unlike `preProgressGoal`, this fires even on _backwards_ progression updates, i.e. losing progress.

Arguments:
- `item: CosmereItem` - the goal in question.
- `newProgress: number` - the actual progress that is going to be set.

### updateProgressGoal

Triggered when a goal's progress has been updated. Unlike `progressGoal`, this fires even on _backwards_ progression updates, i.e. losing progress.

Arguments:
- `item: CosmereItem` - the goal in question.

### preCompleteGoal

Triggered before a goal's progress is filled, and the goal is completed.

Arguments:
- `item: CosmereItem` - the goal to be completed.

### completeGoal

Triggered when a goal's progress has been filled, and the goal has been completed.

Arguments:
- `item: CosmereItem` - the completed goal.

# User Interface

These hooks correspond to user interface events.

## Chat Messages

Hooks pertaining specifically to chat message events can be found here.

### chatMessageInteract
Fires when a user interacts with a chat message.

Arguments:
- `message: ChatMessage` - the relevant message.
- `event: JQuery.Event` - the triggering event.

# Rolls

Hooks which are executed during the process of configuring and resolving various rolls.

Note that all of these hooks are context dependent! Besides their identifiers including the context, the config object being passed to them differs as well.

The general structure of roll hook identifiers is `pre<Context>Roll` and `<context>Roll` for pre-and-post- evaluation, respectively. Some roll types have a separate configuration phase, resulting in additional `pre<Context>RollConfiguration` and `<context>RollConfiguration` hooks.

The following table lists the contexts, along with an example identifier, the type of the options/config being passed, and whether that context introduces those additional configuration hooks. You can extrapolate the full set of roll hooks from here.

| Context              | Example Identifier         | Options/Config Type       | Has Configuration Hooks? |
| -------------------- | -------------------------- | ------------------------- | ------------------------ |
| Skill test           | `preSkillRoll`             | `D20RollConfiguration`    | Yes                      |
| Item use (no attack) | `preItemRoll`              | `D20RollConfiguration`    | Yes                      |
| Attack               | `preAttackRoll`            | `D20RollConfiguration`    | Yes                      |
| Damage               | `preDamageRoll`            | `DamageRollConfiguration` | No [a]                   |
| Injury type          | `preInjuryTypeRoll`        | Special [b][c]            | No                       |
| Injury duration      | `preInjuryDurationRoll`    | Special [b]               | No                       |
| Short rest healing   | `preShortRestRecoveryRoll` | Special [b]               | No                       |

[a] There are no damage configuration hooks, but configuration can still occur within the relevant workflow, e.g. `preAttackRollConfiguration`.

[b] These contexts have special behavior with the `options` argument. On the `pre<Context>Roll` hook, they don't pass any options (i.e. `undefined`). On the `<context>Roll` hook, they pass an empty object (i.e. `{}`).

[c] `injuryTypeRoll` makes use of the `tableResult` argument.

### preRoll, e.g. preSkillRoll

Fires when a roll is first constructed.

Arguments:
- `roll: Roll` - the roll object.
- `source: CosmereDocument` - the Document from which the roll originates.
- `options?: <Context Dependent>` - the roll options object.

### roll, e.g. skillRoll

Fires after a given roll is evaluated.

Arguments:
- `roll: Roll` - the roll object.
- `tableResult?: TableResult` - the result when drawing from a table (used for `injuryTypeRoll`).
- `source: CosmereDocument` - the Document from which the roll originates.
- `options?: <Context Dependent>` - the roll options object.

### preRollConfiguration, e.g. preSkillRollConfiguration

Fires before applying roll configuration to a newly constructed roll, if not set to fast-forward.

Arguments:
- `config: <Context Dependent>` - the roll configuration options.
- `source: CosmereDocument` - the Document from which the roll originates.

### rollConfiguration, e.g. skillRollConfiguration

Fires after applying roll configuration.

Arguments:
- `config: <Context Dependent>` - the roll configuration options.
- `source: CosmereDocument` - the Document from which the roll originates.

# Data Migration

Hooks related to the data migration process for documents.

### preMigration
Fires before the data migration process begins.

Arguments:
- `from: string` - the base version for the migration process, e.g. `"0.3"`.
- `to: string` - the target version for the migration process, e.g. `"2.0"`.

### migration
Fires after the data migration process has successfully finished.

Arguments:
- `from: string` - the base version for the migration process, e.g. `"0.3"`.
- `to: string` - the target version for the migration process, e.g. `"2.0"`.

### preMigrateVersion
Fires before each individual migration runs. These are chained from the base to the target version to ensure full compatibility between versions.

Arguments:
- `from: string` - the base version for this migration, e.g. `"1.0"`.
- `to: string` - the target version for this migration, e.g. `"2.0"`.

### migrateVersion
Fires after each individual migration in the chain succeeds.

Arguments:
- `from: string` - the base version for this migration, e.g. `"1.0"`.
- `to: string` - the target version for this migration, e.g. `"2.0"`.

# Enrichers

These hooks trigger when enrichers are activated.

**Note:** the `data` argument is **stringified JSON**; that is, a handler of a given enricher hook should expect to receive a string and parse it into a proper object in order to properly process it. The type notes provided in the following hooks show the expected structure of the `data` argument when properly parsed.

### triggerTestEnricher

Fires when a (skill) test enricher is activated.

Arguments:
- `actorId: string` - the UUID of the actor from which the enricher was activated.
- `source: string` - the UUID of the actor or item directly containing the enricher.
- `data: string` - **See note about typing!**
  - `skill: string` - the skill associated with the test
  - `attribute: string` - the attribute associated with the test
  - `dc: string` - the Difficulty Class of the test
  - `target: TargetDescriptor` - the targeted token, if there is one

### triggerDamageEnricher

Fires when a damage/healing roll enricher is activated.

Arguments:
- `actorId: string` - the UUID of the actor from which the enricher was activated
- `source: string` - the UUID of the actor or item directly containing the enricher
- `data: string` - **See note about typing!**
  - `formula: number | string` - if a `number`, this is the set value or raw calculated average. If a `string`, this is the actual formula used for calculating the damage.
  - `healing: boolean` - whether the roll is healing (`true`) or damage (`false`).
  - `damageType: string` - the damage type of the roll (or `"heal"` in the case of healing).