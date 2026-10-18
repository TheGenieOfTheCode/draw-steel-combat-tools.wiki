# The Observation Picker

Whether a creature is observed is always the Director's call, even for a creature the Director controls, so DSCT asks every time someone hides.

## What you see

Every enemy combatant in range is ringed in colour:

- **Green** means observing. This one is watching, and you will not be hidden from it.
- **Red** means not observing. This one has lost you.

Each starts on the module's best guess. **Click to flip it.** Press Enter to confirm, Escape to cancel.

Creatures that can see the hider perfectly well are still offered, since you may have a reason for one of them to be looking elsewhere.

The picker is **Director only**. Players never see it.

## What it tells you

Hovering a creature shows what the module had to go on:

| Line | What it means |
| --- | --- |
| The reason | why it guessed observing or not, in a sentence |
| Cover nearby | how many squares around the hider offer cover from that creature |
| Last seen | the round it last had a plain view of the hider |
| Last harmed | the round the hider last dealt damage to it |

Its **sight lines** to the hider are drawn on the canvas, and the square where it **last saw the hider plainly** is marked.

A floating legend explains the colours. Drag it wherever it suits you.

## How the guess is made

A creature that sees the hider plainly starts as **observing**. A creature with no line of effect at all starts as **not observing**. In between, what decides it is whether the hider has anywhere else they could be.

This is the book's own example: duck behind a barrel one square wide and you are still observed, because the barrel is the only place you could be (*Heroes*, Hide and Sneak p. 258 to 259). Cover only loses you once there is ground beside you that you might have slipped away to.

So the module counts the squares next to the hider that offer cover **and that the hider could actually walk to**, respecting walls. Ground behind a wall they cannot pass is not a hiding place. If there is nowhere at all, the suggestion is observing, however much of the hider is behind the barrel.

Two settings tune it:

| Setting | What it does |
| --- | --- |
| **Observation Radius** | how far around the hider to survey. This is context for you, shown in the hover. |
| **Adjacent Cover Threshold** | how many squares of cover beside the hider it takes before a watcher is assumed to have lost them |

## Evidence the module remembers

Two pieces of memory feed the hover. Both are Director only, and both clear when an encounter starts and ends.

**Last seen clearly** is recorded per observer and target. It walks the whole movement path **square by square** and records the last square along the run where the creature was still plainly visible, since checking only the destination would miss the point where they slipped out of view.

**Last harmed** is read off ability messages, the same way the cover immunity finds its targets. Damage applied by hand leaves no trace, so a Director who nudges stamina directly will not see it here.

## Related Pages

- [Stealth Overview](Stealth-Overview)
- [Hiding and Searching](Hiding-and-Searching)
- [Cover and Concealment](Cover-and-Concealment)
