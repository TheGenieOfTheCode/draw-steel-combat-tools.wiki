# Draw Steel: Combat Tools

*Bringing the rules of Draw Steel to Foundry, one ability at a time.*

Draw Steel: Combat Tools (DSCT) is a Foundry VTT module that automates the fiddly parts of Draw Steel combat: forced movement, conditions, stealth, squads, and the bookkeeping behind a long list of individual abilities.

---

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/genieofthecode)

*If you like what I do, consider donating on Ko-fi. Thanks!*

---

## Quick Start

1. Install the module and enable it in your world.
2. Open **Settings > Module Settings > Draw Steel: Combat Tools** to configure which features are active.
3. Optionally, click **Install Macros** in the Module group of that same settings tab to add convenience macros to your macro bar.

Most features are enabled by default. Features you do not use can be disabled individually to keep the UI clean.

## The Combat Tools Family

Combat Tools is one of a small family of modules. Each works on its own, and they fit together when you use them side by side.

**[Draw Steel: Death Tracker](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki)** keeps track of who falls. Deaths are announced in chat with an undo, a squad loses the right minions, and the fallen stay where they fell. It used to be part of Combat Tools, and Combat Tools recommends it.

**[Draw Steel: Battle Log](https://github.com/TheGenieOfTheCode/draw-steel-battle-log/wiki)** draws each turn, round and fight into the chat log and folds away what's finished, and makes the chat messages match the dark theme. Combat Tools recommends it.

**[Draw Steel: CTLib](https://github.com/TheGenieOfTheCode/draw-steel-ctlib/wiki)** is the shared code the family is built on. Foundry installs it with Combat Tools, and there is nothing to set up.

## What Is Inside

**Movement**
Push, pull, and slide with a real path, collisions that deal damage, falls, and an undo for all of it. Build breakable walls out of glass, wood, stone, or metal and watch people go through them.
[Forced Movement](Overview) · [Collision Rules](Collision-Rules) · [Vertical Movement & Falls](Vertical-Movement-and-Falls) · [Wall Builder](Wall-Builder) · [Teleport](Teleport)

**Conditions**
One panel for damage and conditions, with the source tracked so you know where they came from. Grabs run themselves, including the parts everyone forgets.
[Damage & Conditions Panel](Damage-and-Conditions-Panel) · [Grab System](Grab-System) · [Frightened](Frightened) · [Taunted](Taunted) · [Bleeding](Bleeding)

**Abilities**
Every edge and bane shown by name, before and after the roll, with the source token a hover away. Pick targets on the canvas without distractions. Give abilities effects that don't rely on power rolls.
[Enhanced Abilities](Enhanced-Abilities) · [Visible Modifiers](Visible-Modifiers) · [Target Pickers](Target-Pickers) · [Flat Effects](Flat-Effects) · [Aid Attack](Aid-Attack) · [Judgement](Judgement) · [Mark](Mark)

**Stealth**
Hiding, searching, cover and concealment, with the one question a computer should not answer left to the Director. Low walls and furniture give cover without blocking the shot, and areas of smoke conceal the ground inside them.
[Stealth Overview](Stealth-Overview) · [Hiding and Searching](Hiding-and-Searching) · [The Observation Picker](Observation-Picker) · [Cover and Concealment](Cover-and-Concealment)

**Squads**
Keep track of squads effortlessly, from their labels and captains to their turns and targets.
[Squad Labels](Squad-Labels) · [Squad Targeting](Squad-Targeting) · [Squad Simultaneous Turns](Squad-Simultaneous-Turns) · [Floating Squad HUD](Squad-HUD)

**Reference**
[Settings Reference](Settings-Reference) · [Module API](Module-API) · [Macro Reference](Macro-Reference) · [Enrichers](Enrichers)

## Playing Well With Others

DSCT detects the modules you have and adapts to them, and the Compatibility settings only show sections for what is actually active.

On Draw Steel 1.1, **[Draw Steel: Target Damage](Target-Damage-Integration)** is recommended. DSCT puts its buttons into that module's per-target rows, including the chat half of [Visible Modifiers](Visible-Modifiers) and per-target [Flat Effects](Flat-Effects).

On Draw Steel 1.2, the system gives every target a section of its own, and DSCT works inside those. Leave Target Damage off there. See [Target Sections](Target-Sections).

DSCT also integrates with DS Terrain Designer, Tagger, Health Estimate, Draw Steel: Ability HUD, Draw Steel Plus, and others, with no configuration needed.

With [Draw Steel - Resources UI](https://foundryvtt.com/packages/draw-steel-resources-ui), its undo button on a gain someone clicked by hand also takes the resource back and deletes the gain's chat message, so the undo leaves nothing behind.

## Getting Help

Requests, bugs, and suggestions are welcome on the [issue tracker](https://github.com/TheGenieOfTheCode/draw-steel-combat-tools/issues).

If something here is wrong or out of date, that is worth an issue too.
