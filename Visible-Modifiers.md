# Visible Modifiers

Visible Modifiers is the system that shows every edge, bane, bonus, penalty, and multiplier by name, both in the roll dialog and in chat, so you can see exactly what went into a number and change your mind afterwards.

> **Visual coming soon**

An individual entry is called a **modifier**. It carries a name, an amount, and often a source token, and most of them can be clicked to switch off.

> **On Draw Steel 1.1, Draw Steel: Target Damage is needed for most of this.**
>
> On Draw Steel 1.1, the chat half of Visible Modifiers lives in [Draw Steel: Target Damage](Target-Damage-Integration). Without it, the roll dialog still lists modifiers by name, but nothing survives the roll: there are no modifiers under a result in chat, nothing to toggle after the fact, and no modifier editors.
>
> On Draw Steel 1.2, leave Target Damage off. Each target's section in the chat message has its own modifier windows, opened from its three dots menu. See [Target Sections](Target-Sections).

## Where Modifiers Appear

| Place | What you see | Requires |
|---|---|---|
| Roll dialog | Every edge and bane that applies to this roll, listed by name | Alternative Ability Roll UI |
| Under a power roll in chat | Each target's modifiers, with the tier updating as you toggle them | Power Roll Modifiers in Chat, plus Draw Steel: Target Damage on Draw Steel 1.1 |
| Under a damage button in chat | Halves, doubles, bonuses, surges, and damage type changes | Modifier Editors, plus Draw Steel: Target Damage on Draw Steel 1.1 |
| A target's section in chat | The same modifiers, in windows opened from the three dots menu | Draw Steel 1.2, see [Target Sections](Target-Sections) |

## In the Roll Dialog

The **Alternative Ability Roll UI** replaces the standard ability roll window. Instead of the simple edge and bane dropdowns, you get the individual reasons, so a roll at two banes tells you which two.

Modifiers are worked out per target, so a single roll against three enemies can show a different set for each one. DSCT finds these on its own:

| Modifier | Effect | Source |
|---|---|---|
| Weakened | Bane on power rolls | The roller's condition |
| Restrained | Bane on power rolls | The roller's condition |
| Prone | Bane on power rolls | The roller's condition |
| Grabbed | Bane on power rolls not targeting the source | The grabbing token |
| Frightened | Bane on power rolls targeting the source | The token you are frightened of |
| Taunted | 2 banes on power rolls that don't include the source | The taunting token |
| Adjacent Enemy | Bane on all ranged strikes | The adjacent token |
| Size (Grabber larger) | Bane on the Escape Grab maneuver, when whatever has hold of you is a larger size than you are | The grabbing token |
| Target Restrained | Edge on power rolls against the source | The target |
| Target Surprised | Edge on power rolls against the source | The target |
| Target Frightened | Edge on power rolls against the source | The target |
| Flanking | Edge on power rolls against the flanked target | The flanking ally |
| High Ground | Edge on power rolls against the target | Elevation difference |
| Judgement | Bane on power rolls imposed by the source | The Censor who judged |

Grabbed, Frightened, Taunted and Target Frightened are added by the system itself, so DSCT only names them: they still show as their own modifier, and clicking one off removes the edge or bane the system added.

Active Effects that write to `power.roll.edges` or `power.roll.banes` also appear, named after the effect, which is how [Aid Attack](Aid-Attack) and [Mark](Mark) show up.

Some of these are situational rules that the system does not apply automatically. They are presented rather than forced, so you can switch one off before rolling if it should not apply.

### Negating an Edge or Bane

The **+** button's form has a **Negate** switch for Edge, Bane, Double Edge and Double Bane. With it on, the modifier takes away instead of adding, as **−1 Bane** or **−2 Edges**. It sits on the row you add it to, so put it where the edge or bane is: the Global row for Weakened, a target's row for that target's Cover. A negated pill is coloured by what it does for you, and its tooltip says what it negates.

A trigger that negates a bane, such as Master of Arms, adds one of these for you.

### Extra Dice

The **+** button in the roll dialog also offers **+ Dice (Drop Lowest)** and **+ Dice (Drop Highest)**, for anything that has you roll three dice and keep two. With one of them on, the roll becomes 3d10 keeping the highest or lowest two, and a drop lowest and a drop highest cancel each other out.

