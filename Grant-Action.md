# Grant Action

Some abilities hand out an action: "you can make a free strike", "the target can use a maneuver". Grant Action does that from a chat message. One click and the creature uses the action now, without spending one of its own.

It comes as a [flat effect](Flat-Effects) on an ability and as the `[[/grant]]` enricher in any text.

> **Visual coming soon**

## The Flat Effect

Add a **Grant Action** special effect to the ability, as with any [flat effect](Flat-Effects#adding-a-flat-effect-to-an-ability).

| Field | What it does |
|---|---|
| Grants | A free strike, a maneuver, a main action, a signature ability, a heroic ability, a named ability, or abilities matching a filter |
| Ability | For a named ability: its name or identifier, like Stand Up or `stand-up` |
| Filter | For a filter: the words from the table below, like `keyword=melee category=signature` |
| Goes To | The User, or Each Target |
| Preview Text, Button Label | As on every flat effect |

The effect shows as a `[[/grant]]` enricher in the ability's text, so it needs [Advanced Enrichers](Advanced-Enrichers) on. With **Apply My Abilities Automatically** on, it is used along with the rest of the chat message's effects.

## The Enricher

```
[[/grant <what>]]
[[/grant <what> target]]
```

Without `target`, the creature that used the ability gets the action. With `target`, each targeted creature does.

| Word | Grants |
|---|---|
| `freestrike` | A free strike. Add `melee` or `ranged` to pick which |
| `maneuver` | A maneuver |
| `main` | A main action |
| `signature` | A signature ability |
| `heroic` | A heroic ability |
| An ability's identifier, like `stand-up` | That ability |
| `type=` | Abilities of these types, separated by commas, like `type=main,maneuver` |
| `category=` | Abilities of this category, like `category=signature` |
| `keyword=` | Abilities with this keyword, like `keyword=magic` |
| `tag=` | Abilities with this tag |

Filter words combine, so `keyword=melee category=signature` means a melee signature ability.

The link reads "Use a Free Strike", "Use a Ranged Free Strike", or "Targets use a Maneuver" with `target`.

```
[[/grant freestrike]]
[[/grant freestrike ranged]]
[[/grant maneuver target]]
[[/grant hide]]
[[/grant keyword=magic category=signature]]{Cast Again}
```

## Using It

In a chat message with [Advanced Enrichers](Advanced-Enrichers) on, the enricher shows the faces of whoever gets the action. Click the enricher for all of them, or a face for one.

Elsewhere, `target` gives the action to your targeted tokens, and without it the action goes to the chat message's speaker, your selected token, or your character, in that order.

The creature then uses the ability as it normally would, roll and all:

- When a player owns the creature and is online, the ability opens on their screen. Otherwise it opens for the Director.
- When more than one ability fits, a window asks which one to use.
- When nothing fits, a warning says so and nothing happens.
- The use is not counted as one of the creature's actions for the turn.

A free strike uses the creature's own free strike. With [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki) installed, it goes through that module's free strike. `[[/grant hide]]` on a creature without a Hide ability runs the module's [Hide](Hiding-and-Searching) instead.

## Related Pages

- [Flat Effects](Flat-Effects)
- [Advanced Enrichers](Advanced-Enrichers)
- [Enrichers](Enrichers)
- [Enhanced Abilities](Enhanced-Abilities)
