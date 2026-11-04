# Squad Targeting

When one minion in a squad uses a signature ability, the whole squad strikes with it. Squad Targeting asks who is hitting whom, draws the answer on the canvas, and folds the extra free strike damage into the right targets.

> **Visual coming soon**

> **On Draw Steel 1.1, Draw Steel: Target Damage is required.** Squad Targeting is built on the per-target rows that module provides, and does nothing without it. See [Target Damage Integration](Target-Damage-Integration).
>
> On Draw Steel 1.2, leave Target Damage off. The extra free strikes show as **Free Strike** damage modifiers in each target's section of the chat message, and the system's own Minions field in the roll window is hidden while Group Actions is on. See [Target Sections](Target-Sections#squads).

## When It Runs

The picker appears when all of these are true:

- The acting token is a minion in a squad
- The ability is a **signature** ability
- **Group Actions** is enabled, along with the **Squad Tools** switch above it
- The Ability Automation master toggle is on, since the picker runs as part of an ability
- On Draw Steel 1.1, Draw Steel: Target Damage is active. On Draw Steel 1.2, it is not

The squad is read from the combat group, and each minion is checked against the ability's range on its own, so only the minions that can actually reach something take part.

## The Group Action Picker

The picker uses the shared [overlay](Target-Pickers), with a bar across the top naming the ability's distance, how many minions are taking part, and how much damage each extra minion adds to a target.

Every eligible minion wears a target icon. Click one to make it active, then click the enemy you want it to strike. A checkered line runs from the minion to its assigned target, so the whole plan is readable at a glance.

| Input | What it does |
|---|---|
| Click a minion icon | Make that minion active, ready to be given a target |
| Click a target | Assign the active minion to it |
| Right click | Deselect the active minion |
| Double click empty canvas | Fill in suggestions, without confirming |
| Enter | Confirm and roll |
| Escape | Cancel |

The status line tracks how many of the squad you have assigned. Two buttons sit in the bar alongside Confirm and Cancel:

- **Suggestions** assigns every minion automatically. Nothing is locked in, so you can still rearrange freely before confirming.
- **Unselect All** clears every assignment and starts over.

Squad members are never valid targets for their own squad's ability.

## Suggestions

Suggestions only ever assigns enemies. If nothing hostile is in range it assigns nobody, even when allies are standing right there, rather than pointing the squad at your own side.

It resolves in two passes. **Coverage** comes first: one minion is spread onto each reachable enemy, so nothing is left unattacked. Any minions left over are then piled onto targets according to **Auto-Assign Stamina Priority**:

| Setting | Where the extra minions go |
|---|---|
| Focus Healthy | Onto enemies with more stamina remaining |
| Finish Wounded | Onto enemies with less stamina remaining, to finish them off |
| Spread Evenly | Distributed as evenly as the numbers allow |

## Extra Free Strikes

The minion who used the ability makes the strike. Every other minion assigned to the same target adds free strike damage to that target.

That extra damage is added straight into the target's damage total, and appears in chat as [modifiers](Visible-Modifiers): a **Primary Attacker** modifier naming the minion who acted, and a **Free Strike** modifier for each additional minion. The damage button also carries a tooltip saying how much came from extra free strikes.

Hovering the Primary Attacker modifier draws a thick black and gold line to the minion it names.

On Draw Steel 1.2, each additional minion adds a **Free Strike** modifier, named after that minion, to the damage in the target's section. There is no Primary Attacker modifier there.

## Adjacent Enemy on Ranged Strikes

A squad attacking at range is really several minions in several places, so a single bane covering the whole squad is wrong. For ranged squad abilities, DSCT removes the system's blanket **Adjacent Enemy** bane and works it out per target instead.

For each target, the bane applies based on the **primary minion** attacking it, meaning the one among the assigned minions with the best net edges after edges and banes cancel out. If that minion has an enemy next to it, the bane lands on that target's roll only.

## Settings

| Setting | What It Does |
|---|---|
| Group Actions | Turns the whole system on |
| Auto-Assign Stamina Priority | Which enemies Suggestions piles overflow minions onto |
| Squad Targeting Icon | The icon shown on each minion during selection |

All three live in the **Squad Tools** window, in its Group Actions section, and turning the Squad Tools switch off turns them all off. The last two do nothing while Group Actions is off. Group Actions shows greyed out while **Ability Targeting** in Ability Automation is off.

## Related Pages

- [Squad Labels](Squad-Labels)
- [Squad Simultaneous Turns](Squad-Simultaneous-Turns)
- [Floating Squad HUD](Squad-HUD)
- [Target Damage Integration](Target-Damage-Integration)
- [Target Sections](Target-Sections)
- [Visible Modifiers](Visible-Modifiers)
- [Target Pickers](Target-Pickers)
- [Settings Reference](Settings-Reference)
