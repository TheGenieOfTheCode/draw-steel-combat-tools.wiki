# Frightened

Uses the system's own Frightened condition, makes sure it always knows who caused it, and stops a frightened creature from willingly moving closer to that creature.

## Applying Frightened

Every way of applying Frightened works: the token HUD, the actor sheet, an ability's effect button, an apply [enricher](https://github.com/MetaMorphic-Digital/draw-steel/wiki/Enrichers) in ability text, the Target Damage message on Draw Steel 1.1, and the [Damage & Conditions Panel](Damage-and-Conditions-Panel).

Frightened always needs a source, the creature causing the fear:

- When the source is already known, such as the creature whose ability applied it, it is filled in for you.
- When exactly one token other than the frightened creature is selected, that token is the source.
- Otherwise a picker asks you to click the source. Cancel it and nothing is applied.

The effect is named after its source, for example **Frightened [Goblin Assassin]**.

> **Visual coming soon**

## Banes and Edges

The system adds a bane when a frightened creature targets the source of its fear, and an edge when that source targets it. In the roll dialog both appear by name and can be clicked off like any other modifier. See [Visible Modifiers](Visible-Modifiers).

## Movement Enforcement

When a frightened token moves:

- If it would end up closer to the source of its fear, the move is blocked, or allowed with a warning when **Allow Illegal Movement** is on.
- A canvas ping appears on the source to show everyone what is being avoided.
- If a wall blocks sight between the two, the restriction is lifted for that move.

Forced movement is never blocked, since the creature is not moving willingly.

## Removal

Frightened ends when:

- Its duration runs out (end of turn, save ends, end of the encounter).
- The source dies, when [Death Tracker](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki) is active.
- It is toggled off from the token HUD or deleted from the sheet.

## Settings

| Setting | What It Does |
|---|---|
| Conditions | Master toggle for everything on this page |
| Frightened | Stops a frightened creature from moving closer to its source |
| Allow Illegal Movement | Warns instead of blocking the move |
| Status Icons | Change the icon Frightened uses |

## Notes

- Frightened effects made by an older version of Combat Tools are converted to the system's condition when the world loads, keeping their source and duration.
