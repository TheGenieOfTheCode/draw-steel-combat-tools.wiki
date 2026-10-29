# Judgement

Automates triggers for the Censor's [Judgment](https://steelcompendium.io/compendium/main/Rules/Abilities/Censor/1st-Level%20Features/Judgment/) ability. Only one creature can be Judged at a time; applying it to a new target automatically removes the previous Judged effect.

## Applying Judged

Apply the Judged condition via the [Damage & Conditions Panel](Damage-and-Conditions-Panel), or run the **Judgement** macro from the compendium. The Censor must be selected or set as the source token. DSCT checks that the source actor actually has the Judgement ability before applying.

> **Visual coming soon**

## Triggers

| Trigger | Wrath | What DSCT Does |
|---|---|---|
| Judged creature uses a main action | No | Posts a holy damage roll for 2x the Censor's Presence |
| Judged creature makes a power roll | 1 | Injects a named bane into the roll dialog |
| Judged creature uses a single-target potency ability within 10 squares | 1 | Posts a reminder; Director reduces potency manually |
| Censor deals melee damage to the Judged creature | 1 | Posts a reminder with an **Apply Taunted** button |
| Judged creature reaches 0 Stamina | No | Removes Judged; posts a reminder to re-apply to a new target |
| Adjacent Judged creature starts to shift | 1 | Not automated |

## Notes on Specific Triggers

**Main Action:** Fires every time the Judged creature uses a main action, as the ability intends. If the Censor has **Purifying Fire** and the Judged creature has an active fire weakness effect, a second fire damage message is posted alongside the holy one.

**Power Roll Bane:** A configurable countdown lock holds the roll until the Director decides whether to spend the wrath. The lock can be declined via a button in the chat message, which clears it without applying the bane.

**Apply Taunted:** Clicking the button checks that the Censor has at least 1 wrath, spends it, and applies Taunted until the end of the target's next turn.

**Shift Prevention:** DSCT has no hook for intercepting movement declarations, so this trigger must be handled entirely by hand.

## Settings

These sit in the **Class Features** window, under Censor. Open it from the Class Features button at the bottom of Ability Automation.

| Setting | What It Does |
|---|---|
| Judgement | Toggle all Judgement automation on/off |
| Judged Effect Icon | Icon used for the Judged active effect; change with the file picker |
| Seconds to Hold the Roll | Seconds the roll buttons wait after the bane appears, so the Censor can impose it or decline. 0 lets the roll go at once |

## Notes

- Judgement automation requires the Ability Automation master toggle to be enabled.
- The ability states you may only choose one wrath trigger per instance, even if multiple options fire simultaneously. DSCT does not enforce this; the Director is responsible for it.
- Re-applying Judgement to the same target resets all triggers.
