# Mark

Automates the Tactician's Mark ability: grants edges on strikes against marked targets and posts reminders when marked creatures fall.

## Applying Marked

Apply the Marked condition via the [Damage & Conditions Panel](Damage-and-Conditions-Panel), or use the **Mark** macro from the compendium. The source must be the Tactician.

DSCT validates that the source actor has the Mark ability before applying. If the source actor has the **Anticipation** ability, up to two targets may be marked simultaneously.

## Effect

While a target is Marked:

- The Tactician and their allies gain an edge on power rolls targeting the marked creature.
- The edge is injected automatically into the roll dialog as a named modifier.
- The edge needs the Tactician's line of effect, to the marked creature and to the ally rolling, as the rules say. Without it, the Mark pill starts switched off and its tooltip says why, such as "has no line of effect to the target". Click the pill to give the edge anyway.

When a marked creature is reduced to 0 Stamina, the Tactician can mark a new target. With [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki) active, this comes up as **On to the Next** on the Trigger Stack, and its chat message has the **Apply Mark** button. Without Triggers, a reminder chat message with the same button is posted instead.

## Replacement Rule

Marking a new target clears the old Mark from the same Tactician. DSCT handles this automatically without requiring a manual removal step.

## Removal

Marked is removed when:

- A new target is marked by the same source.
- The marked creature is defeated.
- The Tactician becomes dying. The mark expires and stops counting, and the system clears it when combat ends. The effect sheet shows this as **Until Source Is Dying**, switched on and locked, see [Effect Flags](Effect-Flags#duration).
- The duration expires.
- The Director removes it manually.

## The Enhanced Mark

The enhanced Mark in the [Enhanced Abilities](Enhanced-Abilities) compendium keeps its chat message short. It shows the mark and its edge, then links **On to the Next** and **Seize the Opening**, the two triggers [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki) builds from it, instead of the full rules text.

Seize the Opening asks which benefit you spend the focus on. Once you pick, its chat message shows only that benefit's text and button: extra damage, spending a Recovery, shifting, or taunting.

With the Mastermind's **Anticipation**, the enhanced Anticipation turns Mark into its two target version in place, with a link to Anticipation in its text. Remove Anticipation and the normal Mark comes back.

## Settings

These sit in the **Class Features** window, under Tactician. Open it from the Class Features button in Ability Automation.

| Setting | What It Does |
|---|---|
| Mark | Toggle Mark automation on/off |
| Marked Effect Icon | Icon used for the Mark active effect; change with the file picker |

## Notes

- Mark automation requires the Ability Automation master toggle to be enabled.
- The edge injection into the roll dialog requires the Alternative Ability Roll UI setting to be enabled.
