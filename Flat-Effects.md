# Flat Effects

Flat effects let an ability do something guaranteed, without a power roll deciding whether it happens. They cover damage, forced movement, conditions, resources, healing, condition removal, and teleportation, and they appear as buttons on the ability's chat message.

> **Visual coming soon**

## Enabling Flat Effects

Flat effects are controlled by their own settings menu, found under **Flat Effects Settings** in the module settings.

The master switch is **Flat Effects**. When it is off, the flat effect types disappear from the effect creation dialog and no buttons appear in chat, but any effects you have already built stay safe on their abilities and can still be edited. Turning the switch back on brings them back exactly as they were.

## Adding a Flat Effect to an Ability

1. Open the ability item and go to its **Effects** section.
2. Add a new special effect.
3. Choose one of the flat effect types from the **Type** dropdown.
4. Fill in the fields for that type and save.

The effect now appears as a button on every chat message that ability produces.

## Effect Types

The Damage, Forced Movement,  Applied Effect, and Gain Resource effects are the same as their Power Roll counterparts from the base system, but there are a few new ones, and more may come eventually.

| Type | What it does |
|---|---|
| Heal | Restores stamina or grants temporary stamina |
| Cleanse | Removes effects that match certain parameters |
| Teleport | Teleports, swaps places, or teleports adjacent (see [Teleport](Teleport)) |

An Applied Effect's **Override End** sets how long the effect lasts on each target, and its chat button shows the effect's name. With a potency, its row gets the same Affected or Resisted stamp as the ability's own conditions, see [Potency Checks](Potency-Checks).

Every type has two optional text fields. **Preview Text** replaces the automatic description in the summary line above the target rows, and **Button Label** replaces the automatic label on the chat button itself. Leave them blank to let the effect describe itself.

## Heal

Heal has several shapes, controlled by its fields:

- **Amount** is either the recovery value of a chosen actor or a custom formula.
- **Spend a Recovery** makes the heal cost a recovery, spent either by the source or by the target.
- **Temporary Stamina** grants temporary stamina instead of healing.
- **Repeatable** keeps the button active after use, so one message can heal several targets in turn.

## Cleanse

Cleanse removes an effect from the target. Choose which effects qualify by **expiry event** (such as save ends or end of turn) or by **status condition** (such as prone or restrained), and any effect matching either filter can be cleansed.

If a target has several matching effects, a picker asks which one to remove. Cleansing can be undone, which restores the removed effect exactly as it was.

## Damage That Answers Other Damage

Some triggered abilities deal damage worked out from the damage that set them off, such as the Talent's Feedback Loop, which deals psychic damage equal to half the triggering damage. Write that in a flat Damage value with **`@triggerDamage`**:

```
floor(@triggerDamage / 2)
```

Where the number comes from depends on how the ability is used.

Used from [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki), the module already knows what the damage was, so it supplies the figure and targets the creature that set the trigger off. Nothing is asked and nothing is typed.

Used by hand, a dialog asks for the damage before the ability posts, in the same way the system asks for a scaling value. The answer is stored on the chat message, so it survives a reload and everyone at the table sees the same number.

An ability with no `@triggerDamage` in any of its values is never asked about.

## Spending a Resource

Every flat effect type has an optional **Spend Resource** toggle and a cost. When the effect is used, the cost is deducted from the owner's heroic resource, or from malice for a monster ability.

The cost is charged once per message, not once per target, so a flat effect used against five targets still costs what the ability says it costs. If the owner cannot pay, the effect warns and does nothing.

## In Chat

Without [Draw Steel: Target Damage](Target-Damage-Integration), flat effects appear as buttons at the bottom of the ability message. Target the tokens you want, then click the button.

With Draw Steel: Target Damage active, flat effects become full per-target rows with apply, undo, and edit controls, exactly like the system's own damage rows, and a summary line appears under the targeting header describing what the ability will do.

A flat Damage row gets the [Visible Modifiers](Visible-Modifiers) treatment, with its own bonuses, penalties, and damage type changes. Those belong to the flat damage alone, so a bonus added to the ability rolled damage does not reach it, and one added here does not reach the roll.

Halving and doubling apply to every damage row of the ability, since they normally describe something about the target rather than the strike. Surges are not offered at all, because the rules let you spend them on rolled damage and flat damage is not rolled.

## Settings

| Setting | What It Does |
|---|---|
| Flat Effects | Master switch for the whole system |
| Spend Resource On By Default | Whether new effects start with Spend Resource enabled |
| Default Spend Cost | The cost new effects start with |
| Default Damage Formula | Starting formula for new Damage effects |
| Default Damage Type | Starting damage type for new Damage effects |
| Default Movement Type | Push, pull, or slide for new Forced Movement effects |
| Default Distance | Starting distance for new Forced Movement effects |
| Default Potency Strength | Weak, average, or strong for new Applied Effects |
| Default End Condition | Starting end condition for new Applied Effects |
| Default Resource Type | Starting resource for new Gain Resource effects |
| Default Resource Amount | Starting amount for new Gain Resource effects |
| Default Heal Amount Type | Recovery value or custom formula for new Heal effects |
| Temporary Stamina By Default | Whether new Heal effects grant temporary stamina |
| Repeatable Cleanse By Default | Whether new Cleanse effects stay active after use |

## Related Pages

- [Visible Modifiers](Visible-Modifiers)
- [Target Damage Integration](Target-Damage-Integration)
- [Teleport](Teleport)
- [Settings Reference](Settings-Reference)
