# Vertical Movement & Falls

Forced movement can include a vertical (elevation) component. When a token ends up higher than the ground beneath it and cannot fly, it falls, and fall damage is worked out and applied for you.

> **Visual coming soon:** gif showing the vertical popup, token changing elevation, and fall damage chat message

## Setting a Vertical Distance

In the Forced Movement Panel, enable the **Vertical** checkbox. A number field appears:

- Enter a positive number to move the target **up**.
- Enter a negative number to move the target **down**.
- Leave the field blank to match the horizontal distance automatically.
- For **Pull** only, positive values move the target **down** (toward the source when the source is below).

When you click Execute with a vertical distance set, a popup appears to let you confirm the exact value before the move runs.

## The Falling Rule

A creature that falls 2 or more squares takes 2 damage for each square it falls, to a maximum of 50, and lands prone. It can reduce the effective height of the fall by its Agility score, to a minimum of 0. Being force moved downward counts as falling (*Heroes*, Falling).

A creature that lands on another creature deals that creature the same damage. The falling creature then lands in the nearest unoccupied space, and the creature it landed on is knocked prone if the faller's size is greater than its Might score.

## How DSCT Resolves a Fall

1. The distance fallen, in squares, is the drop from where the creature ends up to the ground or the top of whatever stands beneath it. The ground follows CTLib **Terrain** regions and DS Terrain Designer heights, so a creature lands on top of a solid block or at the bottom of a pit.
2. The creature's **Agility** is taken off that distance, along with any **Fall Reduction** set in the panel and anything a trigger takes off or adds.
3. If 2 or more squares remain, the creature takes 2 damage per square, up to the **Fall Damage Cap**, and lands prone.
4. A creature that can fly does not fall.

A trigger can also catch a creature, so it lands safely with no damage, or stop the fall in the air.

## Fall Chat Messages

A fall from forced movement is reported in the forced movement chat message, with the distance, what reduced it and the damage.

Any other fall, such as a teleport that ends in midair or the **Apply Fall** macro, posts a chat message of its own before the damage is dealt. It lists:

- how far the creature falls
- how much its Agility reduces the fall
- each trigger that reduced or increased the fall, by name
- the damage, or that the fall was too short to deal any, or that the creature was caught
- that the creature lands prone, when the fall dealt damage

## Falls on Draw Steel 1.2

Draw Steel 1.2 posts its own falling chat message with a **Fall** button. DSCT fits in around it:

- The ground follows DSCT's terrain, so raised ground and Solid Blocks count as floors. On a scene without levels, a creature above the ground falls to the ground.
- During combat, a creature left in the air falls straight away, for example when a flying creature loses its flight, instead of at the end of its turn. A creature that can fly or hover stays aloft.
- With **Resolve Falls Automatically** on, the fall resolves as soon as the message appears. The creature's full Agility reduction is taken off as the system's own edit, then it drops, takes the damage and lands prone. The Fall button shows it as applied, its tooltip lists the result, and the small segment beside it undoes the fall. With the setting off, click **Fall** to resolve it.
- Changing a fall with the system's **Modify Fall** applies the new damage.

## Fall Confirmation

With **Fall Confirmation** on, a chat message asks before a fall is resolved, so the Director can cancel it, for example when the creature has a fly speed the module does not know about. A fall at the end of a teleport is never asked about. It is off by default.

## Fall Reduction

The **Fall Reduction** field in the panel shortens a fall by that many squares, on top of Agility. Use this for abilities that say "reduce fall damage by X squares."

## No Fall Damage

Check **No Fall Damage** in the panel to skip fall damage for this move regardless of elevation change, both for the creature that falls and for any creature it lands on.

## Settings

| Setting | Default | What It Does |
|---|---|---|
| Fall Damage Cap | 50 | The most damage one fall can deal |
| Fall Confirmation | Off | Ask in chat before resolving a fall |
| Resolve Falls Automatically | On | On Draw Steel 1.2, resolve the system's falling chat message as soon as it appears, with an Undo button |

## Related Pages

- [Push, Pull, and Slide](Push-Pull-Slide)
- [Collision Rules](Collision-Rules)
- [Teleport](Teleport)
- [Macro Reference](Macro-Reference)
