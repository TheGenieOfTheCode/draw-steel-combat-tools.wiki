# Macro Reference

DSCT ships a macro compendium that covers all major features. Install macros via the **Install Macros** button at the bottom of any settings submenu, or call `game.modules.get('draw-steel-combat-tools').api.installMacros()`.

Macros are installed into a **Draw Steel: Combat Tools** folder in your macro directory, organized into subfolders by feature area.

---

## Forced Movement

| Macro | Description |
|---|---|
| **Forced Movement** | Opens the Forced Movement panel |
| **Convert Walls** | Converts selected Foundry wall segments into Wall Builder walls |

## Teleport

| Macro | Description |
|---|---|
| **Teleport** | Opens the Teleport picker |
| **Burst Teleport** | Teleports all tokens in a burst radius |
| **Direct Teleport** | Teleports a token to a targeted position without opening the picker |

## Conditions

| Macro | Description |
|---|---|
| **Damage & Conditions** | Opens the D&C panel |
| **Grab Panel** | Opens the Grab panel |
| **Apply Frightened** | Applies the Frightened condition to the targeted token |
| **Apply Taunted** | Applies the Taunted condition to the targeted token |

## Death Tracker

| Macro | Description |
|---|---|
| **Power Word: Kill** | Opens the PWK selection UI |
| **Raise Dead** | Opens the Raise Dead picker |
| **Revive All** | Revives every defeated token at once without opening a picker |

## Squad Labels

| Macro | Description |
|---|---|
| **Squad Labels** | Triggers an immediate re-label of all NPC squads |
| **Rename Squads** | Renames squads by their combat group assignment |

## Ability Automation

| Macro | Description |
|---|---|
| **Judgement** | Applies the Judged condition to the targeted token |
| **Mark** | Applies the Marked condition to targeted tokens |
| **Aid Attack** | Applies the Aid Attack edge to the targeted ally |
| **I'm No Threat** | Toggles the Harlequin Shadow's disguise |
| **Triggered Actions** | Opens the Triggered Actions panel |
| **Transform** | Opens the actor-grid transformation picker |
| **Abyssal Evolution** | Triggers Abyssal Evolution for a demon creature |

## Stealth

| Macro | Description |
|---|---|
| **Hide** | The Hide maneuver without a card. Asks the Director who was observing, then hides you from the rest |
| **Search** | The Search maneuver posted as its own chat message rather than as part of an ability card |
| **Concealing Area** | Places a region that conceals anything standing in it |

Both Hide and Search do the same thing the enhanced abilities do. Use the ability from your sheet when you want the card and the rules text, and the macro when you just want the result.

## Utilities

| Macro | Description |
|---|---|
| **Distribute Abilities** | Adds DSCT abilities to all actors in the world so automations can detect them |
| **Apply Fall** | Triggers a fall for the selected token |
| **Skill Tally** | Posts a whisper to the Director showing which skills the party has and which are uncovered |
| **Show Line of Effect** | Draws every line the module tests between the selected token and your targets, marking where each one is blocked |

---

## Show Line of Effect

Select the token doing the looking, target one or more tokens, then run the macro.

Every line the module tests is drawn: green reached its point, red hit something that blocked it, marked with an X where it was stopped and fading out beyond it. Each target is labelled with how many lines got through, and line of effect counts as clear if any single one did, so a mostly red target with one green line is still reachable.

Run it again, or move or retarget anything, to clear the overlay.

Which lines are drawn depends on the **True Line of Effect** setting, since the macro shows exactly what the module checks. See [Target Pickers](Target-Pickers#how-line-of-sight-is-judged).

---

## Distribute Abilities

Run this once after initial setup if your actors were created before the module was installed. It adds the relevant DSCT abilities (Judgement, Mark, Aid Attack, etc.) to every actor so the automations can detect them correctly.

---

## Notes

- All macros use the module API and can also be called from the browser console.
- Macros are safe to run multiple times; reinstalling does not create duplicates.
- The compendium can be reinstalled from settings if macros are accidentally deleted.
