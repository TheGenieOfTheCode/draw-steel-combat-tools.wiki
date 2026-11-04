# Target Damage Integration

> **This page is for Draw Steel 1.1.** Draw Steel 1.2 gives every target a section of its own in the chat message, so Target Damage is not needed there and should be left off. See [Target Sections](Target-Sections).

[Draw Steel: Target Damage](https://github.com/OmerCora/draw-steel-target-damage) (DSTD) replaces the system's damage buttons with a per-target panel, one collapsible box per target. When it is active, DSCT stops running its own damage automation and moves every button it would have added into those boxes instead.

> **Visual coming soon**

On Draw Steel 1.1, this is the single most impactful module to pair with DSCT. Several DSCT features exist only in this combination, including the whole chat half of [Visible Modifiers](Visible-Modifiers) and the per-target presentation of [Flat Effects](Flat-Effects).

## What Changes

Without DSTD, DSCT adds its buttons to the bottom of the ability message, and they act on whatever you have targeted or selected. With DSTD, each target gets its own box, and every button inside it already knows which token it belongs to. Nothing is aimed by hand.

DSCT also steps back where DSTD is the better authority. Damage application, undo, and the per-target bookkeeping are DSTD's job, and DSCT hooks into the result rather than competing with it.

Who may undo is therefore DSTD's **Apply Damage/Status Condition Permission**, not a DSCT setting. The one exception is undoing damage that killed something: reviving needs Director authority, so DSCT holds those rows back unless **Players Can Undo Deaths Their Owned Actors Caused** is on. Damage that killed nothing is never held back.

## Update Targets

DSTD's **Update Targets** button swaps the panel's targets for whatever you have targeted. If you have nothing targeted, DSCT opens the ability's picker first, the [target picker](Target-Pickers) or the [Area Picker](Target-Pickers#area-picker) for an area ability, and the panel takes what you pick. Cancelling the pick leaves the panel as it was.

With **Always Re-Pick Targets** on, the picker opens every time, even if you had something targeted. The panels DSCT builds for flat effect messages work the same way.

Abilities without a picker, such as ones that only target their user, keep DSTD's usual behaviour. An area placed this way clears itself on the usual [schedule](Ability-Areas-and-Regions#areas-clear-themselves).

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

A damage, heal or resource [flat effect](Flat-Effects) can go to **Other Creatures**, for lines like "each enemy adjacent to the target takes 2 damage". When it shows as rows rather than as an enricher, each of those creatures gets a row of its own below the targets. When the user picks the creatures, a **Pick** row comes first, and the rows appear once they are picked.

Condition rows with a potency show whether this target is **Affected** or **Resisted**, in place of the characteristic Target Damage puts at the end of the button. See [Potency Checks](Potency-Checks). Every condition row also gets a cog for changing its potency, duration, saving throw or recurring damage on this target. See [Effect Modifiers](Effect-Modifiers).

## Apply All and Undo All

When a message has more than one target, DSCT adds an **Apply All** row above the target list, with an undo button beside it.

Apply All applies every effect, not just damage, in the order the ability lists them: the damage on every target first, then the next effect on every target, and so on. Each row lands before the next one starts, rather than firing everything at once. That ordering matters: it keeps death tracking, squad stamina, and minion assignment from tripping over each other when one strike kills several things, and a push waits for the damage before it moves anyone. Applying or undoing the whole message says so in one notification rather than one per target.

Some rows need a decision from you, so Apply All leaves them alone: grabs, teleports, Purifying Fire, forced movement that is not set to Auto, and any effect with a potency. Press those yourself. With **Potency Checks** set to **Show and Auto-Apply**, effects with a potency are applied when the target is affected and skipped when it resisted. See [Potency Checks](Potency-Checks).

A player gets Undo All only when they could undo every damaged row on the message one by one, and they either own the ability or applied all of that damage themselves.

### Target order

Targets are listed nearest first, measured from the creature using the ability, so Apply All and the automatic sweep resolve the nearest target first. Height counts toward the distance.

**Sort Targets Nearest First** (Ability Automation, Applying Results) is on **All Abilities** by default. Set it to **When an Ability Says So** to sort only abilities whose effect text says "starting with the target nearest to you" or "starting with the creature nearest to you". Every other message keeps the order you targeted in.

### Effects after the roll

An ability's effect text that happens after the power roll sits below the Target Damage panel, so the message reads in the order things happen: the roll, what it does to each target, then what comes after.

### Applying automatically

**Apply My Abilities Automatically** (Ability Automation, off by default, everyone sets their own) runs the same sweep the moment your own ability's result is in, for one target or many. For the Director, "your own" means every creature no online player owns, so the Director can run an absent player's hero without the sweep firing on the abilities of players who are there.

The automatic sweep is more careful than the button. Besides the rows above, it skips anything that would open a picker or a window: a condition that needs a source and has none on the map, a vertical push or a slide, and forced movement with no source token. If a picker or a dialog opens anyway, it waits for you to finish before going on, and stops if you leave it open. Whatever you had targeted is put back when it finishes.

## Forced Movement

Forced movement gets a full row per target with apply, undo, and modify. The modify button opens the [forced movement panel](Overview) preloaded with this ability's movement, so you can change the distance, switch push to slide, or add properties before applying it to that one target.

Rows show stability in their label when it applies, and lock themselves while a movement is executing or has already been applied. A flat forced movement row with a display name of its own shows the distance after it, as in **Push 2**, and the boosted distance once a modifier changes it. A name that already has a number in it is left as written.

**Auto Path My Forced Movement** (Forced Movement, off by default, everyone sets their own) starts the pushes and pulls from your own abilities on Auto, so they find their own path when applied, and the row says **Auto**. Slides still ask you where to go. For the Director, "your own" means every creature no online player owns.

With several targets the boxes get crowded, so **Quick Forced Movement Button** adds a condensed forced movement button to the collapsed target header, next to the damage button. The damage button shortens to an icon and a number to make room, letting you resolve a multi-target push without expanding anything.

## Flat Effects

With **Advanced Enrichers** on, most flat effects show as enrichers in the ability's text instead of rows. See [Flat Effects](Flat-Effects) and [Enrichers](Enrichers).

The rest become full per-target rows with apply, undo, and edit controls, matching the system's own damage rows. A summary line appears under the targeting header describing what the ability is about to do.

A flat damage row behaves like a damage row, with its own editor and its own modifiers, tracked separately from the ability rolled damage. Bonuses, penalties, and type changes stay in the row you added them to, halves and doubles apply to every row, and surges are not offered at all, since the rules spend them on rolled damage.

An ability whose only content is flat effects never rolls, so DSTD would not normally build a panel for it. DSCT seeds the target state itself when such a message is created, and builds the panel, so a pure flat effect ability still gets per-target rows.

## Modifiers

Everything described on the [Visible Modifiers](Visible-Modifiers) page rides on this integration: power roll modifiers under each target's result, damage modifiers under each damage button, the modifier editors, and retroactive tier changes. None of that appears without DSTD.

## Squads and Minions

Minion squads get particular attention, since a squad is many tokens behind one damage number.

- **Group Actions** coordinates a squad: when one minion uses a signature ability, the others in range target the same enemy.
- The extra free strike damage from those additional minions is folded into that target's damage total, showing up as Primary Attacker and Free Strike modifiers. Group Actions, in the Squad Tools window, is the only setting for it, and it needs the Squad Tools switch on.
- **Auto-Assign Stamina Priority** decides which enemies receive extra free strikes from overflow minions. Coverage, meaning one minion per enemy, is always resolved first.
- Hovering a squad's row highlights every minion contributing to it on the canvas.
- **Group Squads in Damage Panels** folds a squad's target rows into one collapsible section with its own Apply All and Undo, so a message that hits a whole squad reads as one line instead of eight. **Open Squad Sections by Default** decides whether they start open. Both are under Squad Tools, and everyone sets their own.

## Death and Undo

Deaths from the panel, undoing them, and which module decides the minions a squad loses are handled by [Draw Steel: Death Tracker](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki) when it is enabled. See its [Target Damage Integration](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki/Target-Damage-Integration) page.

## Area Abilities

**Area Damage Automation** labels the damage buttons on area abilities and caps the damage dealt to squad minions at their max stamina, so a fireball cannot overkill a squad into a stamina total that makes no sense.

If DSTD's own area targeting is enabled, placing a template targets the tokens inside it, and DSCT hands that target list straight into the panel.

## Settings

These are not filed away under compatibility. They live in the menus they belong to.

| Setting | Menu | What It Does |
|---|---|---|
| Quick Forced Movement Button | Forced Movement | Condensed forced movement button in the collapsed target header |
| Auto Path My Forced Movement | Forced Movement | Your own pushes and pulls start on Auto |
| Apply My Abilities Automatically | Ability Automation, Applying Results | Runs Apply All on your own abilities as soon as the result is in |
| Potency Checks | Ability Automation, Applying Results | Marks condition rows Affected or Resisted, and can apply only what lands |
| Sort Targets Nearest First | Ability Automation, Applying Results | Lists targets nearest first on every ability, or only when the ability says so |
| Shorter Apply Buttons | Ability Automation, Applying Results | Row buttons drop the word Apply; on by default, everyone sets their own |
| Auto-Assign Stamina Priority | Squad Tools, Group Actions | How overflow minions choose which enemies to pile onto |
| Squad Targeting Icon | Squad Tools, Group Actions | Icon shown on each minion during squad target selection |

Related settings live in their own windows: **Group Actions** and **Group Squads in Damage Panels** under Squad Tools, **Power Roll Modifiers in Chat** and **Modifier Editors** under Ability Automation, and **Area Damage Automation** under Conditions & Damage.

## Notes

- Collapse state is preserved across re-renders, so applying damage to one target does not expand every box you had closed.
- Buttons work from a detached chat window as well as the sidebar.
- Players can act on tokens they do not own while a Director is online, which is what makes per-target buttons usable at a real table.

## Related Pages

- [Target Sections (Draw Steel 1.2)](Target-Sections)
- [Visible Modifiers](Visible-Modifiers)
- [Potency Checks](Potency-Checks)
- [Effect Modifiers](Effect-Modifiers)
- [Flat Effects](Flat-Effects)
- [Forced Movement Overview](Overview)
- [Grab System](Grab-System)
- [Squad Labels](Squad-Labels)
- [Death Tracker's Target Damage Integration](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki/Target-Damage-Integration)
- [Settings Reference](Settings-Reference)
