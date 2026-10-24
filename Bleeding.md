# Bleeding

A bleeding creature loses Stamina when it acts. DSCT notices when that happens and rolls the loss for you.

## The rule

> While a creature is bleeding, whenever they use a main action, use a triggered action, or make a test or ability roll using Might or Agility, they lose Stamina equal to 1d6 + their level after the main action, triggered action, or power roll is resolved. This Stamina loss can't be prevented in any way, and only happens once per action.

(*Heroes* p. 77)

## What DSCT does

When a bleeding creature posts a chat message for a main action, a triggered action, or a roll using Might or Agility, DSCT rolls 1d6 + the creature's level and posts it as its own chat message. It happens once per chat message, so one action never bleeds twice.

It's a Stamina loss, not damage. Immunity doesn't reduce it, and [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki) treats it as losing Stamina, so reactions to taking damage don't fire on it.

A squad minion's loss comes off the squad's shared Stamina.

> **Visual coming soon**

## Auto and Manual

**Auto-Apply (with undo)** is the default. DSCT rolls and takes the Stamina off straight away, and the roll's chat message has an **Undo Bleeding** button. Undo puts back the Stamina, any temporary Stamina and a squad's shared Stamina, and removes the roll.

**Manual (post roll to apply)** puts a **Roll Bleeding (1d6 + level)** button on the action's chat message instead, for the Director or the creature's owner. It posts the roll without applying it, for you to apply yourself.

## Making a creature bleed

Bleeding is one of Draw Steel's own conditions, so apply it however you apply conditions: from an ability, the token's status effects, or the [Damage & Conditions Panel](Damage-and-Conditions-Panel). DSCT only checks whether the creature has it when it acts.

## Settings

| Setting | Menu | What It Does |
|---|---|---|
| Conditions | Conditions & Damage | Master toggle. Turn it off and DSCT leaves bleeding alone |
| Bleeding | Conditions & Damage, Bleeding | Rolls the Stamina loss when a bleeding creature acts |
| Bleeding Automation Mode | Conditions & Damage, Bleeding | Auto-Apply (with undo) or Manual (post roll to apply) |
| Status Icons | Conditions & Damage | Change the icon bleeding uses, along with every other status |

## Notes

- Weakness still adds to the loss. The rules say nothing can change it, so that's a known gap: removing it would also lose the squad Stamina handling.
- DSCT reads the action type and the characteristic from the chat message, so a roll posted without them won't be caught.

## Related Pages

- [Damage & Conditions Panel](Damage-and-Conditions-Panel)
- [Recurring Damage](Recurring-Damage)
- [Settings Reference](Settings-Reference)
