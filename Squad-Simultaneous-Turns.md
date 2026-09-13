# Squad Simultaneous Turns

When a squad takes its turn, all members activate at the same time. Start-of-turn effects, combat markers, and end-of-turn saves all apply to every token in the group together.

## How It Works

When the Director clicks to activate any member of a squad, DSCT automatically activates every other member of that group simultaneously. All tokens display a turn marker at the same time, and start-of-turn effects fire for each one.

When the squad's turn ends, end-of-turn effects and expiration checks run for every member, not just the one who was formally "active."

## Turn Markers

Foundry only gives a turn marker to the one combatant whose turn it formally is, so DSCT draws them for the rest of the group itself. With **Subtle Turn Markers** on they get the coloured glow instead, and that is drawn on the token; with it off they get the same spinning ring Foundry uses, drawn underneath the token so it sits below everything else on the scene.

Those module-drawn rings follow their token around, including onto the translucent preview you drag before dropping, which is why a squad member being moved looks the same as the formally active one.

One consequence worth knowing: the rings belong to DSCT rather than to Foundry, so they depend on **libWrapper**. Without it the group's other members simply have no marker, and only the formally active one is highlighted.

> **Visual coming soon**

## Sibling Groups

If you want multiple separate groups to share an initiative slot, name them with a letter suffix after a number:

| Name | Groups Together With |
|---|---|
| Group 1a | Group 1b, Group 1c, ... |
| Group 1b | Group 1a, Group 1c, ... |
| Red 2a | Red 2b |

When any member of a sibling group activates, all sibling groups activate alongside it.

## Combat Log Integration

When Squad Simultaneous Turns is enabled, turn start and end messages in chat show the squad's name as a hoverable link. Hovering highlights all squad tokens on the canvas. The tooltip shows the full composition: minion counts, captain name, and any non-captain members.

## Settings

| Setting | What It Does |
|---|---|
| Squad Simultaneous Turns | Activate all squad members together when any one is activated |

Found in: **Settings → Squad Labels**
