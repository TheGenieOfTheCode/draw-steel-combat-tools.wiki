# Taunted

Uses the system's own Taunted condition and makes sure it always knows who did the taunting.

## Applying Taunted

Every way of applying Taunted works: the token HUD, the actor sheet, an ability's effect button, an apply [enricher](https://github.com/MetaMorphic-Digital/draw-steel/wiki/Enrichers) in ability text, the Target Damage message on Draw Steel 1.1, Censor's Judgement, and the [Damage & Conditions Panel](Damage-and-Conditions-Panel).

Taunted always needs a source, the taunting creature:

- When the source is already known, such as the creature whose ability applied it, it is filled in for you.
- When exactly one token other than the taunted creature is selected, that token is the source.
- Otherwise a picker asks you to click the source. Cancel it and nothing is applied.

The effect is named after its source, for example **Taunted [Human Censor]**.

> **Visual coming soon**

## Double Bane

The system gives a taunted creature a double bane on abilities that do not target the taunter, as long as it has line of effect to the taunter. In the roll dialog that appears by name and can be clicked off like any other modifier. See [Visible Modifiers](Visible-Modifiers).

## Removal

Taunted ends when:

- Its duration runs out (end of turn, save ends, end of the encounter).
- The taunter dies, when [Death Tracker](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki) is active.
- It is toggled off from the token HUD or deleted from the sheet.

## Settings

| Setting | What It Does |
|---|---|
| Conditions | Master toggle for everything on this page |
| Taunted | Adds an Apply Taunted button to Target Damage messages on Draw Steel 1.1. On Draw Steel 1.2 the system's own button in each target's section applies it |
| Status Icons | Change the icon Taunted uses |

## Notes

- Taunted effects made by an older version of Combat Tools are converted to the system's condition when the world loads, keeping their source and duration.
