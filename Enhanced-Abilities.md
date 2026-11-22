# Enhanced Abilities and Enhanced Features

DSCT's automation only runs on an ability once somebody has put the effects on it. These two compendiums hold that work already done:

- **DSCT: Enhanced Abilities**
- **DSCT: Enhanced Features**

They are split the way the system splits them, so an ability is in one and a feature or kit is in the other.

## What is in them

Both are sorted into folders. Hero content goes by **class**, then by **level**, or **Core** for what you get without choosing anything, and ancestry traits sit under **Ancestries**. Monster content goes by the same groups the Draw Steel monsters compendium uses, so Soulsight sits under Demons and Foresight under Time Raider.

At present they hold the Hide and Search maneuvers, the showcase abilities for the power roll effect types, every ability, feature and kit at the levels covered so far that bends the hiding rules, the Talent's Feedback Loop, which uses [`@triggerDamage`](Flat-Effects) to work its damage out from the damage that set it off, and the turn takers that Draw Steel: Triggers hands the turn through: Prescient Grace, Fulfill Your Destiny, Do Not Hesitate in the Wode and Wode Sickness. Those four carry the rows for what happens to whoever takes the turn (the heal, the cleanse, the edge, the bleeding and bane), and the turn itself moves only with that module installed.

**Blessing of Fate and Destiny** asks which blessing you give, then puts a row on each target that applies it until the end of the encounter: three dice on their tests and on their abilities, keeping the highest two or the lowest two. The book lets a blessed creature choose which two dice to use, which the module reads as the highest two, and it cannot see you fall dying, so end the effect yourself if that happens first.

**Unmooring**, **Choking Dust** and **Water Wing** put an effect on the creature they affect, so forced movement against it goes 2 squares farther while the effect lasts. Choking Dust and Water Wing also lower its stability as their text says.

**Fog of War**, **Targets of Opportunity**, **Battle Plan**, **Hustle!** and **That One Is Mine!** mark their targets with an enricher of their own, where the system's versions leave you to use the one in Mark. Their marks don't count toward Mark's limit, so they never end your mark from Mark. See [Mark](Mark).

Abilities whose benefit lasts the encounter put a **tracker** on the Tactician when used, an effect named after the ability that shows the benefit is running: the Mark Benefits of Fog of War, Targets of Opportunity and Battle Plan, and **Frontal Assault**, **Hit 'Em Hard!**, **Rout** and **Stay Strong and Focus!**. Trackers end with the encounter, and those four also end when the Tactician is dying. With [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki/Ability-Triggers), the benefit's trigger is offered only while its tracker is active.

**Bloodbound Band** gives the wearer a **Bonded** effect, which lets bonded creatures use the highest recovery value among them and spend each other's Recoveries. Apply it from the ring's text to each creature in the bond. When a bonded creature takes damage, the ring's triggered ability deals 1 damage that can't be reduced to every bonded creature except the one that took the damage.

**Null Field** comes with **Null Field Effect**, the 1 discipline free maneuver its text mentions. It asks which of Null Field's three additional effects you want and gives you that effect until the start of your next turn, once on each of your turns. The "free maneuver" in the enhanced Null Field's text uses it. Null Field Effect is added with the enhanced Null Field and removed with it, and [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki) only reminds you of Gravitic Disruption and Synaptic Break while their effect is active.

**Cavalry Call** and **Summon Source of Earth** summon for real. Their chat message has a **Summon** button: Cavalry Call asks which of your portfolio's signature minions to bring and places 6 of them, and Summon Source of Earth places the Source of Earth. The Source keeps its Stamina between summons during the encounter, as the ability says. Every creature they summon is marked as theirs, so [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki) knows "these minions" and "the source".

### Triggered abilities that grant an action

Seven entries hand out the action their trigger grants, through [Grant Action](Grant-Action): **Bait and Ambush**, **Melee Superiority**, **Trail of Cinders**, **Harlequin Gambit**, **Death Frenzy**, **Distant Death Frenzy** and **Rupture**. Melee Superiority makes its melee free strike, Trail of Cinders uses Black Ash Teleport, and so on.

These, and Bloodbound Band's damage, are triggered abilities that [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki) builds from the text of a feature or treasure, so they need that module. The entries add their effects to those abilities while **Keep Enhanced Abilities Current** is on.

Movement they grant, like Harlequin Gambit's move or Bait and Ambush's shift, stays as text for you to resolve at the table.

### Features with choices

**Melodrama**, the Troubadour's 4th level feature, gives each of its choices as a feature of its own instead of one block of text. It asks for two picks:

- **First Event**: one of the five new events that grant drama.
- **Second Choice**: another new event, or one event you already have, which then grants 1 more drama.

