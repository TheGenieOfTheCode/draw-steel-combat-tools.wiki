# Stealth Effect Flags

Draw Steel has plenty of features that bend the hiding rules, such as a Shadow's smoke bomb letting them hide in the open. DSCT reads **twelve flags** off ordinary Active Effect changes instead of hard coding each one, so the exceptions in the book and any you invent are written the same way.

## Putting one on something

Add an Active Effect and give it a change. Each change row has a **toolbox button** that fills the key in for you from a list, so you never have to remember or type one.

The key is always `flags.draw-steel-combat-tools.stealth.<name>` and the value is nearly always `true`.

Most of these arrive already attached to the abilities and features that grant them, in the Enhanced Abilities and Enhanced Features compendiums, so you rarely have to build one by hand. See [Enhanced Abilities](Enhanced-Abilities).

## The flags

### Hiding

| Flag | What it does |
| --- | --- |
| **Can hide while observed** | Being watched no longer stops you hiding. Cover or concealment is enough. |
| **Stays hidden anywhere** | Once hidden, you no longer need cover or concealment to stay hidden. |
| **Keeps you hidden** | Doing something that would normally reveal you does not. |
| **Can move freely** | Moving while hidden does not reveal you, without needing to sneak. |
| **Can move through occupied squares** | Other creatures stop getting in the way. |
| **Cannot hide** | Bars the creature from hiding at all. It is never offered the option, and the Hide maneuver refuses with a notice. |

### Cover for hiding

| Flag | What it does |
| --- | --- |
| **Allies are cover** | Your allies count as cover for the purpose of hiding. |
| **Creatures are cover** | Any creature counts, not only allies. |

### Being found

| Flag | What it does |
| --- | --- |
| **Cannot be hidden from** | Nobody can be hidden from this creature. It is struck off every hide proposal and never offered as an observer to switch off. |
| **Cannot be hidden from, range** | Not a flag of its own, but a number limiting the one above to a distance in squares. Set it to 2 and only creatures within 2 squares are affected. |
| **Always observed by whoever applied this** | The one creature that applied the effect is always observing the bearer, so the bearer cannot hide from that creature and nobody else is affected. |

**Always observed by whoever applied this** is the only flag that needs to know who put it there, so it only works on an effect delivered by an ability. An effect you add by hand has no applier to record, and the flag does nothing.

Being impossible to hide from is checked twice: when someone hides, and again whenever one of these flags arrives. So marking a creature that is **already** hidden from you reveals it straight away, rather than leaving it hidden until something else disturbs it.

### Banes

| Flag | What it does |
| --- | --- |
| **Ignores the concealment bane** | Strikes by this creature take no bane against a concealed target, so the pill never appears. |
| **Doubles the cover and concealment bane** | Any bane an ability takes from **this creature's** cover or concealment becomes two. |

The last two sit on opposite sides of the roll: ignoring the bane belongs to the creature making the **strike**, doubling it to the **target**.

## Worked examples

**Smoke Bomb** (*Heroes* p. 162) wants *can hide while observed* and *stays hidden anywhere* together, since it lets you use the Hide maneuver both while observed and without cover or concealment.

**Soulsight** (*Monsters* p. 67) wants *cannot be hidden from* with the range set to 2.

**Apex Predator** (*Heroes* p. 145) shows the difference between the two. *Cannot be hidden from* sits on the watcher and applies to everyone, which is right for a demon that senses souls. Apex Predator names one quarry, so the effect goes on the quarry with *always observed by whoever applied this*, and only the hunter who used the ability benefits.

**Saint's Vigilance** (*Heroes* p. 84) puts its flag on someone else. The Censor does not get it. Whoever they **judge** gets *cannot hide*, so the effect belongs on the quarry.

## What the shipped entries do, and what they leave to you

Each entry below is in the **Enhanced Abilities** or **Enhanced Features** compendium with its flags already on it, and links here from a note on the item that only its owner can see.

An **ability** delivers its flag as a button on the message, and the flag lasts as long as the table says. A **feature or kit** carries a standing effect, unless the benefit belongs to something you switch on, in which case it does not transfer on its own and you enable it when you use it.

### Abilities

| Entry | What it does | Lasts | What stays yours |
| --- | --- | --- | --- |
| **Apex Predator** (*Heroes* p. 145) | the target cannot hide from you. Nobody else is affected. | until the target's next respite | |
| **Black Ash Teleport** (*Heroes* p. 162) | you can hide while observed | end of turn | you still need cover or concealment where you land |
| **Carving Dagger** (*Monsters* p. 54) | the target cannot hide | end of turn | the book stops it hiding from the sneak and their allies. The flag stops it hiding from anyone. |
| **Defensive Roll** (*Heroes* p. 163) | you can hide while observed, for the Hide after the shift | end of turn | |
| **"Fire Up the Night"** (*Heroes* p. 209) | each target ignores the concealment bane | end of turn | the book keeps it running while the performance does, so reapply it each turn. Searching as a free maneuver is manual still. |
| **Puppet Strings** (*Heroes* p. 169) | using an ability no longer reveals you | end of turn | |
| **Revelator** (*Heroes* p. 84) | each target cannot hide | end of turn | revealing creatures that are already hidden is done from the Hide message |
| **Sticky Bomb** (*Heroes* p. 165) | using an ability no longer reveals you, so planting the bomb leaves you hidden | end of turn | |

### Features and kits

| Entry | What it does | Standing? | What stays yours |
| --- | --- | --- | --- |
| **Camouflage** (*Monsters* p. 39) | the animal can hide while observed | yes | hiding automatically at the end of a turn with no enemy line of effect |
| **Corven** (*Heroes* p. 144) | your allies count as cover for hiding | no, switch it on in crow form | |
| **Foresight** (*Monsters* p. 252) | strikes take no bane against a concealed target | yes | |
| **Foresight** (*Heroes* p. 50, Time Raider) | your strikes take no bane against a concealed target | yes | knowing where concealed creatures within 20 are; the triggered bane is Draw Steel: Triggers |
| **Lost in the Crowd** (*Monsters* p. 193) | hide while observed and without cover or concealment | yes | the book asks for an adjacent ally who is not hiding, which the module does not check |
| **Masking Glamor** (*Monsters* p. 138) | any bane from this creature's cover or concealment is doubled | yes | |
| **Raden** (*Heroes* p. 145) | allies count as cover, and occupied squares stop getting in your way | no, switch it on in rat form | |
| **Saint's Vigilance** (*Heroes* p. 84) | carries an effect for whoever you judge, stopping them hiding | no, it goes on the quarry and not on the Censor | the edge when searching is an ordinary roll |
| **Slip Away** (*Monsters* p. 162) | being observed no longer stops the Hide maneuver | yes | |
| **Smoke Bomb** (*Heroes* p. 162) | hide while observed with no cover or concealment, clearing at the end of the turn | no, switch it on when you throw a bomb | the shift, and the hide at the end of it |
| **Soulsight** (*Monsters* p. 67) | nobody within 2 squares can be hidden from this creature | yes | |

## Related Pages

- [Stealth Overview](Stealth-Overview)
- [Cover and Concealment](Cover-and-Concealment)
- [Enhanced Abilities](Enhanced-Abilities)
