# Crossfade

Gives the Crossfade hero their edge on strikes and reminds them that they may Disengage afterwards.

Crossfade is **homebrew content** from SurfingBird's (bendking) Shadow Reshade, so its setting only shows once **Homebrew Options** is on, in the Table and Interface group of the Combat Tools settings tab. It then appears in the **Class Features** window, under Shadow.

## How It Works

Crossfade tracks melee and ranged strikes separately. On each of the hero's turns, a kind of strike they did not use on their previous turn gets an edge.

- While a kind is available, the hero carries a **Crossfade: Melee Edge** or **Crossfade: Ranged Edge** effect, so you can see at a glance which one is ready.
- When the hero rolls a strike of that kind, the edge is added to the roll, at most once per kind each turn. In the Alternative Ability Roll UI it shows as a **Crossfade** modifier you can switch off.
- An ability that is both melee and ranged counts as whichever its damage is set to.

After a strike that used the edge, a chat message reminds the hero that they may **Disengage as a free triggered action** once the strike resolves. For a melee strike it always appears; for a ranged strike only when the target is within 5 squares.

The edge effects are removed when combat ends.

## Requirements

- The hero must have the **Crossfade** feature on their sheet.
- **Homebrew Options** must be on, and **Crossfade** must be on in the Class Features window, under Shadow.
- **Ability Automation** must be on.

## Settings

| Setting | What It Does |
|---|---|
| Crossfade | Turns the edge and the Disengage reminder on or off |

## Notes

- Switching the Crossfade modifier off in the roll window also skips the Disengage reminder for that strike.
- Because this is homebrew, the trigger logic may need adjustment as the supplement changes.
