# Push, Pull, and Slide

The three forced movement types each have different directional rules (*Heroes*, Forced Movement). Select the type in the Forced Movement Panel before executing.

> **Visual coming soon:** gif showing a push, pull, and slide side by side with the arrow preview

## Push

Moves the target **away from** the source token.

- The path goes in a straight line from source to target and continues outward.
- The source token's current square is treated as a wall; the target cannot be pushed back through it.
- With **Wiggly Lines for Push/Pull** on, a push you draw by hand does not have to travel in a straight line. This is against the rules and off by default.
- Supports vertical distance (see [Vertical Movement](Vertical-Movement-and-Falls)).

## Pull

Moves the target **toward** the source token.

- The path goes in a straight line from target toward source.
- Unlike Push, the target can pass through the source token's square (the creature is pulled all the way in).
- **Wiggly Lines for Push/Pull** lets a pull you draw by hand bend as well.
- Vertical direction is **inverted**: a positive Vertical Distance value moves the target **down**, and a negative value moves it **up**. This matches Draw Steel's "pull toward me" semantics when the source is below.
- Supports fast auto-path: enable **Fast Auto-Path** to skip the direction prompt and take the straight-line path.

## Slide

Moves the target in **any direction** the user picks.

- When you execute a slide, you are prompted to click a square on the canvas to indicate direction.
- No restrictions on which direction relative to the source token.
- The target can pass through the source token's square.
- Supports vertical distance.
- **Fast Auto-Path does not apply to Slide**; a direction must always be chosen manually.

A creature cannot be pushed away from itself or pulled toward itself. A push or pull whose source is the target moves 0 squares, and the chat message says why.

## Stability

All three movement types are reduced by the target's **Stability** value (*Heroes*, Stability). A notification says when Stability reduces the distance, and the chat message repeats it, such as "Stability reduced Pull 6 to 3". Check **Ignore Stability** in the panel to bypass this.

When Stability takes the whole move, the target stays put and the chat message says so, such as "Stability reduced Slide 2 to 0".

## Who Does the Moving

Forced movement started from an ability's chat message always uses the creature that used the ability as its source, whatever token you have selected. When the move has a source of its own, such as a push away from another creature, that creature is used instead. Only the [Forced Movement panel](Overview), macros and journal links go by your selected token.

## Size Bonus

If the source token is a larger size than the target and the ability has the Melee and Weapon keywords, both the horizontal and vertical distance increase by 1. A notification says so, and on a Target Damage row the bonus shows as a **Big vs Little** modifier.

## Moved Farther

An effect with **Moved farther by forced movement** makes every forced movement against its bearer go that many squares farther, before Stability. See [Effect Flags](Effect-Flags#forced-movement).

## Safely

A move marked **Safely** follows this term from the Brewery Expanded Glossary: "When a creature is safely force-moved, they cannot be moved in such a way that would harm them, cause them to fall, leave them dying, or otherwise result in them suffering a condition or negative effect."

Combat Tools reads it this way:

- **No collisions.** A step into a wall, an object, a creature, a wall corner or a steep step up isn't allowed, and neither is an occupied square. Nothing breaks and nobody takes collision damage.
- **No falls that hurt.** The creature can't end where its fall would deal damage: 2 or more squares after its Agility and any fall reduction, the same count a real fall uses. A creature that can fly never falls. A vertical push up is allowed when the drop back down is harmless, and a push down is refused when it would hit the ground with squares left over or fall 2 or more squares (see [Driven Into the Ground](Vertical-Movement-and-Falls#driven-into-the-ground)). Passing over a pit or a ledge on the way is fine, since the fall only happens at the end.
- **No harmful areas.** Combat Tools' Damage (Events) areas, its areas that apply a condition, and damaging terrain. The move can't pass through one that acts when a creature enters or moves inside it, and can't end in any of them, even one that only acts at the start or end of a turn. An area limited to some dispositions is safe for everyone else.
- Ending a grab doesn't count as harm.

In the picker, only safe squares are offered, and squares the creature can only pass through are dimmed. Auto Path and Apply All move the creature as far along the line as is safe and stop short. When no square is safe, the creature stays put and the chat message says it can't be moved safely; the move still counts as done. Safely wins over Juggernaut Mode.

Mark a move Safely with the **Safely** box on the Forced Movement panel or on a Target Damage row's Modify panel, the **Safely** property on an ability's or a flat effect's forced movement, or the `safely` word in an [enricher](Enrichers#push-pull-and-slide).

## What the Chat Message Lists

The chat message for each move names the type and the distance moved, then lists everything that changed it:

- squares added by **Moved farther by forced movement**
- modifiers from the Target Damage panel, such as **Big vs Little** or **Spent**, and from Draw Steel: Triggers, each with its amount and name
- extra collision damage, fall reduction, no fall damage and the collision damage choices
- Ignore Stability, or how far Stability reduced the move

A move cut to 0 squares still posts a chat message, saying what stopped it.

## Forced Movement From Abilities

An ability's own push, pull or slide appears as a row under each target in the [Target Damage](Target-Damage-Integration#forced-movement) panel on Draw Steel 1.1. On Draw Steel 1.2 it is a **Forced Movement** row in each target's section, changed from the section's three dots menu. See [Target Sections](Target-Sections#forced-movement).

Its distance can use `@spend`, the Heroic Resource spent on the ability beyond its cost. `push 1 + @spend` pushes 1 square farther for each extra point spent, and the extra squares show as a **Spent** modifier on the row.

A forced movement [flat effect](Flat-Effects) has two more fields:

| Field | What it does |
|---|---|
| **Away From** | What the movement is measured from: **The User**, or **The Area's Center**, for lines like "each target is pushed 2 squares away from the center of the area". |
| **Only Targets That Are** | Shows the movement only on targets with this condition, for lines like "you can push each creature frightened this way". The distance can read the target too, such as `@target.movement.value` for their speed. |

## Multiple Targets

When several tokens are targeted:

- Each token is processed in turn, using the same distance and type settings.
- Without Fast Auto-Path, you pick a direction for each token individually before it moves.
- With Fast Auto-Path (Push/Pull only), all targets move simultaneously using computed straight-line paths.
- The resulting chat message contains a single **Undo Movement** button that reverses all of them.

## Settings

| Setting | What It Does |
|---|---|
| Wiggly Lines for Push/Pull | A push or pull you draw by hand does not have to travel in a straight line. Off by default |
| Auto Path My Forced Movement | Forced movement from your own abilities starts on Auto. Everyone sets their own |
| Corner Cut Movement | Whether cutting the corner of a wall counts as hitting it or is refused |

## Related Pages

- [Forced Movement Overview](Overview)
- [Vertical Movement & Falls](Vertical-Movement-and-Falls)
- [Collision Rules](Collision-Rules)
- [Effect Flags](Effect-Flags)
- [Target Damage Integration](Target-Damage-Integration)
- [Target Sections](Target-Sections)
