# Target Pickers

Whenever DSCT needs you to choose something on the canvas, a token, a square, a target for an ability, it uses the same picker. The rest of the interface gets out of the way, the scene dims, and only the things you can actually pick stay lit.

> **Visual coming soon**

## The Picker Overlay

Every DSCT picker shares one piece of chrome, so choosing a teleport square feels the same as choosing who dies.

- **The interface hides.** Every window, sidebar, and toolbar disappears, including those belonging to other modules. Only the scene remains.
- **The scene dims.** A dark layer covers the map, with holes punched through it for the things you can pick. Everything you cannot pick fades into the dark.
- **A bar appears at the top.** It names what you are doing, shows a running status such as how many targets you have chosen, and carries Confirm and Cancel buttons.
- **The camera frames the choice.** The view pans to fit the available options, without zooming past its starting scale, and pans back when you are done.

Because the normal interface is hidden, warnings during a pick appear in the bar itself, flashing orange and shaking.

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

Both are colored by the token's disposition, so friendly, neutral, and hostile read at a glance, and party tokens use the party color. A picker can mark in its own color instead: the hover arrows in squad targeting are light blue, and the colored squad picker marks each squad in its own color.

## Ability Targeting

The largest use of the system. When you use an ability that needs targets, DSCT stops the roll dialog from opening, asks you to pick, and then reopens the dialog with those targets already set.

It works out which tokens are legal for you, taking into account:

- **The ability's target type**, whether it wants creatures, allies, enemies, objects, or yourself
- **The ability's range**, so tokens too far away are not offered
- **Line of sight**, sampled at several points across each token's footprint, so a creature mostly behind a wall still counts if any part of it is visible

The picker does not appear at all if you have already targeted something manually. If you targeted fewer tokens than the ability allows and more valid ones exist, you get a quiet reminder rather than an interruption.

### How line of sight is judged

DSCT draws its own sight lines, but each one is checked by Foundry's own collision test, the same one that decides what your token can see. So anything that blocks vision blocks targeting: walls, one-way walls from the correct side, and whatever else the scene contributes. Open doors, broken walls, and walls set to let sight through do not block.

The important part is that it does not draw **one** line. Checking centre to centre would call a dragon hidden because the middle of it happened to sit behind a pillar. Instead DSCT covers the whole creature. For every square it occupies, five points are aimed at: the middle of the square and its four corners, pulled slightly inwards so a creature standing flush against a wall is not blocked by the wall it is leaning on.

All of those lines start at the centre of the creature doing the looking. A Medium creature is checked with 5 lines. A Large one, filling four squares, gets 20.

### True Line of Effect

There is a setting, off by default, that swaps the rule above for the one the book actually describes.

Draw Steel does not talk about line of sight for targeting, it talks about **line of effect** (*Heroes* p. 76):

> To target a creature or object with an ability or other effect, a creature must have line of effect to that target. If any solid object, such as a wall or pillar, completely blocks the target from the creature, then the creature doesn’t have line of effect.

The test the book gives for judging it is a corner to corner one:

> If you're not sure whether you have line of effect to a target, imagine drawing a straight line from any corner of the space you occupy on an encounter map to any corner of a space the target occupies. If one or more corners of your space connect to any corner of the target's space with no obstruction in between, you have line of effect to the target.

The book also leaves flimsy obstructions, a glass window or a linen curtain, to the Director's discretion, and they may simply break when something is used through them. DSCT cannot make that judgement for you: it follows whatever the walls on the scene say, so a curtain you want ignored should be a wall that does not block sight.

With the setting on, the module changes the rule in two ways at once.

First, the lines are matched up corner to corner: your top left looks at their top left, your top right at their top right, your centre at their centre. Nothing fires from a single point in the middle of you, so leaning out from behind cover works, because the edge of you with a clear view is the edge doing the looking. If you take up more than one square, you look from the corners of your whole space rather than of one square inside it.

Second, the same rule is pushed into Foundry's own vision, so it is not just targeting that changes. Creatures are seen at their corners as well as their centre, they see from their corners, and the fog is built by sweeping from all five points and merging the results.

It is closer to how Draw Steel describes line of effect, and it is heavier: five sight sweeps per creature with vision, every time vision is rebuilt. It also has one visual quirk. A vision shape cannot contain holes, so a pocket that none of your corners can see, such as the far side of a narrow pillar standing between them, is revealed rather than cut out.

**If even one of those lines gets through, you can see it.** That is generous on purpose: catching a sliver of an ogre round a corner is enough to target it. Sight is only broken when every single line is stopped.

Because the check is Foundry's own, what the picker allows and what your token can see never drift apart. If you can see a creature, you can target it.

If the ability carries a [Choose](Choose) effect, the range and target checked here are the ones belonging to the mode you picked, not the ability's own.

To watch this happen, run the **DSCT: Show Line of Effect** macro with a token selected and something targeted. It draws every line the module tests, marks an X wherever a line hits a wall and fades it out beyond that point, and reports how many got through.

### Strikes

Abilities with the strike keyword never offer you as a target, and allies are kept out of the automatic selection. You can still pick an ally deliberately, in which case they are highlighted in orange rather than blue, and confirming warns you before it goes through.

### Objects and the Dead

Abilities that target objects need to see defeated tokens, so the picker reveals them for the duration of the choice and hides them again afterwards.

## When There Is Only One Answer

If exactly one target is legal when the picker opens, it starts already chosen. The confirm button lights up, so Enter takes it, and clicking the target again deselects it as usual. That way turning **Auto-Confirm Target Selection** off does not mean clicking the obvious answer every time.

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
| Squad assignment | Assigning minions to targets for a group action |
| Wall builder | Choosing a square, with the panel kept visible |

Template and area placement deliberately use Foundry's own tools rather than this system. [Death Tracker](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki) brings its own pickers, for choosing who dies and who comes back, in the same style.

## Settings

| Setting | What It Does |
|---|---|
| Ability Targeting | Shows the target picker before the roll dialog. Turn it off to set targets manually |
| Always Re-Pick Targets | Clears an existing selection when an ability resolves, so the picker always opens |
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

The overlay is a singleton, so only one picker can be running at a time. It comes from [CTLib](https://github.com/TheGenieOfTheCode/draw-steel-ctlib/wiki/Pickers), which documents it in full and offers it to modules that do not depend on Combat Tools.

## Notes

- `api.cleanupPixi()` tears down any picker left on screen, which is the escape hatch if one ever gets stuck.
- Only the ability targeting picker sits behind the Ability Automation master toggle. The other pickers belong to the features that call them, and follow those settings instead.

## Related Pages

- [Visible Modifiers](Visible-Modifiers)
- [Damage & Conditions Panel](Damage-and-Conditions-Panel)
- [Teleport](Teleport)
- [Module API](Module-API)
- [Settings Reference](Settings-Reference)
