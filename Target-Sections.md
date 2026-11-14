# Target Sections (Draw Steel 1.2)

On Draw Steel 1.2, every ability chat message has a section for each target, with the system's own apply buttons. Combat Tools works inside those sections, so [Draw Steel: Target Damage](Target-Damage-Integration) is not needed on 1.2. Leave it off there: while it is active, the menus and rows on this page do not appear.

> **Visual coming soon**

On Draw Steel 1.1, Target Damage still provides the per-target rows. See [Target Damage Integration](Target-Damage-Integration).

## What Each Section Gets

| Part | What it does |
|---|---|
| Three dots menu | Opens a modifier window for the power roll, each damage roll, the forced movement and each applied effect |
| Damage | Each modifier shows as its own term in the damage formula, with a tooltip |
| Forced Movement row | Shows the push, pull or slide with its modifiers, and moves this target |
| Applied Effect row | Shows the effect's potency and whether it applies to this target |
| Effect buttons | Grab, conditions, forced movement, teleports, heals and flat effects act on this section's target |
| Modified marker | A cog beside the target's picture when modifiers changed the result |

## The Three Dots Menu

The Director and the owner of the chat message see these entries in each section's three dots menu:

| Entry | What it opens |
|---|---|
| **Modify Power Roll** | The power roll window for this target |
| **Modify 7 Damage** | The damage window for that damage roll. It takes the place of the system's own Modify Damage Roll entry |
| **Modify Forced Movement** | The forced movement window for the ability's push, pull or slide |
| **Modify Slowed** | The window for that applied effect, one entry per effect |

Once a result has modifiers, its entry counts them, as in **Modify 7 Damage (2 modifiers)**. The system's own **Adjust Potency** entry stays where it is.

## The Modifier Windows

Every window works the same way. The top shows the result before and after your modifiers, and each modifier is a pill below it.

| Action | What it does |
|---|---|
| Click a pill | Switches it off, or back on |
| Right-click a pill | Removes it |
| **+** | Adds a modifier |
| **Apply** | Saves the changes to the chat message |
| **Cancel** | Closes the window and keeps nothing |

A damage modifier added by a trigger can be switched off but not removed.

### Power Roll

Add edges, banes, bonuses and tier changes for this target only. The modifiers the roll was made with are listed too, and clicking one switches it off. The tier is worked out again as soon as you apply, and the damage follows the new tier. A tier set by a modifier reads **(Automatic)** beside it.

Hover the power roll result to see every modifier on it.

### Damage

The same damage window as [Visible Modifiers](Visible-Modifiers): halve, double, bonus, penalty, surge and damage type. Surges are spent from the hero when you apply, and given back when you remove them.

In the section, each modifier becomes a term of its own in the damage formula, such as **7 + 2**. Hover a term to see what it is, where it came from, and the total before and after it. A damage type change shows the new type in front of the formula and changes the apply button's icon.

### Forced Movement

The ability's push, pull or slide becomes a **Forced Movement** row in each target's section. Its formula shows the movement and each modifier, such as **Push 2 + 1**, and hovering a term explains it. The button at the end shows the final distance and moves this target.

The **+** in the window opens the same Modify panel as the [Forced Movement panel](Overview): change the distance or the type, make it vertical, ignore stability, drop collision damage, reduce fall damage or set it to Auto.

### Applied Effects

The window for an applied effect shows its duration before and after. The **+** offers **Change the Duration**, **Save Bonus** and **Save Penalty**, and the recurring damage modifiers when the effect carries [recurring damage](Recurring-Damage). See [Effect Modifiers](Effect-Modifiers).

The modifiers are written into the effect when you press its apply button.

## The Applied Effect Row

Each effect the ability applies gets an **Applied Effect** row in the target's section, with the effect's apply button at its end.

The formula shows the potency and the verdict for this target, such as **M < 2 · Applies** or **M < 2 · Resisted**. An effect with no potency reads **No Potency**. The system's own potency line for that effect is left out, since the row already shows it.

Hover the formula or the button for the full detail:

