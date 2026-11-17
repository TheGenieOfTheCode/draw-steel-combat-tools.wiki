# Grab System

Automates the whole grab: making the attempt, applying both sides of the condition, dragging the grabbed creature along when the grabber moves, repositioning it, and ending the grab when it should end.

> **Visual coming soon**

## The Grab Panel

Grabs are managed from the **Active Grabs** section of the [Damage & Conditions panel](Damage-and-Conditions-Panel). The **Grab** toolbar button opens that panel with the section already expanded.

Every active grab in the scene is listed there, with controls to reposition the grabbed creature or end the grab.

## Making a Grab

1. Select the grabbing token and target the creature you want to grab.
2. Use the Grab ability, or the grab macro from the compendium.
3. DSCT reads the result tier automatically.

On a tier 2 result the target gets a free strike first, and the grab waits in the panel for you to confirm or cancel it. On a tier 3 result the grab applies immediately.

You can also apply a grab directly from the panel, which skips the check entirely. That button can be restricted to the Director.

## The Grabbed Condition

The grabbed creature gets the system's own Grabbed condition, with the grabber recorded as its source, so the system's bane and anything else that reads the condition sees the grab. The grabber gets a **Grabber** effect that describes what holding a creature means and halves its speed when the creature it holds is the same size or larger.

Grabbed applied any other way becomes a full grab too: toggled on from the token HUD, applied by an ability's effect button or an apply [enricher](https://github.com/MetaMorphic-Digital/draw-steel/wiki/Enrichers), or carried by an item's effect. When the grabber is not already known, a picker asks you to click it, and cancelling the picker applies nothing.

Turning Grabbed off from the token HUD ends the grab.

## Size Restrictions

You can grab creatures of your size or smaller. If your Might is 2 or higher, you can instead grab creatures with a size up to your Might score.

Holding **Shift** bypasses the size check for a single grab, and the Director can be exempted from it permanently in settings.

## Grabbing More Than One Creature

By default a creature can hold one grab at a time. Three things can raise that limit, and the highest wins:

- **Traits and abilities.** A creature whose features include things like Several Arms, Four-Armed Martial Arts, Ribcage Chomp, or Multiple Tongues can hold the number that feature allows. Multilimb raises the cap by one per copy, and Growing Ferocity combined with Boren raises it once the hero's primary characteristic reaches 2.
- **An active effect.** Setting the flag `flags.draw-steel-combat-tools.maxGrabs` on an actor raises its cap directly, which is how you handle anything the trait list does not cover.
- **The ability being used.** An ability that grabs several targets at once raises the cap for that use, so a multi-target grab holds everything it caught.

When a creature is already at its limit, the grab is refused with a notice naming how many it can hold.

## While the Grab Is Active

The grabbed creature has speed 0, cannot be force moved by anything except the creature holding it, cannot use the Knockback maneuver, and takes a bane on abilities that do not target its grabber.

The grabber's speed is halved if the creature it is holding is the same size or larger.

When the grabber moves, the grabbed creature comes along automatically.

Two creatures can grab each other. Being grabbed doesn't make you let go of a creature you hold, so both grabs stay until one of them ends the usual way. With **Allow Illegal Movement** on, the one that moves drags the other along, and both grabs stay.

## Repositioning

The grabber can use a maneuver to move the grabbed creature to an unoccupied space next to itself. Use the reposition control on the grab's row in the panel, and pick the square through the usual [picker](Target-Pickers), which lights only the legal squares next to the grabber.

## Knockback Guard

A grabbed creature cannot be knocked back, because the grab is physically holding it in place. Forced movement aimed at it is refused, and the Director can override that for a single move with the **No Knockback Guard** toggle in the forced movement panel.

The creature holding it is the exception: a grabber can push, pull or slide the creature it has grabbed. If that leaves them no longer adjacent, the grab ends, and undoing the movement brings it back.

The reverse also matters: a grabber who is force moved away from the creature it holds loses the grab, since they are no longer adjacent.

## Ending a Grab

A grab ends when:

- The grabbed creature escapes with the Escape Grab maneuver
- Either creature teleports
- Forced movement separates them so they are no longer adjacent
- The grabber releases, which costs nothing
- Either token is defeated
- The grab is ended from the panel

Escape Grab takes a bane if the creature holding you is a larger size than you are. That bane appears by name in the roll dialog, with a line to the grabber. See [Visible Modifiers](Visible-Modifiers).

## Settings

| Setting | What It Does |
|---|---|
| Grab | Master toggle for grab automation |
| Show Grab Button | Show or hide the toolbar button |
| Status Icons | Change the icons for Grabbed and for the Grabber effect |
| Director Bypasses Size Check | Exempts the Director from size restrictions on grab and knockback |
| Restrict Automatic Grab Buttons to Director | Hides the check-skipping Apply Grab and End Grab buttons from players |
| Allow Illegal Movement | Lets tokens move even when a condition should prevent it, with a reminder instead of a block |

## Notes

- Grab state lives in active effects on the tokens, so it survives a reload. The in-memory tracking rebuilds itself when the canvas loads.
- Both sides of the grab carry the full rules text in their effect description, so players can read what applies to them.

## Related Pages

- [Damage & Conditions Panel](Damage-and-Conditions-Panel)
- [Visible Modifiers](Visible-Modifiers)
- [Push, Pull, and Slide](Push-Pull-Slide)
- [Teleport](Teleport)
- [Target Pickers](Target-Pickers)
- [Settings Reference](Settings-Reference)
