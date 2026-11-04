# Advanced Enrichers

With **Advanced Enrichers** on, the enrichers in a chat message carry their own targets and apply straight from the text. A line like "each target takes 5 fire damage" shows the targets' faces beside the damage, and a click deals it.

> **Visual coming soon**

They cover damage, healing, resource gains, applied effects and conditions, push, pull and slide, teleport, cleanse, and [Grant Action](Grant-Action), whether the enricher was written into the ability's text or comes from a [flat effect](Flat-Effects). They work in chat messages only. In a journal or on a sheet an enricher behaves as described on the [Enrichers](Enrichers) page.

## Faces

Each enricher lists the creatures it affects as small portraits beside it.

The faces start as the chat message's targets. When the sentence before the enricher talks about you ("you gain 2 surges", "you regain Stamina") and names no one else, the face is the creature that used the ability instead. Resource gains go to the user unless the sentence names targets or other creatures, and push, pull and slide move the user only when the sentence says "yourself". A swap or adjacent teleport whose face is the user takes the chat message's target as its other end, or asks you to pick one.

| Action | What it does |
|---|---|
| Click the enricher | Applies it to every face that hasn't had it yet |
| Click a face | Applies it to that creature alone |
| Click an applied face | Undoes it for that creature |
| Shift-click the enricher | Replaces the faces with your current targets and applies to them |
| Crosshair button | Picks new targets for this enricher alone |
| Cog button | Opens the modifiers for each target |

The crosshair uses the ability's own target picker when [Ability Targeting](Target-Pickers) is on, then your current targets, then a plain picker. An enricher with no targets at all opens the picker when clicked.

Only the Director and the chat message's author can use these controls.

A face fades when the effect can't reach that creature: a minion in a squad for healing, a creature that resisted the potency, a non-hero for a resource, or a creature without the condition a forced movement asks for. Its tooltip says why.

Once every face has been applied, the enricher's text is struck through.

## Rolling

An enricher with dice rolls once, when the chat message posts, so everyone sees the same result before anyone clicks. The roll is made by the message's author, or by the Director when the author is offline.

Two kinds wait for the click instead: an enricher with a scaling value asks for it then, and one that reads `@dealt` waits so it counts the damage dealt so far.

When targets get different results, the enricher splits into one group per result, each with its own faces and number, like "4 / 6 damage". Clicking a number applies that group. Weakness and immunity split damage this way, and so do modifiers added to one target.

**Post Roll Messages** also posts the system's separate roll chat message for damage and healing. Off, the roll lives only on the original message.

## Tooltips

Hovering the enricher lists every target with its number, the modifiers on it, and whether it has been applied. When the number came from a formula, the tooltip shows the dice rolled and names each part, like `3 [Characteristic] + 2 [Level]`.

Hovering a face shows that target's own result step by step: the base amount, each modifier and where it came from, weakness, immunity, stability, and their current Stamina for damage and healing.

## Modifiers

The cog opens a window with one tab per target. What it offers depends on the enricher.

| Enricher | Modifiers |
|---|---|
| Damage | The damage modifier editor from [Visible Modifiers](Visible-Modifiers): bonuses, penalties, halving, doubling and damage type changes |
| Healing | Increase, Decrease, Double, Halve |
| Resource gain | Increase, Decrease, Double, Halve |
| Effect or condition | Potency, duration, saving throw and recurring damage changes, as in [Effect Modifiers](Effect-Modifiers) |
| Push, pull, slide | The Modify Forced Movement panel: distance, movement kind, vertical and the rest |
| Teleport | Increase, Decrease, Mode, and Who Moves for a flat Teleport |
| Cleanse | Also End a condition, Keep a condition, End Every Match |

Modifiers belong to the enricher alone. A bonus added to the ability's rolled damage does not reach a damage enricher, and one added here does not reach the roll.

## Undo and defeated creatures

Clicking an applied face undoes exactly what was done to that creature: the damage or healing, the effect created, the resource gained, or the movement. Forced movement and teleports undo through their own chat message, which has to still be in the chat log.

A creature defeated by an enricher's damage shows a skull on its face. With [Draw Steel: Death Tracker](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki) enabled, clicking it undoes the damage and revives the creature, and its tooltip names who comes back. Only the Director can undo damage that defeated a creature.

A repeatable heal or cleanse never gets struck through. Clicking the enricher uses it again on every face, and clicking an applied face undoes that creature's last use.

## Spending

An enricher with a cost charges the user's Heroic Resource, or Malice for a monster, the first time it is applied. The cost is paid once for the enricher, not per target, and is refunded when every target has been undone. An enricher with a cost never applies on its own.

