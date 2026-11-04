# Effect Modifiers

Condition rows on a chat message get their own cog, so you can change how a condition lands on one target before you apply it: its potency, how long it lasts, its saving throw, and any recurring damage it carries.

> On Draw Steel 1.1, these rows are part of [Target Damage Integration](Target-Damage-Integration) and need Draw Steel: Target Damage. On Draw Steel 1.2, each applied effect has a **Modify** entry in its target section's three dots menu instead, offering the duration, saving throw and recurring damage modifiers below. Potency changes there come from the system's **Adjust Potency** and from triggers. See [Target Sections](Target-Sections#applied-effects).

## The cog

Every row that applies a condition or an effect has a cog at its end: the ability's own condition rows, Combat Tools' condition rows, and Applied Effect rows from [Flat Effects](Flat-Effects). The Director and the owner of the message can use it, and so can any player while a Director is online.

Clicking it opens a small window in the same style as the [Add Modifier](Visible-Modifiers) dialog. Pick a modifier, give it a reason, and it appears as a pill under that row, for that target only. Pills can be switched off or removed like any other modifier until the row is applied, and the cog locks once it is.

## What you can change

These appear only when the row has a potency:

| Modifier | What it does |
|---|---|
| Lower Potency, Raise Potency | Changes the potency by the amount you choose |
| Always Lands | The condition lands whatever the potency |
| Never Lands | The condition does not land whatever the potency |
| Resist With Another Characteristic | The target resists with the characteristic you pick instead |

Potency modifiers change the row's [Potency Checks](Potency-Checks) stamp straight away.

These appear on every row:

| Modifier | What it does |
|---|---|
| Change the Duration | Picks when the effect ends: any of the system's ends, or the end of the source's turn, or the start of the source's next turn |
| Save Bonus, Save Penalty | Adds to or takes from the saving throw that ends the effect |

These appear only when the effect carries [recurring damage](Recurring-Damage):

| Modifier | What it does |
|---|---|
| Recurring Up, Recurring Down | Changes the recurring damage by the amount you choose |
| Double Recurring, Halve Recurring | Doubles or halves the recurring damage, rounding down |
| Recurring Type | Changes its damage type |
| Ignore Immunity | Its recurring damage ignores immunity |

## When they take effect

Duration, saving throw and recurring damage modifiers are written into the effect when you apply the row. A save bonus on an effect with no saving throw gives it the usual one first. When recurring damage changes, the effect's name follows if it names the amount, so a "Recurring Cold 5" given +2, doubled and turned to fire becomes "Recurring Fire 14".

## From triggers

Draw Steel: Triggers adds these pills itself when a triggered action changes an ability's effects, such as one that lowers the potency of the effects of the damage that set it off. They show the trigger as their reason, and you can switch them off like your own.

## Related Pages

- [Potency Checks](Potency-Checks)
- [Recurring Damage](Recurring-Damage)
- [Visible Modifiers](Visible-Modifiers)
- [Target Damage Integration](Target-Damage-Integration)
- [Target Sections](Target-Sections)