Each event lands on the sheet as its own feature, such as **Melodrama: Natural 2**. The extra drama is a copy of the event it raises, such as **Melodrama: More from a Natural 19 or 20**, which reads "gain 4 drama instead of 3". [Draw Steel: Triggers](https://github.com/TheGenieOfTheCode/draw-steel-triggers/wiki/Heroic-Resource-Gains) gains drama from exactly the features on the sheet, so there is nothing to turn on. A raise of an event the hero doesn't have grants nothing.

With **Overwrite On Import** set to **Always Overwrite**, the level up window asks for both picks along with everything else. Otherwise, or whenever Melodrama arrives without its picks, such as when it is swapped onto a Troubadour who already had it, a chat message whispered to the hero's owners and the Director carries a **Choose** button that opens the same window. Once the picks are made, the button reads **Chosen**.

To change the picks later, use the arrow button beside each choice on the feature's **Advancement** tab.

### Features that change another item

Some enhanced features swap in a different version of another item. The enhanced Anticipation turns the Tactician's Mark into its two target version, in place, so it keeps its hotbar slot. Remove Anticipation and the normal Mark comes back. See [Mark](Mark#the-enhanced-mark).

## How they reach your actors

**Basic** entries, such as Hide and Search, are handed to **every actor**. The first time a world loads you are asked whether you want them, and you are asked again on updates. The prompt **remembers your answer**: a remembered yes keeps every actor current on each load, a remembered no adds nothing. The setting behind it is **Keep Enhanced Abilities Current**, so you can change your mind later without hunting for the prompt.

Newly created actors get them too, and the sweep reaches unlinked tokens on every scene, not just world actors.

**Everything else is never handed out.** Class abilities, monster features and kits stay in the compendium for you to drag onto whoever should have them. The one exception is an entry another entry brings with it, such as Null Field Effect, which arrives and leaves with the enhanced Null Field. A Shadow does not want every Fury feature, and no player character wants Soulsight.

## The swap

Anything you **already own** is swapped for the enhanced version instead of being added alongside it.

Import Soulsight from the Draw Steel compendium onto a demon and what lands on the sheet is the enhanced Soulsight, effects and all. The same happens on load for anything already sitting on a sheet, and for items in the Items sidebar.

This is how class abilities, monster features and kits reach you, since they are never handed out. You import the ability you were going to take anyway and get the enhanced one.

The swap only fires when an entry in the pack has the same identifier **and the same type** as what you imported, so a feature is never swapped for an ability. It follows the same **Keep Enhanced Abilities Current** setting as everything else, and it never touches a **locked** copy.

A swapped feature that comes with choices, like [Melodrama](#features-with-choices), posts a chat message asking for them.

Some entries carry only effects, like Bloodbound Band's Bonded effect. Those add their effects to your copy and leave its name, text and everything else alone, so they never ask before doing it.

### It asks the first time

The first time a swap would happen, a dialog lists **every document about to be overwritten**, grouped by whose sheet it is on. Each one is a link, so you can go and look before deciding.

Answer **Overwrite** or **Leave Them Alone**. The dialog remembers your answer unless you untick the box, so you answer once instead of on every import. **Overwrite On Import** in the settings holds that answer, and setting it back to **Ask the First Time** makes it ask again.

A swapped item is recorded as swapped rather than handed out, so the **Clean Up Enhanced Abilities** macro will not delete an ability you imported yourself onto an actor that does not meet its prerequisite.

## Keeping them current

An enhanced copy on an actor follows the compendium, so when a fix reaches the pack it reaches your existing characters on the next load.

If you have edited a copy and want it left alone, **lock** it. Every ability, feature and kit sheet carries a badge beside its name saying what the module does with it, and clicking the badge toggles the lock.

| Badge | Meaning |
| --- | --- |
| **Enhanced** | this is an enhanced copy and it follows the compendium |
| **Available** | an enhanced version of this exists in the pack, and importing it again will swap it in |
| **Automated** | not from the pack, but it carries Combat Tools effects, so the module does something with it |
| **Ignored** | locked. It will not be updated. |

A locked copy is never touched, on load or on import. An unlocked copy has its name, image, whole system block **and its effects** replaced when the pack version moves, so hand edits on an unlocked copy only survive until then.

## What is not automated

Every enhanced entry carries a **Director only note** linking to the wiki page that covers it. Where the book asks for something the module cannot see, the entry does the part it can and the wiki says what is left to you.

[Stealth Effect Flags](Stealth-Effect-Flags) lists every stealth entry that way, entry by entry.

## Enhanced entries from other modules

Other modules can ship enhanced versions of their own content. When a module marks one of its compendiums as enhanced, Combat Tools treats it exactly like its own two: basic entries are handed out, imports are swapped, copies are kept current, sheets get the badge, and the clean up macro knows about them.

For module developers, the mark goes on the compendium's entry in your `module.json`:

```json
"packs": [{
  "name": "my-enhanced-abilities",
  "label": "My Enhanced Abilities",
  "type": "Item",
  "flags": { "draw-steel-combat-tools": { "enhanced": true } }
}]
```

The entries follow the same rules as ours: the same identifier and type as the item they replace, and the Combat Tools effects that do the automation.

## Cleaning up

If enhanced abilities have ended up on actors that should not have them, the **Clean Up Enhanced Abilities** macro finds them. It previews what it would delete before touching anything, and it keeps copies on actors that qualify.

## Related Pages

- [Stealth Effect Flags](Stealth-Effect-Flags)
- [Hiding and Searching](Hiding-and-Searching)
- [Flat Effects](Flat-Effects)
- [Grant Action](Grant-Action)
