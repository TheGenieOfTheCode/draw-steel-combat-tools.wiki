# Cover and Concealment

Cover is at least half the form, but not all of it, blocked by a solid obstruction. Concealment is the whole form covered by something that does not block line of effect, such as darkness or fog (*Heroes*, Cover, Concealment and Invisible Creatures p. 276).

## How cover is measured

Line of effect is the rule underneath all of this. To target a creature or object with an ability or other effect you must have line of effect to it, and any solid object that completely blocks it from you takes it away (*Heroes* p. 76).

Everything in DSCT that asks about sight asks the same question: **how many corners of the target's square can you draw a line to?**

| Corners visible | What it means |
| --- | --- |
| 0 | no line of effect |
| 1 or 2 | **cover** |
| 3 or 4 | seen plainly |

Those three are exact complements, so every creature is in one of them. The hiding rules, the cover bane and the observation suggestion all read the same scale, which is why they agree with each other.

With **True Line of Effect** on, the lines are drawn from each corner of your own square as well as your centre, which is what the book describes (*Heroes*, Cover, Concealment and Invisible Creatures p. 276). It is off by default, in the **Line of Effect** window, because it is slower and because plenty of tables do not want that much precision.

## Corner precision

A corner is a single point, and walls are drawn along the same grid lines those corners sit on. A line aimed at the exact corner of a square therefore ends on the wall itself, and whether it counts as blocked comes down to a fraction of a pixel. **Corner Precision** in the Line of Effect window decides how DSCT settles that, and the choice applies everywhere: targeting, cover, stealth, and the vision and fog change alike.

| Choice | Where the corners sit | What it means at the table |
| --- | --- | --- |
| **Restrictive** | slightly inside the square | A creature at the very edge of what a wall hides still counts as hidden. Cover is easier to get. |
| **Normal** (default) | on the true corners | The corner to corner geometry the book describes (*Heroes*, Cover, Concealment and Invisible Creatures p. 276). |
| **Generous** | slightly outside the square | A creature barely leaning past a wall counts as seen. Cover is harder to get. |

The three only disagree when an obstruction ends within a hair of a corner. In the open, or behind a wall that plainly covers you, all three give the same answer.

Whichever you pick, nobody sees through a wall they are standing flush against. A corner that would land on or past a wall falls back to the inside position, so a creature pressed up against one never gains a line through it.

Corner Precision moves both ends of the line, the corners of your own square as well as the corners of the square you are looking at. With **True Line of Effect** off you look from your centre alone, so only the target's corners move and the setting does about half as much.

## Low cover

A crate does not block your shot, but it does block half of the person behind it.

**Low Cover** is an obstacle that counts when counting corners and never when asking whether you can reach the target at all, so a creature behind one has line of effect drawn to it and half its form blocked.

There are four ways to make one:

| Source | Where |
| --- | --- |
| **Low Cover Wall** tool | in the wall controls, beside Solid Wall. Draws a wall that stops nothing and gives cover to whoever is behind it. |
| A tickbox on any wall | in its **Draw Steel Configuration**, next to Blocks Line of Effect |
| A cover setting on a sheet | none, low or full, on creatures and objects. Objects start on **low**. |
| An effect flag | grants cover to anyone standing behind its bearer |

The wall tickbox and **Blocks Line of Effect** rule each other out, since full cover already blocks the shot.

Turn the whole system off with **Low Cover**, in the Cover and Concealment group.

## Concealment belongs to the ground

A region that grants concealment does not obscure what is behind it. It makes **its own squares** unclear. Standing in the middle of the smoke is as hard to make out as standing on the far side of it, so every square the region covers counts, not only the ones beyond it.

The **Place Concealing Area** macro puts one down as fog, smoke or darkness, in the shape and colour you pick.

## The banes

Two banes come out of all this, both shown as pills in the roll window so you can see them and switch them off.

| Pill | When |
| --- | --- |
| **Cover** | the target has cover from you. Controlled by **Cover Bane**. |
| **Concealment** | the target is concealed and your ability has the Strike keyword |

Some creatures change those. A creature that **ignores the cover bane** never gets the Cover pill on its damaging abilities, and one that **ignores the concealment bane** never gets the Concealment pill on its strikes. A creature whose **cover and concealment bane is doubled** turns either pill into two banes against it. All three are effect flags, so they are yours to hand out. See [Stealth Effect Flags](Stealth-Effect-Flags).

A creature that is **exposed** near whoever applied the effect cannot be concealed while that creature is in range, so the Concealment pill starts switched off against it.

## Cover against an area

The book judges cover from you, the creature using the ability (*Heroes*, Cover, Concealment and Invisible Creatures p. 276). For an area placed away from you, many tables would rather judge it from where the area starts.

**Area Cover From**, in the Areas section of Ability Automation, picks which:

| Choice | Cover is judged from |
| --- | --- |
| **The Caster** (default) | the creature using the ability, as written |
| **The Origin Square** | the area's origin square, the square of the area you have line of effect to |

The origin square is the one the [Area Picker](Target-Pickers#origin-square-and-barriers) chose when you confirmed the area. A burst always starts from you, and an area placed without the Area Picker has no origin square, so both are judged from the caster.

## Seeing it on the map

**Black and white** means you have no line of effect. You do not know where that creature is.

**Blur** means concealment. You can see it, you just cannot make it out. Only the artwork blurs, so bars and nameplates stay readable, and an invisible creature carries the blur **on top of** the system's own treatment so both conditions read at once.

The blur is per client, set with **Blur Concealed Creatures**, and scales with zoom so it looks the same however far in you are. Set it to 0 to turn it off.

## Related Pages

- [Stealth Overview](Stealth-Overview)
- [The Observation Picker](Observation-Picker)
- [Stealth Effect Flags](Stealth-Effect-Flags)
- [Target Pickers](Target-Pickers)
