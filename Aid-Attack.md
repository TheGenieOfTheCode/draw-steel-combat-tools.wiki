# Aid Attack

Grants an ally edge on their next attack roll, then clears automatically when used.

## Using Aid Attack

Run the **Aid Attack** macro from the compendium, or call `game.modules.get('draw-steel-combat-tools').api.aidAttack()`.

Target the ally you want to assist before running the macro. The edge is applied as a named active effect on the target actor.

## Effect

The targeted ally has edge on their next attack roll. When the roll is made, the effect is automatically removed. It is also removed at the end of combat.

The edge appears as a named modifier in the roll dialog (requires the Alternative Ability Roll UI to be enabled).

## Settings

| Setting | What It Does |
|---|---|
| Enable Aid Attack | Toggle Aid Attack automation on/off |
| Aid Attack Effect Icon | Icon used for the Aid Attack active effect; change with the file picker |

## Notes

- Aid Attack automation requires the Ability Automation master toggle to be enabled.
- Only one Aid Attack effect can be active on an actor at a time per source.
