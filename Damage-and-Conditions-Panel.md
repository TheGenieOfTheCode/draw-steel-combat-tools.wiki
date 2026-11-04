# Damage & Conditions Panel

One panel for applying damage and status conditions to whatever you have targeted, with the source token tracked so directional conditions know who they came from.

> **Visual coming soon**

## Opening the Panel

Click the **Damage & Conditions** button in the Combat Toolbox, or run the D&C macro from the compendium. The **Grab** toolbar button opens the same panel with its Active Grabs section expanded, since grabs are managed from here too.

## Panel Layout

At the top sit the **source token** and the **target tokens**, with an arrow between them showing the direction the effect travels.

The source is whichever token you have selected. If you have none or several selected, **Pick Source** lets you choose one on the canvas and pins it. **Pick Targets** does the same for the receiving end, or you can target tokens normally.

Below that:

- **Distance** sets how far the effect is allowed to reach. If a target is further away than this, you are asked to confirm before it goes through, naming the target and the actual distance. Leave it blank for a default of 10.
- **Damage** takes an amount and a type, with **Ignore Immunity** for damage that bypasses resistances, and a **Strike** or **Area** mode toggle. Area damage caps what a squad minion can take at its own maximum stamina, so an area ability cannot overkill a squad.
- **Condition** is a single dropdown paired with a duration.

The Apply button describes what it is about to do, so you can read the whole action back before committing to it.

## Conditions

The condition dropdown is split into two groups. The lower group, **Requires Source**, holds conditions that need to remember who applied them.

| Condition | Notes |
|---|---|
| Bleeding | See [Bleeding](Bleeding) |
| Dazed | |
| Invisible | |
| Prone | |
| Restrained | |
| Sleep | |
| Slowed | |
| Surprised | |
| Weakened | |
| **Frightened** | Requires a source. See [Frightened](Frightened) |
| **Grabbed** | Requires a source. See [Grab System](Grab-System) |
| **Judged** | Requires a source. See [Judgement](Judgement) |
| **Marked** | Requires a source. See [Mark](Mark) |
| **Taunted** | Requires a source. See [Taunted](Taunted) |

Choosing one of the source conditions without a source token selected shows a note telling you so, rather than failing when you click Apply.

Judged and Marked also check that the source actor actually has the ability in question, and refuse if it does not.

## Durations

| Duration | Shown as |
|---|---|
| Save Ends | Save |
| End of Turn | EoT |
| Start of Turn | SoT |
| End of Round | EoR |
| Start of Round | SoR |
| End of Encounter | EoE |
| Start of Encounter | SoE |
| Respite | Rest |
| Unlimited | |

The short form appears on the Apply button and in the posted chat message, so a glance tells you how long the condition lasts.

## Post to Chat

The speech bubble next to Apply posts the damage and condition as a chat message instead of applying them, letting the affected players click the buttons themselves.

It carries a real damage roll and a clickable condition button in the same message. Area damage posted this way keeps its area behavior when applied from chat, including the squad minion cap.

## Active Grabs

The bottom section lists every grab currently active in the scene, with controls to reposition or end each one. See [Grab System](Grab-System).

## How to Use

1. Open the panel.
2. Select the source token, or pin one with Pick Source.
3. Target the tokens that should receive the effect.
4. Fill in damage, a condition, or both.
5. Click Apply, or post it to chat.

Damage and conditions are independent. You can apply one, the other, or both in a single click.

## Settings

| Setting | What It Does |
|---|---|
| Enable Conditions System | Master toggle for the panel and all condition automation |
| Show D&C Button | Shows or hides the toolbar button |
| Damage Buttons Follow Your Target | Damage buttons on ability messages apply to targeted tokens instead of selected ones |
| Effect Buttons Follow Your Target | The same for applied effect buttons |
| Area Damage Automation | Labels area damage buttons and caps area damage to squad minions |

## Related Pages

- [Grab System](Grab-System)
- [Frightened](Frightened)
- [Taunted](Taunted)
- [Bleeding](Bleeding)
- [Target Pickers](Target-Pickers)
- [Target Damage Integration (Draw Steel 1.1)](Target-Damage-Integration)
- [Target Sections (Draw Steel 1.2)](Target-Sections)
- [Settings Reference](Settings-Reference)
