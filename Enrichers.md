# Enrichers

Enrichers are the bracketed commands that turn text into clickable links, like `[[/damage 2d6 fire]]`. DSCT adds its own for forced movement, teleporting, ending effects, granting actions, placing flat effects and listing Choose options, and works with the system's damage, heal, gain and apply enrichers.

They work in ability text, journal entries and chat messages. In a chat message, [Advanced Enrichers](Advanced-Enrichers) give every one of them its own targets, modifiers and undo. This page covers what each enricher takes, and how it behaves without them.

Every enricher takes a custom label in braces after the brackets, like `[[/push 2]]{Shove}`. Characteristics such as `@R` and `@M` resolve inside formulas.

## Push, Pull and Slide

```
[[/push <distance> <options>]]
[[/pull <distance> <options>]]
[[/slide <distance> <options>]]
```

| Option | What it does |
|---|---|
| `N` or a formula | Squares moved, like `2` or `@M` |
| `vertical` | Can move the creature up or down |
| `ignorestability` | Ignores stability |
| `nocollision` | No collision damage for anyone |
| `nomovercollision` | The moved creature takes no collision damage |
| `noobstaclecollision` | What it hits takes no collision damage |
| `safely` | Moves the creature only where it comes to no harm. See [Safely](Push-Pull-Slide#safely) |
| `fast` | Picks the path automatically |
| `fall=N` | Reduces the fall at the end by this many squares |

The link reads "Push 2", or "Vertical Push 2" with `vertical`, and its tooltip spells out each option.

In a journal, or with Advanced Enrichers off, clicking it moves your targeted tokens, or your one selected token when nothing is targeted. In a chat message they move away from the creature that used the ability; in a journal, away from your selected token. See [Push, Pull, and Slide](Push-Pull-Slide#who-does-the-moving).

```
[[/push 3]]
[[/slide @R ignorestability]]
[[/pull 2 vertical]]{Reel In}
```

## Teleport

```
[[/teleport <distance> <options>]]
[[/teleswap <distance> <options>]]
```

| Option | What it does |
|---|---|
| `N` or a formula | Distance in squares |
| `swap` or `mode=swap` | Swaps places with another creature. `[[/teleswap]]` does the same |
| `adjacent` or `mode=adjacent` | Teleports to a square next to another creature |
| `source=` | The token that teleports, by token ID or UUID |
| `true` or `false` | Turns the fade out and in on or off |
| `#rrggbb` | Color of the fade |
| A second plain number | How long the fade takes, in milliseconds |

The link reads "Teleport 5", "Teleswap 5" or "Teleport 5 Adjacent".

In a journal, or with Advanced Enrichers off, clicking it teleports your selected token, or the `source=` token. Swap and adjacent use your targeted token as the other end, and open a picker unless exactly one is targeted. Shift-click a plain teleport to move your targeted token instead of your selected one. See [Teleport](Teleport).

```
[[/teleport 5]]
[[/teleswap @P+3]]
[[/teleport 3 adjacent]]{Blink Behind}
[[/teleport 7 #ff4400 1200]]
```

## Cleanse

```
[[/cleanse <what>]]
```

| Word | Ends |
|---|---|
| (nothing) | One effect that a saving throw or the end of the creature's turn would end |
| `save` | An effect that ends on a saving throw |
| `turn` or `eot` | An effect that ends at the end of the creature's turn |
| A condition, like `bleeding` or `dazed` | That condition |
| An ability keyword, like `magic` or `psionic` | An effect imposed by an ability with that keyword |
| `all` | Every match at once, instead of one |

Conditions, `save` and `turn` widen the match, so `[[/cleanse dazed slowed]]` ends either. A keyword narrows the rest: `[[/cleanse save magic]]` ends a save ends effect imposed by a Magic ability, and `[[/cleanse magic psionic]]` on its own ends any effect imposed by a Magic or Psionic ability.

When more than one effect matches and `all` is not set, a window asks which to end. The link reads "Cleanse", "End Bleeding", "End All Bleeding" or "End Condition".

In a journal, or with Advanced Enrichers off, clicking it cleanses your selected tokens.

## Flat

```
[[/flat <name>]]
```

Places one of the ability's own [flat effects](Flat-Effects) at that point in its text, by the effect's name, its Button Label, or its ID. It only works inside the ability that carries the effect. Options from [Advanced Enrichers](Advanced-Enrichers#options), like `targets=` or `short=`, can follow the name.

With Advanced Enrichers off, it shows as plain text.

## Grant

```
[[/grant <what>]]
[[/grant <what> target]]
```

Hands out an action to use now without spending one. See [Grant Action](Grant-Action) for every word it takes.

```
[[/grant freestrike]]
[[/grant freestrike ranged target]]
[[/grant maneuver]]
[[/grant keyword=magic category=signature]]
```

## Choose

```
[[/choose]]
[[/choose <name>]]
```

Lists the options of the ability's [Choose](Choose) effect at that point in its text, one line each. With a name, it lists that Choose effect when the ability has more than one. It only works inside the ability that carries it.

## System Enrichers

The Draw Steel system writes `[[/damage]]`, `[[/heal]]`, `[[/gain]]` and `[[/apply]]` into ability text. DSCT does not add these, but [Advanced Enrichers](Advanced-Enrichers) gives each one targets, modifiers and undo in chat messages.

With Advanced Enrichers on, an untyped damage enricher reads "2 Damage" rather than "2", and a gain of one surge or victory uses the singular.

With **Shift-Click Applies to Targets** on, Shift-clicking an apply enricher anywhere applies it to your targets instead of your selected tokens, even creatures you don't own, and fills in the caster's values.

With Advanced Enrichers off, **Replace Apply Enrichers in Ability Text** (off by default) turns the system's apply buttons in ability chat messages into plain text, and DSCT adds its own apply buttons in their place. Those buttons know which token they belong to, respect the DSCT condition automation, and gain an undo. With both off, the system enrichers are left alone.

The [Damage & Conditions panel](Damage-and-Conditions-Panel) also writes an `[[/apply]]` enricher into the message it posts to chat, so the condition can be applied by whoever it lands on.

## Related Pages

- [Advanced Enrichers](Advanced-Enrichers)
- [Flat Effects](Flat-Effects)
- [Grant Action](Grant-Action)
- [Choose](Choose)
- [Teleport](Teleport)
- [Push, Pull, and Slide](Push-Pull-Slide)
