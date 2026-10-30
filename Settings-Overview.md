# Settings Overview

Open **Settings > Configure Settings** and pick the **Draw Steel: Combat Tools** tab. The tab is grouped under four headers, **Abilities**, **Combat**, **Table and Interface** and **Module**. Each feature area has a **Configure** button that opens its own window, and a few simple settings sit on the tab itself.

Nearly every setting takes effect the moment you save it. The handful that cannot, because they are read while the module is starting up, carry a blue **Reload** badge beside their name, and saving one of those is the only time you are asked to reload. There are four.

For every setting with its default, see the [Settings Reference](Settings-Reference).

## Finding Your Way Around

- **Search.** Every window has a search box. It matches names and hints, and also finds settings in a window opened from this one. Foundry's own search on the tab reaches inside the windows too: matches show as chips under the window's button, and clicking one opens the window at that setting.
- **Section chips.** Longer windows are split into sections, with a chip for each under the search box. Click one to jump there.
- **Indents.** A setting that depends on another sits indented under it and greys out while that one is off.
- **Books icon.** The books icon beside a section or setting opens the wiki page about it.

---

## Abilities

### Ability Automation

Everything that happens when an ability is used. Its master switch needs a reload.

Sections: **Targeting** (the target picker, range enforcement, right click to cancel, distance lines), **Areas** (the Area Picker, its origin square, cover against areas, and placed templates), **Applying Results** (auto-apply, potency checks, target order, shorter buttons), **Roll Window** (the Alternative Ability Roll UI and where it opens), **Modifiers in Chat** (modifier pills and the **Modifier Editors**), **Damage Rules** (multipliers and extra damage of another type), and **Enrichers**.

At the bottom, **Class Features** opens a window of its own, with sections for **Maneuvers** (Aid Attack), **Censor**, **Tactician**, **Shadow**, **Null** and **Malice**. The Ability Automation switch turns all of those off too. **Seconds to Hold the Roll** for Judgement lives here; 0 means the roll is not held.

See [Target Pickers](Target-Pickers), [Visible Modifiers](Visible-Modifiers) and [Judgement](Judgement) for feature details.

### Flat Effects

The switch for flat effects, and the values a new flat effect starts with, under **Cost**, **Damage and Movement**, **Conditions**, **Resources and Healing** and **Cleanse**.

See [Flat Effects](Flat-Effects).

### Triggered Actions

The triggered action tracker: who it marks, and whether a creature needs a triggered ability on its sheet to be tracked.

See [Triggered Actions](Triggered-Actions).

The Abilities group also holds the Enhanced Abilities controls: the **Add Enhanced Abilities** button, when to prompt, keeping them current, and what to do on import.

---

## Combat

### Conditions & Damage

Frightened, Taunted, Bleeding, recurring damage and grabs. A **Status Icons** button at the top changes the icon for any status. Its master switch needs a reload.

Sections: **Chat Buttons**, **Conditions** (including **Allow Illegal Movement**), **Bleeding and Recurring Damage**, and **Grab**.

See [Damage & Conditions Panel](Damage-and-Conditions-Panel).

### Forced Movement

The forced movement engine and every rule it follows.

Sections: **Moving** (animation speed, auto path), **Confirmations** (falls, friendly fire, with **Allow Allies to Dodge** under Friendly Fire Confirmation), **Rules** (fall damage cap, corner cutting, wiggly lines, corpses, burrowing and flying), **Buttons**, and **Wall Builder**, which opens the Wall Builder's own settings.

See [Forced Movement](Overview).

The **Teleport Tool** switch sits on the tab right after this window.

### Stealth

Hiding, searching, cover and concealment. Its master switch needs a reload.

Sections: **Visuals**, **Hiding**, **Being Revealed**, **Observation**, and **Cover and Concealment**.

See [Stealth Overview](Stealth-Overview).

### Line of Effect

How line of effect is judged, and the peek house rule. This window has no master switch.

Sections: **Line of Effect** (True Line of Effect, Corner Precision, Everyone Knows Where Everyone Is, Grey Out What You Cannot See) and **Peek**.

See [Cover and Concealment](Cover-and-Concealment).

### Squad Tools

Everything for minion squads. Turning the **Squad Tools** switch off turns all of it off, Group Actions included.

Sections: **Group Actions** (squad targeting, which also needs Ability Targeting), **Squad Labels**, **Turns** (taking turns together and the subtle turn markers), **Squad HUD**, and **Damage Panels**.

See [Squad Targeting](Squad-Targeting) and [Squad Labels](Squad-Labels).

The **Complete Encounter Window** and **Engaging in Hostilities** settings sit on the tab at the end of this group.

---

## Death Tracker

Death Tracker is now a module of its own, with its own settings. See its [Settings Reference](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki/Settings-Reference).

---

## Table and Interface

### Party Tools

The party sheet Overview tab and the nudge to set a party up, with sections for **Languages** and **Ignored Picks**.

See [Party Tools](Party-Tools).

### Module Button Visibility

Choose which toolbar buttons appear: Forced Movement, Grab, Teleport, Damage & Conditions, and Wall Builder (Director only), or tuck them all into one Combat Toolbox button.

### Compatibility

Options for other modules you have installed. Each section shows only while its module is active:

- **DS Terrain Designer**: the High Ground edge, and whether a one square step up counts as a collision.
- **Health Estimate**: what it shows for minions in a squad during an encounter.

### Homebrew Options

A switch on the tab itself. Turn it on to show the settings for third party supplements and homebrew, such as Crossfade and the Null's No Speed Penalty While Grabbing in Class Features.

---

## Module

The **Install Macros** button, when to offer the sample macros, the online module news check, the **Settings Report** (a chat message, only to you, listing every setting that differs from its default), and **Debug Mode**.
