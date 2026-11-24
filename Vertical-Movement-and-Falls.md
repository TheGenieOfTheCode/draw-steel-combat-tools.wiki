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

A creature that falls 2 or more squares takes 2 damage for each square it falls, to a maximum of 50, and lands prone. It can reduce the effective height of the fall by its Agility score, to a minimum of 0 (*Heroes*, Falling).

A creature that lands on another creature deals that creature the same damage. The falling creature then lands in the nearest unoccupied space, and the creature it landed on is knocked prone if the faller's size is greater than its Might score.

## Driven Into the Ground

Forced movement that moves a creature down counts as a fall for the distance it travels down, and its Agility doesn't reduce that fall. If the creature reaches the ground with distance left over, it also collides with the ground like any other object: 2 damage plus 1 for each square left.

## How DSCT Resolves a Fall

Every fall goes through Draw Steel's own falling chat message and its **Fall** button: a forced movement that ends in the air, a teleport that arrives above the ground, a creature that loses its flight, and a turn that ends in the air.

1. The distance fallen, in squares, is the drop from where the creature ends up to the ground or the top of whatever stands beneath it. The ground follows CTLib **Terrain** regions and DS Terrain Designer heights, so a creature lands on top of a solid block or at the bottom of a pit. On a scene without levels, a creature above the ground falls to the ground.
2. The creature's **Agility** is taken off that distance, along with any **Fall Reduction** set in the panel and anything a trigger takes off or adds.
3. If 2 or more squares remain, the creature takes 2 damage per square, up to the **Fall Damage Cap**, and lands prone.
4. A creature that can fly does not fall: it has a fly speed or Hover, and it isn't prone, restrained or at speed 0. The Flying condition alone doesn't count, as in the core Draw Steel system, unless **Fly Status Counts as Flying** is on.

A trigger can also catch a creature, so it lands safely with no damage, or stop the fall in the air. A fall onto a breakable tile can break it, the same way a collision does.

With **Resolve Falls Automatically** on, the fall resolves as soon as the message appears. The creature's Agility reduction is taken off as the system's own edit, then it drops, takes the damage and lands prone. The Fall button shows it as applied, its tooltip lists the result, and the small segment beside it undoes the fall. With the setting off, click **Fall** to resolve it, which also gives the Director a moment to check the fall first. Falls from forced movement always resolve straight away, as part of the move.

Changing a fall with the system's **Modify Fall** applies the new damage.

During combat, a creature left in the air falls straight away, for example after moving or teleporting into the air, or when a flying creature loses its flight, instead of at the end of its turn. **When Creatures Fall** can leave those falls to the end of the creature's turn, as the core Draw Steel system does on its own. Falls from forced movement always happen as part of the forced movement.

The **Apply Fall** macro is the exception: it drops the selected creature at once and posts a chat message of its own, with the distance, the reductions, the damage and an Undo.

## Undo

The forced movement or teleport chat message says that the creature falls and points to the falling message. Its **Undo** takes back the fall too, including the damage to any creature it landed on. Undoing the fall alone, from the falling message, leaves the move in place.

## Fall Reduction

The **Fall Reduction** field in the panel shortens a fall by that many squares, on top of Agility. Use this for abilities that say "reduce fall damage by X squares."

## No Fall Damage

Check **No Fall Damage** in the panel to skip fall damage for this move regardless of elevation change, both for the creature that falls and for any creature it lands on.

## Settings

| Setting | Default | What It Does |
|---|---|---|
| Fall Damage Cap | 50 | The most damage one fall can deal |
| Resolve Falls Automatically | On | Resolve every falling chat message as soon as it appears, with an Undo button. Off leaves the Fall button to click. Forced movement falls always resolve |
| When Creatures Fall | Right After They Move | When an airborne creature checks if it falls during combat: right after it moves or teleports, or at the end of its turn |
| Fly Status Counts as Flying | Off | The Fly status alone keeps a creature in the air and lets forced movement move it up or down |

## Related Pages

- [Push, Pull, and Slide](Push-Pull-Slide)
- [Collision Rules](Collision-Rules)
- [Teleport](Teleport)
- [Macro Reference](Macro-Reference)
