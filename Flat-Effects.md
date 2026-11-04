# Flat Effects

Flat effects let an ability do something guaranteed, without a power roll deciding whether it happens. They cover damage, forced movement, conditions, resources, healing, ending effects, teleporting and granting actions, and they appear as enrichers in the ability's text.

> **Visual coming soon**

## Enabling Flat Effects

Flat effects are controlled by their own settings menu, found under **Flat Effects Settings** in the module settings.

The master switch is **Flat Effects**. When it is off, the flat effect types disappear from the effect creation dialog and nothing appears in chat, but any effects you have already built stay safe on their abilities and can still be edited. Turning the switch back on brings them back exactly as they were.

## Adding a Flat Effect to an Ability

1. Open the ability item and go to its **Effects** section.
2. Add a new special effect.
3. Choose one of the flat effect types from the **Type** dropdown.
4. Fill in the fields for that type and save.

The effect now appears in the ability's text, on its sheet, in its tooltips and on every chat message it produces.

## Effect Types

The Damage, Forced Movement, Applied Effect, and Gain Resource effects are the same as their Power Roll counterparts from the base system, with a few extra fields. The others are new.

| Type | What it does |
|---|---|
| Heal | Restores Stamina or grants temporary Stamina |
| Cleanse | Ends effects that match certain filters |
| Teleport | Teleports, swaps places, teleports next to a creature, or moves a creature into another's space (see [Teleport](Teleport)) |
| Grant Action | Lets the user or each target use an action now without spending one (see [Grant Action](Grant-Action)) |

Every type has two optional text fields. **Preview Text** replaces the automatic description in the summary line above the target rows, and **Button Label** replaces the automatic label on the enricher or button. Leave them blank to let the effect describe itself.

## In the Ability's Text

With [Advanced Enrichers](Advanced-Enrichers) on, the default, each flat effect shows as an enricher in the ability's text, like `[[/heal 5]]` or `[[/push 2]]`. On a chat message it gets its own faces, modifiers and undo.