An enricher marked `unless=spent` is struck through and does nothing when the ability was used with its Spend, for text like "if you spend 2 Focus, the target is instead pushed 4 squares".

## Applying automatically

With **Apply My Abilities Automatically** on, these enrichers fire along with the rest of the chat message's effects: conditions written into an ability's text, enrichers from a flat effect, and enrichers an [Enhanced](Enhanced-Abilities) entry set up to apply. Damage enrichers go first, then the Target Damage panel's rows, then the other enrichers.

Other enrichers typed into an ability's text by hand wait for a click. So does anything with a cost, a teleport, a cleanse that doesn't end every match, and a push or pull that isn't set to Auto. **Auto Path My Forced Movement** sets your own pushes and pulls to Auto. On an ability that targets only you, an enricher whose sentence names other creatures waits too.

When the enrichers cover everything a chat message does, its Target Damage panel hides. The panel's own apply rows give way to apply enrichers in the same message.

Applying automatically runs on Target Damage's panel, so it needs Draw Steel 1.1 with Target Damage active. On Draw Steel 1.2, advanced enrichers still find the targets of the chat message and apply from the text when clicked. See [Target Sections](Target-Sections).

## Options

These go inside any enricher's brackets, after the formula, and work on damage, heal, gain, apply, push, pull, slide, teleport and cleanse.

| Option | Example | What it does |
|---|---|---|
| `targets=` | `targets=@owner` | Fixed faces. Token or actor IDs or UUIDs, separated by commas, or `@owner` (the user), `@targets` (the message's targets) or `@source` |
| `source=` | `source=Scene.x.Token.y` | Who acts: whose characteristics the formula reads, whom forced movement pushes away from, whom a swap trades places with, who pays a cost. The tooltip says "Acts for" them |
| `distance=` | `distance=2` | Faces become every creature within this many squares |
| `targetType=` | `targetType=enemy` | Limits those creatures to a system target type, such as `enemy`, `ally` or `creature` |
| `count=` | `count=1` | The user picks this many of them instead |
| `from=` | `from=target` | Where `distance=` counts from: `self`, `target` or `area` |
| `short=` | `short=2+` | The text shown in place of the number with Super Compact Enrichers |
| `unless=spent` | | Struck through when the ability's Spend was paid |
| `spend=` | `spend=2` | Costs this much Heroic Resource or Malice |
| `recipient=` | `recipient=self` | `self` for the user, `target` for the message's targets |
| `repeatable=true` | | Can be used again on the same creature |

On push, pull, slide and teleport, write the squares moved as the first number, since `distance=` there also sets the reach above.

```
[[/damage 2 fire distance=1 from=target targetType=enemy]]
[[/heal 5 targets=@owner]]
[[/apply slowed count=2 distance=5 targetType=enemy]]
```

The first deals 2 fire damage to each enemy adjacent to the target, the second heals the user whatever the sentence says, and the third lets the user pick two enemies within 5 squares.

A few options belong to one kind:

| Option | On | What it does |
|---|---|---|
| `potency=M:average` | apply | The characteristic and strength of a potency check, judged per target |
| `value=self` or `value=target` | heal | Heals by the user's or the target's recovery value |
| `recovery=self`, `target` or `ally` | heal | Someone spends a Recovery for it. `ally` asks an ally within `allyRange=` squares (10 by default) |
| `tempStack=true` | heal | Temporary Stamina from the same ability adds up instead of replacing |
| `origin=area` | push, pull, slide | Moves away from the center of the ability's area |
| `requires=` | push, pull, slide | Only moves targets with this condition, like `requires=frightened` |

## Formulas

Characteristics written as `@R`, `@M` and so on read the creature's scores. With no creature to read, as in the item sidebar, the enricher shows `R` instead of `@R`, and `2*@R` reads `2 × R`.

`@spend` in a chat message reads the Heroic Resource or Malice spent on the ability's Spend, beyond its cost.

## Settings

All three are in **Ability Automation Settings**, under **Enrichers**.

| Setting | Default | What it does |
|---|---|---|
| Advanced Enrichers | On | Everything on this page |
| Post Roll Messages | Off | Also posts the system's roll chat message when a damage or healing enricher rolls |
| Super Compact Enrichers | Off | Shows enrichers as an icon and a number, like an arrow and 2 for Push 2. The tooltip keeps every detail. Each player sets this for themselves |

## Related Pages

- [Enrichers](Enrichers)
- [Flat Effects](Flat-Effects)
- [Grant Action](Grant-Action)
- [Visible Modifiers](Visible-Modifiers)
- [Module API](Module-API)
