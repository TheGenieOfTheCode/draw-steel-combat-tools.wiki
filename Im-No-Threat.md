# I'm No Threat

Automates the Harlequin Shadow's I'm No Threat ability: disguise as a harmless animal to avoid attention.

## Using I'm No Threat

Run the **I'm No Threat** macro from the compendium, or call `game.modules.get('draw-steel-combat-tools').api.disguisePanel()`.

> **Visual coming soon**

## Disguise Options

**Pick an Animal**
Choose from the built-in list of harmless animals. The Harlequin Shadow's token appearance updates to the selected animal.

**Random**
Picks a random animal from the list automatically. Useful for quick use in the middle of a scene.

**Mimic Form**
Target another token before running the macro to copy that token's appearance exactly. Useful for blending into the scene.

## Insight Cost

The macro displays the Harlequin Shadow's current Insight total and the cost of the ability. Free uses (granted by victories) are tracked separately and spent first.

## Restoring Appearance

Toggle I'm No Threat off (run the macro again while in disguise) to restore the original token appearance. A notification is posted to chat when the disguise drops outside of combat.

## Settings

These sit in the **Class Features** window, under Shadow, along with the button that opens the animal list. Open it from the Class Features button in Ability Automation.

| Setting | What It Does |
|---|---|
| I'm No Threat | Toggle the automation on/off |
| I'm No Threat Effect Icon | Icon used for the I'm No Threat active effects; change with the file picker |

## Notes

- I'm No Threat automation requires the Ability Automation master toggle to be enabled.
- The macro is intended for the Harlequin Shadow player; Directors can run it for NPCs if needed.
