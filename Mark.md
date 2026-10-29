# Mark

Automates the Tactician's Mark ability: grants edges on strikes against marked targets and posts reminders when marked creatures fall.

## Applying Marked

Apply the Marked condition via the [Damage & Conditions Panel](Damage-and-Conditions-Panel), or use the **Mark** macro from the compendium. The source must be the Tactician.

DSCT validates that the source actor has the Mark ability before applying. If the source actor has the **Anticipation** ability, up to two targets may be marked simultaneously.

## Effect

While a target is Marked:

- Allies of the Tactician gain edge on power rolls targeting the marked creature.
- The edge is injected automatically into the roll dialog as a named modifier.

When a marked creature is defeated, a reminder chat message is posted noting that the Mark has been cleared.

## Replacement Rule

Marking a new target clears the old Mark from the same Tactician. DSCT handles this automatically without requiring a manual removal step.

## Removal

Marked is removed when:

- A new target is marked by the same source.
- The marked creature is defeated.
- The duration expires.
- The Director removes it manually.

## Settings

These sit in the **Class Features** window, under Tactician. Open it from the Class Features button in Ability Automation.

| Setting | What It Does |
|---|---|
| Mark | Toggle Mark automation on/off |
| Marked Effect Icon | Icon used for the Mark active effect; change with the file picker |

## Notes

- Mark automation requires the Ability Automation master toggle to be enabled.
- The edge injection into the roll dialog requires the Alternative Ability Roll UI setting to be enabled.
