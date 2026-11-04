# Potency Checks

When an ability applies a condition with a potency, Combat Tools checks it against each target for you and marks the row **Affected** or **Resisted**.

> On Draw Steel 1.1, the check lives on the per-target rows of [Target Damage Integration](Target-Damage-Integration) and needs Draw Steel: Target Damage. This page describes that. On Draw Steel 1.2, each applied effect gets an **Applied Effect** row in its target's section that reads **Applies** or **Resisted**, whatever the Potency Checks setting. See [Target Sections](Target-Sections#the-applied-effect-row).

## The stamp

Every condition row with a potency gets a small stamp at the end of its button, worked out for that target and the tier they got:

- **Affected**, in green: the target's characteristic is lower than the potency, so the condition lands.
- **Resisted**, in grey: the target's characteristic is high enough, and the rest of the button fades so the row reads as one you can skip.

The check is the system's own potency check, so a bonus an effect gives the target against potencies is counted too. Conditions applied by [Flat Effects](Flat-Effects) with a potency get the same stamp. Once a row is applied, the stamp goes away.

Target Damage ends these buttons with the target's characteristic, such as **(P: 0)**. Combat Tools removes that, and the stamp's tooltip shows it in full instead.

## The tooltip

Hover the stamp to see how the verdict was reached:

- the condition's name, and whether the target is affected or resisted;
- the potency, with the original value beside it when a modifier changed it;
- the target's characteristic score, with any bonus against potencies shown beside it;
- one line comparing the two, such as "Presence of 0 is not lower than the potency of 0.";
- every modifier that changed the result, each with its reason.

The tooltip opens beside the pointer and moves out of the way of the chat message.

## Changing the result

The cog on a condition row can raise or lower the potency, make the condition always or never land, or have the target resist with a different characteristic. The stamp updates as soon as you add one. See [Effect Modifiers](Effect-Modifiers).

Draw Steel: Triggers adds these too, when a trigger changes the potency of an ability's effects.

## Applying what lands

**Potency Checks** (Ability Automation, Applying Results, Director's setting) has three choices:

| Choice | What happens |
|---|---|
| Off | No stamps and no checks. Rows with a potency are left for you to press. |
| Show | The default. Rows get their stamp, and you still press them yourself. |
| Show and Auto-Apply | **Apply All** and **Apply My Abilities Automatically** apply the conditions the target is affected by and skip the ones it resisted. |

With auto-apply, a condition waits while a triggered action is holding the damage, so a trigger that changes the potency gets its say before anything lands.

## Related Pages

- [Effect Modifiers](Effect-Modifiers)
- [Target Damage Integration](Target-Damage-Integration)
- [Target Sections](Target-Sections)
- [Visible Modifiers](Visible-Modifiers)
- [Settings Reference](Settings-Reference)
