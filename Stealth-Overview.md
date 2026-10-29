# Stealth Overview

Whether a creature manages to hide depends on who was watching it, which is the Director's call. DSCT handles the bookkeeping around that decision: which statuses exist, who is hidden from whom, what happens when you move, when someone gets a bane, and what the map looks like when a creature cannot be made out.

Turn the whole thing on or off with **Draw Steel Stealth** at the top of the Stealth window. It is one of only four settings in the module that need a reload, because the statuses are registered while the module starts up.

## The two statuses

DSCT replaces Foundry's own handling of these, because Foundry treats "invisible" as a single switch and Draw Steel does not.

| Status | What it means |
| --- | --- |
| **Hidden** | Nobody in particular knows where you are. Hidden is always **from** someone, so a creature can be hidden from two enemies and plainly visible to a third. (*Heroes*, Hide and Sneak p. 258 to 259) |
| **Concealment** | A creature is entirely covered by a concealing effect that does not block line of effect, such as darkness or fog. You can see it, you cannot make it out. (*Heroes*, Cover, Concealment and Invisible Creatures p. 276) |

The two are drawn differently. A creature you have no line of effect to is rendered in black and white. A creature that is merely concealed keeps its colour and gets **blurred**, since you can still see that something is there. See [Cover and Concealment](Cover-and-Concealment).

## Who is hidden from whom

Hidden is stored per observer, not as a single flag on the token. A creature hidden from three of five enemies is hidden from those three, and the two who can see it are unaffected.

A player looks at the map through every token they control, so a creature hidden from one of their tokens but not another is still visible to them. **Fully Hide** changes that: a creature hidden from every token a player can see through vanishes for that player entirely.

## What is measured and what is asked

DSCT measures:

- whether a creature has line of effect to another, corner by corner
- whether that line is partly blocked, which is cover
- whether either creature is standing in something that conceals
- how much ground around a hider offers somewhere to slip away to

It asks the Director **whether anyone was actually watching**, through the [Observation Picker](Observation-Picker), every time a creature hides.

## Settings

The Stealth menu is grouped under headers, with the two most reached for at the top.

| Group | Settings |
| --- | --- |
| **Visuals** | Stealth Markers, Blur Concealed Creatures |
| **Hiding** | Sneaking in Combat, Fully Hide, Fully Hide Hidden Objects |
| **Being Revealed** | auto reveal and how long its prompt waits |
| **Observation** | how far the suggestion looks, and how much cover it takes to lose someone |
| **Cover and Concealment** | Cover Bane, Low Cover |

**Everyone Knows Where Everyone Is** now lives in the **Line of Effect** window, in its Line of Effect section. It draws every combatant in the encounter for everyone, even with no line of effect to them, as a plain stand in instead of the real token art, and suits tables that prefer positions to be common knowledge. A creature you do have line of effect to is drawn normally rather than as a stand in.

**Blur Concealed Creatures** is yours alone and sets the strength of the blur. Set it to 0 to turn it off. It scales with how far you are zoomed in, so it looks the same however close you are.

## Related Pages

- [Hiding and Searching](Hiding-and-Searching)
- [The Observation Picker](Observation-Picker)
- [Cover and Concealment](Cover-and-Concealment)
- [Stealth Effect Flags](Stealth-Effect-Flags)
- [Enhanced Abilities](Enhanced-Abilities)
