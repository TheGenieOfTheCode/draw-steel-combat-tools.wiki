# First Time Setup

## Requirements

DSCT requires **libWrapper**, **socketlib**, **Color Picker** and **[Draw Steel: CTLib](https://github.com/TheGenieOfTheCode/draw-steel-ctlib/wiki)**, and Foundry offers to install them alongside it. Most of what the module does patches something through libWrapper, and CTLib is the shared code the Combat Tools family is built on.

DSCT runs on Draw Steel 1.1 and 1.2. On Draw Steel 1.1, also install **[Draw Steel: Target Damage](Target-Damage-Integration)**: DSCT puts its per-target buttons and modifiers into that module's panel. On Draw Steel 1.2 the system has a section for each target of its own, so leave Target Damage off. See [Target Sections](Target-Sections).

Foundry 13 tables can stay on Combat Tools 1.2.8; it no longer gets fixes.

## Settings

Once the module is enabled in your world, open **Settings > Module Settings > Draw Steel: Combat Tools**. The tab is grouped under four headers, Abilities, Combat, Table and Interface, and Module, and each feature area opens its own settings window. See [Settings Overview](Settings-Overview). Most things are on by default, so the main task here is turning off anything you don't want and checking the options for what you do.

The **Module Button Visibility** submenu controls which toolbar buttons appear in the sidebar. If the default set is too cluttered, trim it down here. You can also enable the collapsible button group to tuck all four buttons under a single toggle.

## Macros

On first load, DSCT will ask if you want to install its macro compendium. Say yes. It adds a folder to your macros with a macro for every major feature, ready to drag onto your hotbar. If you skipped the prompt, click **Install Macros** in the Module group of the Combat Tools settings tab.

## Compatibility

If you have a supported third-party module installed, a **Compatibility** submenu appears in the settings automatically. Check it to see what integration options are available. Supported modules include:

- **DS Terrain Designer**
- **Health Estimate**
- **DS Token Override**

## Notes

- Most automations require the Director to be logged in to run.
- Individual features can be disabled without affecting anything else.
- Settings that require a reload will prompt you automatically when changed.
