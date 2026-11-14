# Macro Reference

DSCT ships a macro compendium that covers all major features. Install macros via the **Install Macros** button in the Module group of the Combat Tools settings tab, or call `game.modules.get('draw-steel-combat-tools').api.installMacros()`.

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

Power Word: Kill, Raise Dead and Revive All now come with Death Tracker, in its own compendium. See its [Macro Reference](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki/Macro-Reference). Copies installed from Combat Tools before keep working while both modules are enabled.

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
| **Hide** | The Hide maneuver without a message. Asks the Director who was observing, then hides you from the rest |
| **Search** | The Search maneuver posted as its own chat message rather than as part of an ability message |
| **Concealing Area** | Places a region that conceals anything standing in it |

Both Hide and Search do the same thing the enhanced abilities do. Use the ability from your sheet when you want the message and the rules text, and the macro when you just want the result.

## Utilities

| Macro | Description |
|---|---|
| **Distribute Abilities** | Adds DSCT abilities to all actors in the world so automations can detect them |
| **Apply Fall** | Drops the selected or targeted token onto the surface below it and applies fall damage. A creature that can fly or hover stays aloft |
| **Skill Tally** | Posts a whisper to the Director showing which skills the party has and which are uncovered |
| **Show Line of Effect** | Draws every line the module tests between the selected token and your targets, marking where each one is blocked |
| **Peek** | Leans the selected token part way into an adjacent space so it can see past a corner, without giving up the square it stands in |

---

## Show Line of Effect

Select the token doing the looking, target one or more tokens, then run the macro.

Every line the module tests is drawn: green reached its point, red hit something that blocked it, marked with an X where it was stopped and fading out beyond it. Each target is labelled with how many lines got through, and line of effect counts as clear if any single one did, so a mostly red target with one green line is still reachable.

Run it again, or move or retarget anything, to clear the overlay.

Which lines are drawn depends on the **True Line of Effect** setting, since the macro shows exactly what the module checks. See [Target Pickers](Target-Pickers#how-line-of-sight-is-judged).

---

## Peek

Peek is a house rule, not something the book asks for. It exists because a creature pressed against a wall can often see round the corner in life, and cannot on a grid.

Select one token and run it. Every adjacent space that token could legally step into is offered: nothing occupying it, no wall in the way, and no cutting a corner past one, using the same corner cutting rule as forced movement. Pick a space and the token leans a fraction of a square that way and gains a **Peeking** effect.

The effect carries no rules of its own. It is a marker, and what leaning out of cover is worth is the Director's call. What it does change is geometry: the token is now slightly into the next square, so every line of effect question is asked from where it actually stands.

Run the macro again to settle back into the square it is still mostly standing in. Three other things end a peek on their own:

- moving the token to a different square, which leaves it where you put it
- ending its turn while peeking
- finishing the ability it was offered for, if the house rule offered it

**Offer to Peek Around Corners**, in the Line of Effect window under Peek, does that offering. With it on, a creature against a wall using a ranged ability or a strike is asked whether it wants to lean out first, but only when leaning out would reach something its own square cannot, and the prompt names what it would open up. **Peek Distance** and **Peek Duration** set how far and how slowly.

---

## Distribute Abilities

Run this once after initial setup if your actors were created before the module was installed. It adds the relevant DSCT abilities (Judgement, Mark, Aid Attack, etc.) to every actor so the automations can detect them correctly.

---

## Notes

- All macros use the module API and can also be called from the browser console.
- Macros are safe to run multiple times; reinstalling does not create duplicates.
- The compendium can be reinstalled from settings if macros are accidentally deleted.
