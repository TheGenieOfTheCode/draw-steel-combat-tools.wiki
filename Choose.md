# Choose

Some abilities are really several abilities wearing one name. Practical Magic is the clearest example: one maneuver that either knocks a creature back, deals damage of a type you pick, or teleports you. The system has one set of details per ability, so all three modes have to share a single Distance, a single Target, and one block of prose describing all of it. Nothing downstream can tell them apart.

**Choose** is a special effect that lets one ability carry several mutually exclusive modes. You pick one, before the ability is used or once its roll is in, and everything after that follows the answer.

## Authoring one

Add a **Choose** special effect to the ability, then add a choice for each mode.

Every choice has a **Name**, which is what the button says when the ability gives you the choice, and then the same four fields the ability's own Details tab has:

| Field | What it does |
| --- | --- |
| Story Text | Replaces the ability's flavour line on the chat message |
| Keywords | Replaces the ability's keywords |
| Distance | Replaces the ability's distance, with the same sub-fields that distance type normally offers |
| Target | Replaces the ability's target |

**Anything you leave blank stays as the ability has it.** The dropdowns carry a literal *Same as ability* option at the top for exactly that. A choice that fills in nothing at all presents identically to the ability itself, which is what you want for a mode that only differs in its effects.

Each choice also has an **Icon**, shown beside its name when the ability asks, and a **Preview**, the line it shows in the ability's preview and stat block. With previews filled in, the preview lists the options under "Choose one of the following effects:".

Above the choices:

| Field | What it does |
| --- | --- |
| Choose ... of the following | How many choices are picked at once |
| When to Choose | **Before the Use** asks when the ability is used. **After the Roll** puts the options on the chat message once the result is in |
| On a Critical Hit | **Choose as Usual**, or **Every Option Applies** for lines like "on a critical hit, all four effects are chosen" |

### Assigning effects to a choice

The rest of an ability lives in its power roll effects and its other special effects: damage, forced movement, applied conditions, flat effects, spends. Each choice has an **Assigned Effects** field listing them **by name**, so name them something you will recognise.

- An effect assigned to **no choice at all** belongs to the ability, and applies whichever mode you pick.
- An effect assigned to **one or more choices** applies only when one of those is picked.

So assignment is opt in. Adding a Choose effect to an existing ability changes nothing until you start naming effects in it.

If two effects on the same ability share a name, the sheet shows them as [x2] and marks the option, because an assignment cannot tell them apart. Rename one of them.

## Before the Use

You are asked before the usual ability window opens, so everything downstream already knows which mode you picked. If the ability carries more than one Choose effect, you are asked once for each.

Dismissing the choice cancels the ability dialogue without anything spent.

From there the pick is applied in four places:

- **The chat message** shows the choice's Story Text, Keywords, Distance and Target, and only the effects that apply.
- **The rolls**. Damage belonging to a mode you did not pick is not rolled at all, so it never reaches the message or the target rows. A choice with no power roll effects of its own does not make a power roll.
- **The ability window** hides a spend attached to another mode, and hides the damage type question when nothing that is still in play offers a choice of types.
- **The Target Damage panel** offers only the damage, forced movement and conditions that belong to the mode you picked. On Draw Steel 1.2, each target's section does the same.

Because the pick is recorded on the message itself, reloading or reopening the message shows the same thing, and everyone else sees what you saw.

## After the Roll

The ability is used and rolled with nothing asked. The options then wait on the chat message: as buttons under "Choose one:" in the Target Damage panel (under the ability on Draw Steel 1.2), or as clickable lines in the ability's text where it has a `[[/choose]]` enricher. Only the chat message's owner can pick.

Once you pick, the chosen line stays with its enrichers working and the others disappear. The chat message, the rolls and the panel then follow the pick as they do for Before the Use.

A choice with its own Distance or Target can change who the ability catches. Its targets are gathered again from the ability's placed area, keeping only creatures that fit the choice's Target, and a cube area is resized to the choice's Distance. When the area is no longer on the scene, the targets you had stay. While a choice like this is waiting, the placed area stays on the scene.

With **On a Critical Hit** set to **Every Option Applies**, a critical hit skips the pick and every option applies.

With **Apply My Abilities Automatically** on, nothing is applied until the pick is made.

## Placing the options in the text

Write `[[/choose]]` in one of the ability's effect texts to list its options there, one line per choice, using each choice's Preview. With a name, like `[[/choose Mode]]`, it lists that Choose effect when the ability has more than one. A label in braces replaces the "Choose one of the following effects:" heading.

In a chat message, the list shrinks to the picked line once a choice is made. For After the Roll, the lines are what you click.

## Worth knowing

**The four fields are the whole override surface.** There is no way for a choice to change the ability's characteristic, its resource cost, or anything else on the Details tab. If a mode needs something else, try setting it elsewhere. For example, Practical Magic's Knockback mode can use Reason when Reason is set as the ability's characteristic.

**Targeting follows the choice.** Range checks and target pickers see the choice's Distance and Target, not the ability's, so a mode that reaches 10 squares is checked at 10 squares even when the ability itself says Self.

**Macros can answer ahead of time.** `api.presetChoose(ability, picks)` answers an ability's Choose prompt before it is used, see [Module API](Module-API#ability-automation).

## See also

- [Target Pickers](Target-Pickers) for how range and line of effect are judged once a choice is picked
- [Flat Effects](Flat-Effects) for the effect types a choice can assign
- [Enrichers](Enrichers#choose) for the `[[/choose]]` enricher
- [Visible Modifiers](Visible-Modifiers) for the pills that appear on the resulting damage
