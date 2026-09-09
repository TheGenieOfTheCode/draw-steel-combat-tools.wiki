# Target Pickers

Whenever DSCT needs you to choose something on the canvas, a token, a square, a target for an ability, it uses the same picker. The rest of the interface gets out of the way, the scene dims, and only the things you can actually pick stay lit.

> **Visual coming soon**

## The Picker Overlay

Every DSCT picker shares one piece of chrome, so choosing a teleport square feels the same as choosing who dies.

- **The interface hides.** Every window, sidebar, and toolbar disappears, including those belonging to other modules. Only the scene remains.
- **The scene dims.** A dark layer covers the map, with holes punched through it for the things you can pick. Everything you cannot pick fades into the dark.
- **A bar appears at the top.** It names what you are doing, shows a running status such as how many targets you have chosen, and carries Confirm and Cancel buttons.
- **The camera frames the choice.** The view pans to fit the available options, without zooming past its starting scale, and pans back when you are done.

Because the normal interface is hidden, warnings during a pick appear in the bar itself, flashing orange and shaking rather than arriving as a notification you would never see.

## Controls

| Input | What it does |
|---|---|
| Left click | Select or deselect |
| Enter | Confirm |
| Escape | Cancel |
| Right click | Cancel, if Cancel Pickers on Right Click is enabled |
| Eye button | Bring the rest of the interface back, on pickers that offer it |

When the picker has enough to work with, the bar takes on a green glow and the Confirm button pulses.

## Markers

The token you are hovering gets four pulsing triangles pointing at it from the sides. Tokens you have selected get static corner marks in the style Foundry uses for its own targets.

Both are colored by the token's disposition, so friendly, neutral, and hostile read at a glance, and party tokens use the party color.

The death pickers are the exception. They use no markers at all, because the X marks already carry the selection.

## Ability Targeting

The largest use of the system. When you use an ability that needs targets, DSCT stops the roll dialog from opening, asks you to pick, and then reopens the dialog with those targets already set.

It works out which tokens are legal for you, taking into account:

- **The ability's target type**, whether it wants creatures, allies, enemies, objects, or yourself
- **The ability's range**, so tokens too far away are not offered
- **Line of sight**, sampled at several points across each token's footprint, so a creature mostly behind a wall still counts if any part of it is visible

The picker does not appear at all if you have already targeted something manually. If you targeted fewer tokens than the ability allows and more valid ones exist, you get a quiet reminder rather than an interruption.

### Strikes

Abilities with the strike keyword never offer you as a target, and allies are kept out of the automatic selection. You can still pick an ally deliberately, in which case they are highlighted in orange rather than blue, and confirming warns you before it goes through.

### Objects and the Dead

Abilities that target objects need to see defeated tokens, so the picker reveals them for the duration of the choice and hides them again afterwards.

## Skipping the Picker

**Auto-Confirm Target Selection** does two things. Once you have selected as many targets as the ability allows, it confirms for you without waiting for Enter. It also skips the picker entirely when the choice is not really a choice.

For a normal ability, that means the number of valid targets is at or below what the ability can hit, so everything gets targeted. For a strike, it is a little smarter:

- If there are enemies in reach and no more than the ability can hit, they are chosen
- If there are no enemies and exactly one ally, that ally is chosen
- If there is nobody else at all, you are chosen

Turn the setting off if you would rather confirm every pick by hand.

## Where Else Pickers Appear

The same chrome is used throughout the module:

| Picker | Used for |
|---|---|
| Pick a Token | Choosing a source token in the [Damage & Conditions](Damage-and-Conditions-Panel) and [Teleport](Teleport) panels |
| Pick Targets | Choosing any number of tokens, used by panels and squad flows |
| Teleport | Choosing a destination square, with the hover square filling in the teleport's color |
| Pick a Square | Landing spots for falls and other displacements |
| Reposition | Choosing a square next to a grabber for the token they are holding |
| Forced movement path | Choosing each step of a movement, with the lit region shrinking as distance is spent |
| Death Picker | [Power Word: Kill](Power-Word-Kill) and manual minion death assignment |
| Raise Dead | Choosing who comes back |
| Squad assignment | Assigning minions to targets for a group action |
| Wall builder | Choosing a square, with the panel kept visible |

Template and area placement deliberately use Foundry's own tools rather than this system.

## Settings

| Setting | What It Does |
|---|---|
| Ability Targeting | Shows the target picker before the roll dialog. Turn it off to set targets manually |
| Auto-Confirm Target Selection | Confirms once enough targets are chosen, and skips the picker when there is no real choice |
| Enforce Ability Range | Stops the roll dialog opening when a target is out of range |
| Director Bypasses Range Enforcement | Exempts the Director from that check |
| Cancel Pickers on Right Click | Right-clicking the canvas cancels any active picker |

## For Module Developers

The overlay is exposed so other modules can use the same chrome:

| Function | Description |
|---|---|
| `api.pickerOverlay.begin(options)` | Start the overlay, returning a handle with `setStatus`, `flashWarning`, `setTokens`, `setHoleRects`, `setReady`, and `end` |
| `api.pickerOverlay.end(focus)` | End the overlay, optionally panning to a world point instead of back to where you started |

Useful options include `title`, `status`, `tokens`, and `holeRects`. Set `dim` to false for the bar without the darkened scene, `hideUi` to false to leave the interface in place, `uiToggle` to offer the eye button, and pass `onConfirm` and `onCancel` for the bar buttons. Give any element of your own the `dsct-picker-exempt` class to keep it visible while the rest of the interface is hidden.

The overlay is a singleton, so only one picker can be running at a time.

## Notes

- `api.cleanupPixi()` tears down any picker left on screen, which is the escape hatch if one ever gets stuck.
- Only the ability targeting picker sits behind the Ability Automation master toggle. The other pickers belong to the features that call them, and follow those settings instead.

## Related Pages

- [Visible Modifiers](Visible-Modifiers)
- [Damage & Conditions Panel](Damage-and-Conditions-Panel)
- [Teleport](Teleport)
- [Power Word: Kill](Power-Word-Kill)
- [Raise Dead](Raise-Dead)
- [Module API](Module-API)
- [Settings Reference](Settings-Reference)
