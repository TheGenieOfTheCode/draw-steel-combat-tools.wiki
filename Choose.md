# Choose

Some abilities are really several abilities wearing one name. Practical Magic is the clearest example: one maneuver that either knocks a creature back, deals damage of a type you pick, or teleports you. The system has one set of details per ability, so all three modes have to share a single Distance, a single Target, and one block of prose describing all of it. Nothing downstream can tell them apart.

**Choose** is a special effect that lets one ability carry several mutually exclusive modes. Using the ability asks which one you want, and everything after that follows the answer.

## Authoring one

Add a **Choose** special effect to the ability, then add a choice for each mode.

Every choice has a **Name**, which is what the button says when the ability asks, and then the same four fields the ability's own Details tab has:

| Field | What it does |
| --- | --- |
| Story Text | Replaces the ability's flavour line on the chat card |
| Keywords | Replaces the ability's keywords |
| Distance | Replaces the ability's distance, with the same sub-fields that distance type normally offers |
| Target | Replaces the ability's target |

**Anything you leave blank stays as the ability has it.** The dropdowns carry a literal *Same as ability* option at the top for exactly that. A choice that fills in nothing at all presents identically to the ability itself, which is what you want for a mode that only differs in its effects.

### Assigning effects to a choice

The rest of an ability lives in its power roll effects and its other special effects: damage, forced movement, applied conditions, flat effects, spends. Each choice has an **Assigned Effects** field listing them **by name**, so name them something you will recognise.

The rule is worth stating plainly:

- An effect assigned to **no choice at all** belongs to the ability, and applies whichever mode you pick.
- An effect assigned to **one or more choices** applies only when one of those is picked.

So assignment is opt in. Adding a Choose effect to an existing ability changes nothing until you start naming effects in it.

If two effects on the same ability share a name, the sheet says so and marks the option, because an assignment genuinely cannot tell them apart. Rename one of them.

## What happens when the ability is used

You are asked before the usual ability window opens, so everything downstream already knows which mode you picked. If the ability carries more than one Choose effect, you are asked once for each.

Dismissing the question cancels the use entirely: no card, no rolls, nothing spent.

From there the pick is applied in four places:

- **The chat card** shows the choice's Story Text, Keywords, Distance and Target, and only the effects that apply.
- **The rolls**. Damage belonging to a mode you did not pick is not rolled at all, so it never reaches the card or the Target Damage panel. A choice with no power roll effects of its own does not make a power roll.
- **The ability window** hides a spend attached to another mode, and hides the damage type question when nothing that is still in play offers a choice of types.
- **The Target Damage panel** offers only the damage, forced movement and conditions that belong to the mode you picked.

Because the pick is recorded on the message itself, reloading or reopening the card shows the same thing, and everyone else sees what you saw.

## Worth knowing

**The four fields are the whole override surface.** There is no way for a choice to change the ability's characteristic, its resource cost, or anything else on the Details tab. If a mode needs something the four fields cannot say, author it as an effect and assign it to that choice. Practical Magic's Knockback mode, which uses Reason instead of Might, is built as a forced movement effect assigned to that one choice rather than as a characteristic override.

**Targeting follows the choice.** Range checks and target pickers see the choice's Distance and Target, not the ability's, so a mode that reaches 10 squares is checked at 10 squares even when the ability itself says Self.

## See also

- [Target Pickers](Target-Pickers) for how range and line of effect are judged once a choice is picked
- [Flat Effects](Flat-Effects) for the effect types a choice can assign
- [Visible Modifiers](Visible-Modifiers) for the pills that appear on the resulting damage
