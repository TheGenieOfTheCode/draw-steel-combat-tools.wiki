# Effect Flags

DSCT reads a set of flags off ordinary Active Effect changes, so a feature that bends a rule is an effect you can see, edit and remove, rather than something hidden in the module.

## Putting one on something

Open an Active Effect and go to its changes. Each change row has a **toolbox button** (Combat Tools flags). Pick a flag from the list and it fills in the key, the change type and a starting value, and shows what the flag does and which values it accepts.

Every flag below sits in one of the list's groups. The type is the change type the toolbox picks: Add for amounts that stack, Override for switches and names.

Many of these arrive already attached to the abilities and features that use them, in the Enhanced Abilities and Enhanced Features compendiums. See [Enhanced Abilities](Enhanced-Abilities).

## Rolls

| Flag | Key | Type | What it does |
| --- | --- | --- | --- |
| **Extra Heroic Resource at turn start** | `flags.draw-steel-combat-tools.turnGainBonus` | Add | A hero gains this much more of their Heroic Resource at the start of their turn, on top of what their class gains. A notification says so. |
| **Edges on reactive tests** | `flags.draw-steel-combat-tools.reactiveTests.edges` | Add | Edges the bearer has on tests an ability calls for from its targets. |
| **Banes on reactive tests** | `flags.draw-steel-combat-tools.reactiveTests.banes` | Add | Banes the bearer takes on those tests. |

## Duration

| Flag | Key | Type | What it does |
| --- | --- | --- | --- |
| **Ends when used up** | `flags.draw-steel-combat-tools.consumeOn` | Override | The effect ends once the bearer makes the roll it was for. |
| **Until Source Is Dying** | `flags.draw-steel-combat-tools.sourceDying` | Override | The effect also expires when the creature it came from becomes dying. It is a toggle in the effect sheet's Duration tab, under Ending Effects. Marks always count, so their toggle shows on and locked. |

The value says which roll uses it up:

| Value | Ends the effect |
| --- | --- |
| `powerRoll` | after any power roll, tests included |
| `abilityRoll` | after a power roll for an ability |
| `strike` | after a power roll for a strike |
| `tempStamina` | when the bearer's temporary Stamina runs out or is replaced by a new grant |

This is the way to write "your next strike has an edge" or "until the temporary Stamina is gone". The flag is offered on Ability Modifier effects as well as ordinary ones.

## Bonds

Creatures whose effects name the same bond are bonded to each other. The other two bond flags only work among them.

| Flag | Key | Type | What it does |
| --- | --- | --- | --- |
| **Bonded with** | `flags.draw-steel-combat-tools.bond.group` | Override | Any name. Everyone with the same name is in the same bond. |
| **Use the bond's best recovery value** | `flags.draw-steel-combat-tools.bond.shareRecoveryValue` | Override | The bearer's recovery value is the highest of anyone in their bond, wherever a recovery value is used. |
| **Spend bond-mates' Recoveries** | `flags.draw-steel-combat-tools.bond.shareRecoveries` | Override | When the bearer spends a Recovery, they can spend one belonging to anyone in the bond instead, and are asked whose. |

Bonds work for heroes and retainers.

## Forced Movement

| Flag | Key | Type | What it does |
| --- | --- | --- | --- |
| **No damage from objects** | `flags.draw-steel-combat-tools.noObjectCollisionDamage` | Override | The bearer takes no damage when force moved into objects, walls or terrain. Hitting a creature still hurts. |
| **Moved farther by forced movement** | `flags.draw-steel-combat-tools.forcedMovementTaken` | Add | Every forced movement against the bearer goes this many squares farther, added before stability. The chat message for the move lists it. |

See [Push, Pull, and Slide](Push-Pull-Slide).

## Grabbing

| Flag | Key | Type | What it does |
| --- | --- | --- | --- |
| **Simultaneous grabs** | `flags.draw-steel-combat-tools.maxGrabs` | Override | How many creatures the bearer can keep grabbed at once. The highest of this, the ability's own count and known traits applies. |

See [Grab System](Grab-System).

## Line of Effect

These belong to CTLib, so their keys start with `flags.draw-steel-ctlib`.

| Flag | Key | Type | What it does |
| --- | --- | --- | --- |
| **Blocks Line of Effect for Enemies** | `flags.draw-steel-ctlib.loe.blocksForEnemies` | Add | Enemies cannot draw line of effect through this creature, so it shields whatever stands behind it. Allies see past it. |
| **Line of Effect Range** | `flags.draw-steel-ctlib.loe.rangeCap` | Override | The bearer has line of effect only within this many squares. |
| **Cover From This Creature Grants Immunity** | `flags.draw-steel-ctlib.loe.coverGrantsImmunity` | Add | An ally who takes cover behind this creature, and the creature itself, gain damage immunity equal to this creature's highest characteristic score for that hit. |
| **Grants Cover Behind It** | `flags.draw-steel-ctlib.loe.grantsCoverBehind` | Add | Creatures behind the bearer have cover. See [Cover and Concealment](Cover-and-Concealment#low-cover). |

## Recurring Damage

| Flag | Key | Type | What it does |
| --- | --- | --- | --- |
| **Recurring damage** of a type | `flags.draw-steel-combat-tools.recurring.<type>` | Add | The creature takes this much damage of that type at the start of each of their turns. |
| **Recurring damage ignores immunity** | `flags.draw-steel-combat-tools.recurringIgnoresImmunity` | Override | The effect's recurring damage ignores immunity to its type. |

See [Recurring Damage](Recurring-Damage).

## Stealth

Hiding, being found, searching, and the cover and concealment banes each have flags of their own. See [Stealth Effect Flags](Stealth-Effect-Flags).

## Flags you type by hand

Two flags are not in the toolbox. Type the key into the change row yourself.

| Key | Type | What it does |
| --- | --- | --- |
| `flags.draw-steel-combat-tools.extraDice` | Add | Extra dice on power rolls: a positive number adds that many dice dropping the lowest, a negative one dropping the highest. See [Visible Modifiers](Visible-Modifiers#extra-dice). |
| `flags.draw-steel-combat-tools.surgeTypes` | Override | Damage types a hero's surges can deal besides the ability's own, such as `fire` or `fire cold`. When you add a surge, the Add Modifier dialog then offers a **Damage Type**. See [Visible Modifiers](Visible-Modifiers#surges-of-another-type). |

## Related Pages

- [Stealth Effect Flags](Stealth-Effect-Flags)
- [Enhanced Abilities](Enhanced-Abilities)
- [Recurring Damage](Recurring-Damage)
- [Grab System](Grab-System)
- [Cover and Concealment](Cover-and-Concealment)
