# Recurring Damage

Some effects deal damage again at the start of each of the affected creature's turns while they last. Combat Tools reads that damage off the effect and deals it for you.

## Putting it on an effect

Recurring damage is an ordinary Active Effect change, one per damage type. Each change row on the effect sheet has a **toolbox button**, and its **Recurring Damage** group fills the key in for you.

| Change | Mode | Value |
|---|---|---|
| `flags.draw-steel-combat-tools.recurring.<type>` | Add | The damage, as a number or a formula. `<type>` is a damage type such as `cold` or `fire`, or `untyped`. |
| `flags.draw-steel-combat-tools.recurringIgnoresImmunity` | Override | `true` makes the effect's recurring damage ignore immunity to its type. |

A formula is worked out with the affected creature's own values. An effect can carry several types at once, and each is dealt separately.

Without Combat Tools the changes do nothing, so content made for it can carry them safely.

## When it is dealt

At the start of the affected creature's turn, once per round, it takes the recurring damage of every effect on it. Squad members each take their own when the squad's turn starts. A defeated creature takes none, and nothing happens outside combat.

It is dealt as normal damage, so immunity, weakness, death and "takes damage" triggers all work as usual.

## The chat message

Each time, a small **Recurring Damage** chat message lists every effect by name with what it dealt, such as "5 cold damage". The Director and the creature's owner see its button:

- In **Auto-Apply (with undo)**, the damage is already applied and the button is **Undo Recurring Damage**, which restores the Stamina and removes the chat message.
- In **Manual (post damage to apply)**, the button is **Apply Recurring Damage**, and it becomes the undo once pressed.

## Changing it on a chat message

Before an effect with recurring damage is applied, the [Effect Modifiers](Effect-Modifiers) cog on its row can raise, lower, double or halve the damage, change its type, or make it ignore immunity. Those changes are written into the effect when it lands.

## Settings

| Setting | What It Does |
|---|---|
| Recurring Damage | Auto-Apply (with undo), Manual (post damage to apply), or Off. Found under Conditions & Damage, in the Bleeding and Recurring Damage section. |

## Related Pages

- [Effect Modifiers](Effect-Modifiers)
- [Bleeding](Bleeding)
- [Damage & Conditions Panel](Damage-and-Conditions-Panel)
- [Settings Reference](Settings-Reference)