To place an effect in a particular spot, write `[[/flat Name]]` there, using the effect's name or Button Label. An effect not placed this way is added at the end of the ability's last effect text. See [Enrichers](Enrichers#flat).

A flat Damage effect that goes to each target, with one damage type the ability's rolled damage already has and an amount that doesn't read the target, joins that damage as a modifier instead of showing on its own. "Deals an extra 2 fire damage" then reads as +2 on the fire damage the ability rolled.

An effect that can't be written as an enricher, such as damage worked out per target with `@target`, keeps its own row in the Target Damage panel. With Advanced Enrichers off, every flat effect gets a row there instead, with apply, undo and edit controls. Grant Action needs Advanced Enrichers.

On Draw Steel 1.2, those rows are buttons in each target's section of the chat message, acting on that section's target, and a flat Damage effect that joins the rolled damage shows as a damage modifier there. See [Target Sections](Target-Sections).

With **Apply My Abilities Automatically** on, flat effects apply along with the rest of the chat message. A Teleport, a Cleanse without **Every Match**, a Forced Movement not set to auto path, and anything that costs a resource wait for a click.

## Who It Reaches

Most types have a **Goes To** field.

| Type | Choices |
|---|---|
| Damage | Each Target, Other Creatures |
| Heal | Each Target, The User, Other Creatures |
| Gain Resource | The User, Each Target, Other Creatures |
| Cleanse | Each Target, The User |
| Grant Action | The User, Each Target |

**Other Creatures** is for lines like "each enemy adjacent to the target takes 2 damage". It adds these fields:

| Field | What it does |
|---|---|
| Who | Everyone in Reach, or Picked by the User |
| Measured From | Each Target, The User, or The Area, meaning creatures inside the ability's area |
| Within (Squares) | 1 means adjacent. Ignored when measured from the area |
| Creatures | Any, Allies or Enemies, judged from the user's side |
| How Many | How many the user picks, for Picked by the User |
| Can Include the User | For lines like "you can target yourself instead of one ally" |

With Picked by the User, the enricher has no faces until the user picks with its crosshair.

An Applied Effect has **Exclusively Include the User** instead, for a line that belongs to the one using the ability and nobody else.

## Applied Effect

**Override End** sets how long the effect lasts on each target. With a potency, each target is checked against it and resists or is affected, see [Potency Checks](Potency-Checks).

## Gain Resource

**Pre-Applied** grants the resource the moment the ability is posted, rather than waiting for a click. It can still be undone. A gain that reaches a creature other than a hero does nothing, and its face says so.

## Forced Movement

**Away From** measures the movement from the user, or from the center of the ability's area for lines like "each target is pushed 2 squares away from the center of the area".

**Only Targets That Are** shows the movement only on targets with a condition, for lines like "you can push each creature frightened this way". The distance can then read the target, like `@target.movement.value` for their speed.

The distance can also use `@spend`, so it grows with what the user spent beyond the ability's cost.

The **Safely** property moves the creature only where it comes to no harm, for lines like "you can safely push each creature". See [Safely](Push-Pull-Slide#safely).

## Heal

- **Amount** is either a Recovery Value or a Custom formula. **Recovery Value Of** picks whose. A formula can read `@dealt`, the damage this chat message has dealt so far, so `floor(@dealt / 2)` heals half the damage dealt.
- **Spend a Recovery** makes the heal cost a Recovery. **Recovery Spent By** is the user, the target, or **An ally who agrees**: the user picks an ally within **Ally Range** squares of the target, and that ally's player is asked first.
- **Temporary Stamina** grants temporary Stamina instead of healing. A smaller amount doesn't replace a larger one the target already has.
- **Adds to Its Own Temporary Stamina** adds to temporary Stamina the target still has from this same ability, instead of replacing it.
- **Repeatable** lets one chat message heal the same creatures again. Clicking an applied face undoes its last use.

A minion in a squad can't be healed this way, and its face says so.

## Cleanse

Cleanse ends an effect on the target. Choose which effects qualify:

- **Expiry Filter** matches effects by how they end, such as save ends or end of turn.
- **Status Filter** matches conditions, such as prone or restrained.
- **Imposed By** keeps only effects imposed by an ability with one of these keywords, such as Magic or Psionic. Alone, it matches every such effect.

An effect matching either the expiry or the status filter qualifies. **Every Match** ends all of them at once. Otherwise, when several qualify, a window asks which one to end. **Repeatable** works as it does for Heal.

Undoing a cleanse restores the removed effect exactly as it was.

## Teleport

| Field | What it does |
|---|---|
| Mode | Teleport, Teleswap, Teleport Adjacent to Target, or Teleport Into Target's Space, which moves a creature the user picks into the target's space |
| Who Teleports | For a plain Teleport: Self moves the user, Target moves the targeted creature |
| Partner Keywords | Only creatures with one of these monster keywords can be the other end, like `voiceless talker` |
| Partner Can Be | Any Creature, Minions Only, or Non-Minions Only |
| Distance | Squares, as a formula that can read characteristics and `@spend` |
| Animate Phase, Phase Color, Duration (ms) | How the token fades out and back in |

In a chat message, the faces are the targets, or the user for a plain Teleport of Self. A target that doesn't fit the partner rules fades out. See [Teleport](Teleport).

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

Every flat effect type except Grant Action has an optional **Spend Resource** toggle and a cost. When the effect is used, the cost is deducted from the owner's Heroic Resource, or from Malice for a monster ability.

The cost is charged once per chat message, not once per target, so a flat effect used against five targets still costs what the ability says it costs. Undoing it for every target refunds it. If the owner cannot pay, the effect warns and does nothing.

## Modifiers

A flat Damage enricher's cog opens the [Visible Modifiers](Visible-Modifiers) damage editor, one tab per target. Those modifiers belong to the flat damage alone, so a bonus added to the ability's rolled damage does not reach it, and one added here does not reach the roll. The other types have their own modifiers, listed on [Advanced Enrichers](Advanced-Enrichers#modifiers).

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
| Temporary Stamina By Default | Whether new Heal effects grant temporary Stamina |
| Repeatable Cleanse By Default | Whether new Cleanse effects stay active after use |

## Related Pages

- [Advanced Enrichers](Advanced-Enrichers)
- [Grant Action](Grant-Action)
- [Enrichers](Enrichers)
- [Visible Modifiers](Visible-Modifiers)
- [Target Damage Integration](Target-Damage-Integration)
- [Target Sections](Target-Sections)
- [Teleport](Teleport)
- [Settings Reference](Settings-Reference)
