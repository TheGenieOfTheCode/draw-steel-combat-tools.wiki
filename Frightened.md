# Frightened

Enforces the Draw Steel Frightened condition: a frightened creature cannot willingly move closer to the source of its fear.

## Applying Frightened

1. Open the [Damage & Conditions Panel](Damage-and-Conditions-Panel).
2. Set the **Source Token** to the creature causing the fear.
3. Enable **Frightened** and select a duration.
4. Click **Apply**.

The condition is stored as an active effect on the target actor. The source token is recorded so the engine knows which direction to enforce.

> **Visual coming soon**

## Movement Enforcement

When a frightened token attempts to move toward the fear source:

- DSCT calculates the grid distance between the token's current position and its intended destination, relative to the fear source.
- If the token would end up closer to the source, the move is blocked (or flagged, depending on the **Illegal Movement** setting).
- A canvas ping appears on the fear source to remind everyone at the table what is being avoided.

Line-of-effect is checked before enforcement. If a solid wall blocks line of effect between the frightened token and its source, the restriction is lifted for that move.

## Removal

Frightened is automatically removed when:

- The duration expires (turn end, save, respite, or custom count).
- The fear source token is defeated.
- The Director manually removes the effect.

## Settings

| Setting | What It Does |
|---|---|
| Enable Conditions System | Master toggle; disables Frightened enforcement if off |
| Frightened Effect Icon | Icon used for the Frightened active effect; change with the file picker |
| Illegal Movement Mode | Block (hard stop) or Allow (soft warning message) |

## Notes

- Frightened requires a source token. If the source token is missing from the scene, the condition is removed automatically.
- The condition works regardless of whether the frightened creature is a player character or NPC.