An Active Effect can give it to you with the change key `flags.draw-steel-combat-tools.extraDice`, mode Add: a positive value adds that many dice dropping the lowest, a negative one dropping the highest. Ability Modifier effects that set `power.roll.dice.number` and `power.roll.dice.mode`, the keys Draw Steel 1.2 uses, are read the same way. Either shows up as a modifier named after the effect, as the enhanced [Blessing of Fate and Destiny](Enhanced-Abilities) does.

In chat every die is shown in the order it was rolled, with the dropped ones faded. Switching a dice modifier off removes the last die rolled and works the result out again.

## In Chat

With [Draw Steel: Target Damage](Target-Damage-Integration) active on Draw Steel 1.1, the modifiers travel with the roll into the chat message and appear under each target's result. On Draw Steel 1.2 they appear in each target's section instead, see [Target Sections](Target-Sections).

Click a modifier to switch it off. The tier is recalculated immediately and retroactively, so a bane you should not have taken can be removed after the fact without rerolling. Click it again to switch it back on. Modifiers that were already disabled in the roll dialog stay visible in chat as crossed out, so nothing silently disappears.

Damage modifiers get the same treatment under each damage button, colored by what they do, with a live total. Surges show as the amount they add.

### Base Roll

A **Base Roll** modifier replaces the dice of a rolled result, for anything that has a creature use another roll in place of the one they made. It reads as **Base Roll 4 + 7**, the dice and the total in the message change to match, and every other modifier still applies on top of it, so edges, banes, bonuses and tier changes still count. Switch it off to go back to the dice that were rolled.

Draw Steel: Triggers adds one when a triggered action supplies a replacement roll. Other modules can add one too, see below.

### Which Modifiers Travel

An ability that rolls damage and also has a [flat damage effect](Flat-Effects) produces two damage rows against the same target. Those are two separate instances of damage, and most modifiers stay in the one you added them to.

| Modifier | Scope |
|---|---|
| Bonus, penalty, damage type | The row you added it to, and nothing else |
| Surge | Rolled damage only, where the rules allow it to be spent |
| Half, Double | Every damage row of the ability against that target |

Halves and doubles travel because they usually come from something affecting the target rather than the strike, such as a resistance or a trigger halving what the target takes. Halving damage should halve all of it, so toggling one off in either row switches it off everywhere.

Rolled damage still shares modifiers between its own tiers, so a bonus survives a retroactive tier change.

## The Editors

With **Modifier Editors** on, the system's own edit roll and edit damage windows are replaced by compact editors in the same style. One setting covers both.

- The roll editor handles the power roll. Anything you add there becomes a removable modifier under the roll.
- The damage editor handles damage, including surge spending and damage type changes.

Both open from the cog on a row. The **Add Modifier** dialog inside them offers halve, double, bonus, penalty, surge, and damage type. Surge appears only where surges can legally be spent.

Picking Surge shows an **Amount**, in the same place bonus and penalty show their value. It only offers as many as the creature can still spend, counting both the three surge limit and any surges already added to that damage. Choosing more than one adds that many separate surge pills rather than one larger pill, exactly as if you had added a surge that many times, so you can toggle a single one back off without losing the rest.

With **Cog Opens Add Modifier Directly** on, the default, the cog jumps straight to the Add Modifier dialog, and holding **Shift** while clicking it opens the full editor. Turn it off to open the editor first every time.

Editors and chat toggles are available to any player while a Director is online, not just the Director.

## Sources and Lines

A modifier that came from a specific token remembers which one. Hovering the modifier highlights that token on the canvas and draws a line to it, so a table full of minions does not become a guessing game about who is flanking whom.

| Line | Meaning |
|---|---|
| Dashed line in your player color | The usual case, drawn between the modifier's source and the token it affects |
| Thick black and gold line | The Primary Attacker modifier on a squad strike |

Modifiers that describe something about the attacker, such as Flanking, Grabbed, Taunted, and Adjacent Enemy, draw from the ability's owner rather than from the target. When a modifier has two sources, such as a flanking pair inside a squad, the line is drawn between the two of them.

## Damage Multipliers

Half and double damage are modifiers like any other, which means the order they were added in normally matters. Two settings change that:

- **Damage Multiplier Override** makes halves and doubles always apply last, after every bonus, penalty, and surge, regardless of when they were added.
- **No Multiplier Stacking** makes a second Half (or a second Double) do nothing. It stays visible but renders dimmed, so you can see that it was there and that it did not count.

When multipliers are in play, the damage button's label picks up a short suffix noting them.

