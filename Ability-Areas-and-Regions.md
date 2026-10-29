# Ability Areas and Regions

An ability with an area places a template, which by default is a coloured shape that sits on the map until somebody deletes it. DSCT lets you configure that shape, give it a lifetime, and have it do something to whoever stands in it.

## Configuring an ability's area

Abilities with an area have a **Configure Template** button on their sheet. It opens a region sheet where you set that ability's area once:

- its **colour**
- whether **players can see it**
- how it **highlights**
- any **region behaviours** it should carry

Every area that ability places from then on comes out configured that way, so a persistent aura or a field of difficult terrain is set up once instead of rebuilt every combat.

Anyone who owns the ability can do this. The Director does not have to place things on their behalf.

Turn the button off with **Configure Ability Templates**, in the Areas section of Ability Automation.

## Areas clear themselves

By default a placed area is cleared **five seconds after it lands, or at the end of the turn, whichever comes first**, which leaves time to see what it caught without filling the map with old bursts.

The delay is yours to set, and turning the cleanup off restores the old behaviour exactly.

An area placed with the [Area Picker](Target-Pickers#area-picker) waits for the ability's chat message to post before that clock starts, so it doesn't vanish while you roll. A cube or line raised, lowered or tilted in the Area Picker keeps its height on the map.

### Areas that should stay

Some areas are meant to persist. Those abilities get an **Ongoing** toggle on their details tab, with a dropdown for when the area ends:

| Ends | When |
| --- | --- |
| End of turn | the usual one |
| Save ends | when the save is made |
| End of encounter | when combat ends |
| Respite | at the next respite |

Every expiry event the game offers is in the list, not only the four Draw Steel ones.

Auras are ongoing by default and last until the end of the encounter, since an aura is meant to follow its creature around for the whole fight. Turning the toggle off, or picking a different end, overrides that for the ability.

An ongoing area is tracked by an effect on whoever placed it. The effect shows no icon and exists purely for the bookkeeping. When it ends, the area goes with it. [Draw Steel: Battle Log](https://github.com/TheGenieOfTheCode/draw-steel-battle-log)'s Effect Log leaves it out.

**Deletion works both ways.** Delete the area by hand and the effect goes. Delete the effect and the area goes. You cannot end up with an area nobody owns or an effect pointing at nothing.

## Region behaviours

DSCT adds five region behaviours, which appear in the usual list when you add a behaviour to a region:

| Behaviour | What it does |
| --- | --- |
| **[DSCT] Status Effect** | gives a status to a creature that enters the region, and takes it away when it leaves |
| **[DSCT] Status Effect (Events)** | toggles, applies or removes a status when an event you pick happens |
| **[DSCT] Active Effect** | gives an Active Effect to a creature that enters the region, and deletes or disables it when it leaves |
| **[DSCT] Active Effect (Events)** | adds, resets the duration of, enables, disables or deletes an Active Effect when an event you pick happens |
| **[DSCT] Damage (Events)** | damages a creature when an event you pick happens |

The events are a creature entering, exiting, moving in or moving out of the region, and the start or end of its turn or of the round while it is inside.

Each can be filtered by **disposition**, so a region can affect enemies and leave allies alone.

These are what Configure Template is offering when it asks about behaviours, so an ability can place an area that applies a condition to everyone caught in it, with no macro involved.

### Damage (Events)

**[DSCT] Damage (Events)** is for areas that hurt whoever is in them, such as "each enemy who enters the area or starts their turn there takes 3 fire damage".

| Field | What it does |
| --- | --- |
| **Damage** | A formula, read from the creature that placed the area, so `@R` is their Reason score. Starts as `@R`. |
| **Damage Type** | The type of the damage. Untyped when left empty. |
| **Once per Turn** | A creature takes this damage at most once on each turn, for lines like "enters the area for the first time on a turn or starts their turn there". |

The damage counts as coming from the creature that placed the area, and from its ability. A region you draw by hand has no placer, so give it a plain number rather than a formula.

## Concealing areas

A region can grant **concealment**, making its own squares unclear rather than obscuring what lies beyond it. The **Place Concealing Area** macro puts one down as fog, smoke or darkness in the shape and colour you pick.

See [Cover and Concealment](Cover-and-Concealment) for how concealment is measured and drawn.

## Related Pages

- [Target Pickers](Target-Pickers)
- [Cover and Concealment](Cover-and-Concealment)
- [Macro Reference](Macro-Reference)
- [Flat Effects](Flat-Effects)
