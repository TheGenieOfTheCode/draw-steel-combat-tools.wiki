# Target Damage Integration

[Draw Steel: Target Damage](https://github.com/OmerCora/draw-steel-target-damage) (DSTD) replaces the system's damage buttons with a per-target panel, one collapsible box per target. When it is active, DSCT stops running its own damage automation and moves every button it would have added into those boxes instead.

> **Visual coming soon**

This is the single most impactful module to pair with DSCT. Several DSCT features exist only in this combination, including the whole chat half of [Visible Modifiers](Visible-Modifiers) and the per-target presentation of [Flat Effects](Flat-Effects).

## What Changes

Without DSTD, DSCT adds its buttons to the bottom of the ability message, and they act on whatever you have targeted or selected. With DSTD, each target gets its own box, and every button inside it already knows which token it belongs to. Nothing is aimed by hand.

DSCT also steps back where DSTD is the better authority. Damage application, undo, and the per-target bookkeeping are DSTD's job, and DSCT hooks into the result rather than competing with it.

Who may undo is therefore DSTD's **Apply Damage/Status Condition Permission**, not a DSCT setting. The one exception is undoing damage that killed something: reviving needs Director authority, so DSCT holds those rows back unless **Players Can Undo Deaths via Target Damage** is on. Damage that killed nothing is never held back.

## Per-Target Rows

Each target box gets whichever of these apply to that target:

| Row | What it does |
|---|---|
| Forced movement | Apply, undo, and modify the ability's push, pull, or slide for this target |
| Grab | Runs the grab against this target, honoring the size check unless you hold Shift |
| Frightened / Taunted | Applies the condition with this ability's source and end condition |
| Purifying Fire | Appears only when the target has a fire weakness, showing the bonus damage |
| Mark | Applies Marked to this target |
| Judgement | Applies Judged to this target |
| Enricher effects | Any condition an enricher in the ability text applies, with its own undo |
| Flat effects | One row per flat effect: damage, forced movement, applied effect, heal, cleanse |

Rows report what they did. A grab button that has fired reads **Applied: Grabbed**, and applied effect rows name the effect they landed.

## Apply All and Undo All

When a message has more than one target, DSCT adds an **Apply All** row above the target list, with an undo button beside it.

Apply All walks the targets one at a time with a short pause between them, rather than firing everything at once. That ordering matters: it keeps death tracking, squad stamina, and minion assignment from tripping over each other when one strike kills several things.

## Forced Movement

Forced movement gets a full row per target with apply, undo, and modify. The modify button opens the [forced movement panel](Overview) preloaded with this ability's movement, so you can change the distance, switch push to slide, or add properties before applying it to that one target.

Rows show stability in their label when it applies, and lock themselves while a movement is executing or has already been applied.

With several targets the boxes get crowded, so **Quick Forced Movement Button** adds a condensed forced movement button to the collapsed target header, next to the damage button. The damage button shortens to an icon and a number to make room, letting you resolve a multi-target push without expanding anything.

## Flat Effects

Flat effects become full per-target rows with apply, undo, and edit controls, matching the system's own damage rows. A summary line appears under the targeting header describing what the ability is about to do.

A flat damage row behaves like a damage row, with its own editor and its own modifiers, tracked separately from the ability rolled damage. Bonuses, penalties, and type changes stay in the row you added them to, halves and doubles apply to every row, and surges are not offered at all, since the rules spend them on rolled damage.

An ability whose only content is flat effects never rolls, so DSTD would not normally build a panel for it. DSCT seeds the target state itself when such a message is created, and builds the panel, so a pure flat effect ability still gets per-target rows.

## Modifiers

Everything described on the [Visible Modifiers](Visible-Modifiers) page rides on this integration: power roll modifiers under each target's result, damage modifiers under each damage button, the modifier editors, and retroactive tier changes. None of that appears without DSTD.

## Squads and Minions

Minion squads get particular attention, since a squad is many tokens behind one damage number.

- **Group Actions** coordinates a squad: when one minion uses a signature ability, the others in range target the same enemy.
- **Squad Action Bonus Free Strikes** folds the extra free strike damage from those additional minions into that target's damage total, showing up as Primary Attacker and Free Strike modifiers.
- **Auto-Assign Stamina Priority** decides which enemies receive extra free strikes from overflow minions. Coverage, meaning one minion per enemy, is always resolved first.
- Hovering a squad's row highlights every minion contributing to it on the canvas.
- **Squad Stamina Overclamp Guard** keeps a squad's total stamina from exceeding its alive minion count times individual max stamina after an update.

### The one setting that cannot be shared

Both modules can decide which minions a squad loses when its stamina drops, and running both processes every defeated minion twice, so only one of them may do it.

DSCT settles it in its own favour. If the Death Tracker is on with the **Alternative Minion Defeat UI** enabled, Target Damage's **Minion Damage Automation** is switched off, with a warning saying so and an offer to reload. That happens on load, and again if either setting is turned on later.

If you would rather have Target Damage's version, turn off the Alternative Minion Defeat UI first, then turn Minion Damage Automation back on. With the Alternative Minion Defeat UI off, nothing touches your Target Damage settings.

## Death and Undo

When applied damage kills a target, the [Death Tracker](Death-Notifications) processes the death as usual. Undoing that damage from the target's box also revives the token, restoring it exactly as it was rather than leaving a defeated token with its stamina back.

By default only the Director can undo a death this way. **Players Can Undo Deaths via Target Damage** hands the undo button to players as well.

## Area Abilities

**Area Damage Automation** labels the damage buttons on area abilities and caps the damage dealt to squad minions at their max stamina, so a fireball cannot overkill a squad into a stamina total that makes no sense.

If DSTD's own area targeting is enabled, placing a template targets the tokens inside it, and DSCT hands that target list straight into the panel.

## Settings

Target Damage is required, so these are not filed away under compatibility. They live in the menus they belong to.

| Setting | Menu | What It Does |
|---|---|---|
| Quick Forced Movement Button | Forced Movement | Condensed forced movement button in the collapsed target header |
| Players Can Undo Deaths via Target Damage | Death Tracker | Lets players use the undo button on a death |
| Squad Action Bonus Free Strikes | Squad Tools, Squad Targeting | Adds extra free strike damage to the target's total |
| Auto-Assign Stamina Priority | Squad Tools, Squad Targeting | How overflow minions choose which enemies to pile onto |
| Squad Targeting Icon | Squad Tools, Squad Targeting | Icon shown on each minion during squad target selection |

Related settings live in their own menus: **Group Actions**, **Power Roll Modifiers in Chat**, **Modifier Roll Editor**, and **Modifier Damage Editor** under Ability Automation, and **Area Damage Automation** and **Squad Stamina Overclamp Guard** under Conditions.

## Notes

- Collapse state is preserved across re-renders, so applying damage to one target does not expand every box you had closed.
- Buttons work from a detached chat window as well as the sidebar.
- Players can act on tokens they do not own while a Director is online, which is what makes per-target buttons usable at a real table.

## Related Pages

- [Visible Modifiers](Visible-Modifiers)
- [Flat Effects](Flat-Effects)
- [Forced Movement Overview](Overview)
- [Grab System](Grab-System)
- [Squad Labels](Squad-Labels)
- [Death Notifications](Death-Notifications)
- [Settings Reference](Settings-Reference)