## Damage of Another Type

Some surges and triggers add damage of a different type from the ability's own, such as a fire surge on a cold strike. **Extra Damage of Another Type**, in the Damage Rules section of Ability Automation, decides how it lands. The rules don't settle this yet.

| Choice | What happens |
|---|---|
| **Its Own Hit** (default) | The extra damage is dealt as a separate hit of its own type, with that type's immunity and weakness. A typed surge gets a damage row of its own under the target. |
| **Converts the Damage** | The extra damage is added to the main damage, and the whole of it becomes the new type. |

Draw Steel: Triggers follows the same setting for damage its triggers add.

### Surges of another type

An effect can let a hero's surges deal other damage types. Give the effect the change `flags.draw-steel-combat-tools.surgeTypes` with the types as its value, such as `fire` or `fire cold`. The key is typed by hand, see [Effect Flags](Effect-Flags#flags-you-type-by-hand).

When that hero adds a surge in the damage editor, the Add Modifier dialog shows a **Damage Type** under the amount. Leave it on **The ability's damage** for an ordinary surge, or pick a type. The pill then reads, for example, **Fire Surge**, and lands as Extra Damage of Another Type says. A retainer's surges come from its mentor, so they use the mentor's types.

## Squad Strikes

When a minion squad attacks, the contribution of each minion shows up as damage modifiers: a **Primary Attacker** modifier naming the minion who acted, and a **Free Strike** modifier for each additional minion joining in. See [Squad Labels](Squad-Labels). On Draw Steel 1.2, each additional minion adds a **Free Strike** modifier in that target's section.

## For Module Developers

Other modules can contribute their own modifiers. The functions below work with Target Damage on Draw Steel 1.1. On Draw Steel 1.2, use `api.resultModifiers` and `api.globalModifiers`, see [Module API](Module-API#result-modifiers-draw-steel-12).

| Function | Description |
|---|---|
| `api.rollDialog.addPill(app, options)` | Add a modifier to the current roll dialog |
| `api.rollDialog.addResultPill(messageId, targetKey, pill)` | Add a modifier under one target's result on a message already in chat |
| `api.damagePills.registerProvider(fn)` | Register a function that returns extra damage modifiers for a message |

`addResultPill` takes Target Damage's key for the target, which is the token's UUID with every `.` turned into `__`. The pill is `{ kind, amount, reason, src }`, where `kind` is one of `edge`, `bane`, `bonus`, `tier`, `autoTier`, `tierFloor`, `tierCeiling`, or `base` for a Base Roll, whose `amount` is the new dice total and whose optional `dice` lists each die. The [Effect Modifiers](Effect-Modifiers) kinds such as `potency` work too, with an optional `effectId` to aim at one effect.

A provider is called with the chat message and returns a list of `{ opId, pill }` entries. Using `'*'` as the `opId` fans that modifier across every damage row in the message, which is the right shape for something that applies to the whole ability rather than to one target.

See [Module API](Module-API) for the full surface.

## Settings

| Setting | What It Does |
|---|---|
| Alternative Ability Roll UI | Replaces the ability roll window with the named modifier version |
| Power Roll Modifiers in Chat | Shows each target's power roll modifiers under their result |
| Modifier Editors | Replaces the edit roll and edit damage windows with the compact editors |
| Cog Opens Add Modifier Directly | Skips the editor window and opens Add Modifier straight away. On by default. Sits under Modifier Editors |
| Damage Multiplier Override | Half and double always apply after bonuses, penalties, and surges |
| No Multiplier Stacking | Duplicate halves or doubles have no effect and render dimmed |
| Extra Damage of Another Type | Extra damage of a different type is its own hit, or converts the main damage to that type |

## Notes

- Visible Modifiers requires the Ability Automation master toggle to be enabled.
- Flat damage rows get their own modifiers, kept separate from the rolled damage on the same ability. See [Flat Effects](Flat-Effects).

## Related Pages

- [Target Damage Integration](Target-Damage-Integration)
- [Target Sections](Target-Sections)
- [Effect Modifiers](Effect-Modifiers)
- [Potency Checks](Potency-Checks)
- [Flat Effects](Flat-Effects)
- [Aid Attack](Aid-Attack)
- [Mark](Mark)
- [Judgement](Judgement)
- [Effect Flags](Effect-Flags)
- [Module API](Module-API)
- [Settings Reference](Settings-Reference)