- **Potency**: the potency, whether it applies, the target's score in that characteristic, and **Potency adjusted** when the potency was changed, by the system's **Adjust Potency** or by a trigger.
- **Duration**: when the effect ends, or **Until removed** when it has no end. A changed duration also shows what it was.
- **Effects**: each modifier from the effect's window, with its reason and where it came from.

## Modified Marker

When modifiers changed a result, a cog sits beside the target's picture. Hover it to list every modifier on that target, by section. Click it to open the three dots menu.

**Modified Marker on Results** (Ability Automation, Modifiers in Chat) turns it off. Everyone sets their own.

## Squads

With **Group Actions** on, each extra minion on a target adds its free strike as a **Free Strike** damage modifier in that target's section, named after the minion. The system's own Minions field in the roll window is hidden while Group Actions is on, so the free strikes are not counted twice. See [Squad Targeting](Squad-Targeting).

## Effect Buttons

Effect buttons in a target's section act on that section's target, not on whatever you have targeted: grabs, conditions, forced movement, teleports, heals, [Purifying Fire](Purifying-Fire), and tiered and [flat effects](Flat-Effects). A grab follows the section's tier, so a power roll changed in the window grabs at the new tier.

Flat effects that go to each target get buttons in every section. Flat effects for the user or for other creatures stay in the ability's own section.

## Flat Bonus Damage

A flat Damage effect that joins the rolled damage, as described on [Flat Effects](Flat-Effects#in-the-abilitys-text), is added as a damage modifier in each target's section. It shows in the formula like any other modifier and can be switched off in the damage window.

## Chain Targets

An ability with chain targets shows a **Pick Chain Target (1 of 2)** button under the ability. Each creature you pick gets its own target section, with the same power roll and the same modifiers as the others.

## Choices After the Roll

A [Choose](Choose) effect that is picked after the roll shows its options under the ability as **Choose one:** buttons. Once you pick, every section shows only the text and buttons of the chosen mode. A choice with its own Distance or Target rebuilds the target sections from the placed area, and a section already applied stays.

## The Roll Window

Draw Steel 1.2 applies some edges and banes itself. When it does, the [Alternative Ability Roll UI](Visible-Modifiers#in-the-roll-dialog) shows **Prone**, **High Ground** and **Adjacent Enemy** as named labels for the system's edge or bane, so nothing is counted twice.

## Melee or Ranged

An ability that can be melee or ranged opens in the mode its targets need: ranged when any target is beyond melee reach, otherwise melee. The system's switch in the roll window still lets you pick the other one, and switching rebuilds each target's edges and banes. Forced movement, the size rule and melee-only riders follow the mode the ability was used in.

Switching to melee while a target is out of reach whispers a reminder. A mode you picked by hand is kept when a held roll resumes against the same targets.

## Applying and Undo

Applying, undo and **Apply All Damage** come from [Draw Steel: CTLib](https://github.com/TheGenieOfTheCode/draw-steel-ctlib/wiki). It adds a small undo button beside each apply button, and lets players apply to creatures they do not own through the Director. See the CTLib wiki for details.

## Settings for Target Damage Only

These settings change Target Damage's panel, so they do nothing on Draw Steel 1.2: **Apply My Abilities Automatically**, **Potency Checks**, **Sort Targets Nearest First**, **Shorter Apply Buttons**, **Quick Forced Movement Button**, **Group Squads in Damage Panels** and **Open Squad Sections by Default**.

## For Module Developers

Other modules add modifiers to target sections through `api.resultModifiers` and `api.globalModifiers`. See [Module API](Module-API#result-modifiers-draw-steel-12).

## Related Pages

- [Target Damage Integration](Target-Damage-Integration)
- [Visible Modifiers](Visible-Modifiers)
- [Effect Modifiers](Effect-Modifiers)
- [Squad Targeting](Squad-Targeting)
- [Flat Effects](Flat-Effects)
- [Choose](Choose)
- [Module API](Module-API)
- [Settings Reference](Settings-Reference)
