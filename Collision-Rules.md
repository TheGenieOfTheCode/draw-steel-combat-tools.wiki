# Collision Rules

When a forced movement path hits an obstacle, the engine either stops the token, deals collision damage, or both, depending on what the obstacle is and how your settings are configured.

> **Visual coming soon:** gif showing a token being stopped by a wall vs. colliding through a creature

## What Counts as an Obstacle

**Walls (hard stop)**
Walls block forced movement completely. The token stops at the last open square before the wall. Wall Builder walls can be breakable; see [Wall Builder](Wall-Builder) for how materials work.

An **open door** is not an obstacle. A token can be pushed straight through a doorway standing open, while a closed or locked one still stops it. The same holds for doors that have been converted into Wall Builder tiles: such a tile is passable only when every wall making it up is an open door, so a partly built or stubbed out door stays solid.

**Other tokens (collision damage)**
When a moving token's path crosses another token's square, the moving token stops and both tokens may take collision damage. The damage amount depends on the remaining distance of the move at the point of impact. The **Collision Damage** dropdown in the FM Panel controls who takes damage: you can suppress it for the mover, the obstacle, or both.

**Tiles (obstacle tiles)**
Certain tiles on the canvas are flagged as obstacles. Tokens colliding with obstacle tiles behave similarly to wall collisions.

**Elevation overlap**
At the wrong elevation, tokens that would otherwise be in each other's path do not collide. Collision only triggers when tokens are at overlapping elevations. A wall with a height, from Wall Height or CTLib, only stops a token moving within that height, so a creature can be pushed over a low wall or off the top of a cliff.

## Elevation Steps

A token being force moved normally climbs a one square rise without noticing it. A rise of 2 or more squares is a collision: the side of raised ground from DS Terrain Designer, or of a CTLib **Terrain** solid block. With **Collide on 1-Square Elevation Steps** enabled, moving into a square one elevation higher counts as a collision instead, so shoving someone into a low ledge hurts them. Steps down are unaffected.

That setting lives in the Draw Steel Terrain Designer section of the compatibility settings, since that is usually where terrain of this shape comes from.

## Corner Cutting

By default, a forced movement path can cut diagonally past a wall corner with **Collide** behavior: the token hits the corner, takes collision damage, and stops. Switch this in settings to **Block** to make diagonal corners completely impassable.

| Mode | Behavior |
|---|---|
| Collide (default) | Token reaches the corner, collides, and stops there |
| Block | Corner is treated as a wall; token stops before it |

## Stability

Each token has a Stability value from the Draw Steel system. Before any forced movement runs, the distance is reduced by the target's Stability. A notification in chat shows the original and reduced distance.

- Check **Ignore Stability** in the FM Panel to bypass this for a specific move.
- Stability is per-token; it does not carry over between multiple targets in the same execution.

## Friendly Fire

When a forced movement path would collide a moving token with an **allied** token:

- **Case 1 (source is the ally):** If the initiating token and the colliding ally are on the same side, the move is blocked entirely before running. A warning appears so the Director can decide whether to proceed.
- **Case 2 (bystander ally):** If an unrelated ally is in the path, a per-collision confirmation dialog appears before impact.

The **Friendly Fire Confirmation** setting controls whether these dialogs appear (on by default).

## Illegal Movement

Some paths may require placing a token in a blocked space (for example, a large token that cannot fully fit). By default, these moves are blocked. Enable **Allow Illegal Movement** in settings to permit placing tokens in technically blocked squares when no valid position exists.

## Settings

| Setting | Default | What It Does |
|---|---|---|
| Corner Cut Movement | Collide | What happens when forced movement cuts the corner of a wall. Collide on Corner Cuts treats it as hitting the wall. Block Corner Cutting refuses the path instead, which is rougher going. |
| Wiggly Lines for Push/Pull | Off | A push or a pull you draw by hand does not have to travel in a straight line. Strictly against the rules, but it is fun, so it is here. |
| Allow Illegal Movement | Off | Let a creature move anyway when a condition should stop it, warning you instead of blocking the move. |
| Friendly Fire Confirmation | On | Ask in chat when a forced move would send an ally into something and hurt them. |
| Allow Allies to Dodge | Off | Allow smaller allies to get out of the way of big enemies using a chat confirmation prompt. Requires Friendly Fire Confirmation. |
| Corpses Block Movement | Off | Creatures that have fallen still block forced movement, and cannot be shifted out of the way. |
| Collide on 1-Square Elevation Steps | Off | A creature pushed into ground one square higher collides with it instead of climbing up. Steps down are unaffected. |
| Below the Ground Counts as Burrowing | On | A creature at a negative elevation cannot be moved by force, since it counts as burrowing. Turn this off on maps whose ground goes below elevation 0. A creature with the Burrow status is still safe either way. |
| Burrow and Fly Statuses Decide | Off | The Burrow and Fly statuses settle how a creature is moved, whatever its elevation: a burrowing creature cannot be moved by force at all, and a flying one is always moved up or down rather than across. |
