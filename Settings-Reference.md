# Settings Reference

Every DSCT setting, in the order it appears on screen. Open **Settings > Configure Settings** and pick the **Draw Steel: Combat Tools** tab. The tab is grouped under four headers, **Abilities**, **Combat**, **Table and Interface** and **Module**, and most feature areas open as a window of their own. This page follows the same order: the tab first, then each window in the order its button sits on the tab.

Most windows start with a master switch. Turning that off disables everything under it without discarding your other choices.

Inside a window, a setting that depends on another sits indented under it and greys out while that one is off. The tables below list each one straight after the setting it sits under.

A setting that only takes effect after a reload carries a blue **Reload** badge. There are four: the Ability Automation and Conditions master switches, the Draw Steel Stealth master switch, and Super Compact Enrichers. Everything else applies as soon as you save, and saving a window only asks you to reload when one of those four actually changed.

DSCT requires **libWrapper**, **socketlib**, **Color Picker** and **Draw Steel: CTLib**, and Foundry installs them with it. A great deal of the module works by patching Foundry and the system through libWrapper, so nothing here is written as though it might be missing.

On Draw Steel 1.1, **Draw Steel: Target Damage** is recommended, and several settings below change its panel. On Draw Steel 1.2, leave it off: the system gives every target a section of its own, and those settings do nothing. See [Target Sections](Target-Sections).

## Finding a Setting

- Every window has a search box at the top. It matches setting names and hints, and finds settings inside a window opened from this one too, listed as chips under that window's button.
- A window with four or more sections shows a chip for each one under the search box. Click a chip to jump to that section.
- A books icon beside a section header or a setting opens the wiki page about it.
- Foundry's own search on the Configure Settings tab also finds settings inside the windows. They show as chips under the window's button, and clicking one opens the window at that setting.

---

## The Combat Tools Tab

These sit directly on the tab. A row marked (window) or (button) opens something rather than holding a value.

### Abilities

| Setting | Default | What It Does |
|---|---|---|
| Ability Automation Settings | (window) | Targeting, areas, applying results, the roll window, modifiers in chat, damage rules and enrichers, with class features in a window of their own. See [Ability Automation](#ability-automation). |
| Flat Effects Settings | (window) | See [Flat Effects](#flat-effects). |
| Triggered Actions Settings | (window) | See [Triggered Actions](#triggered-actions). |
| Add Enhanced Abilities | (button) | Adds every ability from the DSCT: Enhanced Abilities compendium to every actor in the world that does not already have it. Hide and Search gather the scattered stealth rules into one action each. |
| Enhanced Abilities Prompt | Ask on Every Initialization | When to offer adding the Enhanced Abilities compendium (Hide, Search, and more to come) to every actor in the world. |
| Keep Enhanced Abilities Current | Off | On every load, and for every actor created, adds the Enhanced Abilities an actor is missing and brings older copies up to date. Answering the prompt sets this; switch it off here. |
| Overwrite On Import | Ask the First Time | What to do when you import something the Combat Tools compendiums carry an enhanced version of. Asking lists what would be overwritten before anything is written. |

### Combat

| Setting | Default | What It Does |
|---|---|---|
| Conditions & Damage | (window) | Frightened, taunted, bleeding, grabs, and damage that hits an area. See Conditions & Damage below. |
| Forced Movement Settings | (window) | How forced movement animates, the prompt before hitting an ally, the rules it follows, and who may change a move. See [Forced Movement](#forced-movement). |
| Teleport Tool | On | Teleporting a controlled token across the map: the toolbar button, and a Teleport button on any ability that teleports. |
| Stealth | (window) | See [Stealth](#stealth). |
| Line of Effect | (window) | Corner to corner line of effect, who shows through the fog, and peeking around corners. See [Line of Effect](#line-of-effect). |
| Squad Tools Settings | (window) | Group actions, squad labels, turns taken together, the squad HUD and squads in damage panels. See [Squad Tools](#squad-tools). |
| Complete Encounter Window | Show It (System Default) | The system asks about victories and resets whenever a combat ends. Accepting answers it with its defaults (1 victory, temporary Stamina, heroic resources and surges reset) without showing it; skipping closes it and applies nothing. |
| Engaging in Hostilities | On | When combat starts or an NPC joins it, neutral NPCs turn Hostile and Noncombatants turn Neutral, so rules that look for enemies, like the bane on a ranged strike next to an enemy, count the right tokens. The Director gets a whisper with each changed token's portrait; click one to switch it back. Secret tokens are left alone and named in the whisper. |

### Table and Interface

| Setting | Default | What It Does |
|---|---|---|
| Party Tools | (window) | See [Party Tools](#party-tools). |
| Module Button Visibility | (window) | See [Module Button Visibility](#module-button-visibility). |
| Compatibility | (window) | See [Compatibility](#compatibility). |
| Homebrew Options | Off | Show the settings for third party supplements and homebrew, such as the Null and Shadow options in Class Features. |

### Module

| Setting | Default | What It Does |
|---|---|---|
| Install API Macros | (button) | Creates a folder of ready-to-use macros for every module API function in your Macros sidebar. |
| Sample Macro Import Prompt | Ask on Every Initialization | When to offer the Director the sample macros on load. |
| Check Online for Module News | On | Fetch the latest list of recommended modules from the Combat Tools page when the world opens. Off, only the list that came with this version is used. |
| Settings Report | (button) | Posts a chat message, only to you, listing every setting you can change that differs from its default, with buttons to restore them. |
| Debug Mode | Off | Print detailed messages to the browser console, for chasing down a problem with the module. |

---

## Ability Automation

| Setting | Default | What It Does |
|---|---|---|
| Ability Automation | On | Help with abilities: picking targets, checking distance, class features and their reminders. Turn this off and none of the settings below do anything, nor anything in the Class Features window. **Reload.** |

### Targeting

| Setting | Default | What It Does |
|---|---|---|
| Ability Targeting | On | Ask you to pick an ability’s targets on the map before the roll window opens. Turn it off if you would rather target by hand first. |
| Always Re-Pick Targets | Off | Clear whatever you had targeted before an ability resolves, so you are always asked to pick again. Update Targets on a chat message asks again too. |
| Auto-Confirm Target Selection | Off | Confirm as soon as you have picked as many targets as the ability allows, with no need to press Enter. When there are no more valid targets than it allows, they are picked for you. |
| Enforce Ability Range | On | Only let an ability, a grab or forced movement reach as far as its distance allows. With this off, a target out of range can still be chosen. |
| Director Bypasses Range Enforcement | Off | The Director is never held to an ability’s distance, when targeting, grabbing or forcing movement. |
| Cancel Pickers on Right Click | Off | Right-click on the map to cancel whatever this module is asking you to pick. Everyone sets their own. |
| Distance Lines to Targets | On | While you have one token selected, a dashed line in your own colour runs to each creature you target, with the distance in squares. Everyone sets their own. |

### Areas

| Setting | Default | What It Does |
|---|---|---|
| Area Picker | On | Before the roll window, place an ability's burst, cube or line on the map and see who it catches. Turn it off to place areas yourself after the roll. Greyed out while Ability Targeting is off. |
| Line Turn Step | 5° | How far each Shift + scroll turns a line when the Area Picker opens. The Turn button changes it for that pick. Everyone sets their own. |
| Origin Square | Automatic | Automatic uses the square of the area nearest you that you have line of effect to. Manual has you click that square first, then place the area around it. Everyone sets their own. |
| Origin Square for Everyone | Players Choose | Let each person choose Automatic or Manual for themselves, or set one for the whole table. |
| Area Cover From | The Caster | Whether cover against an area ability is judged from the caster, as written, or from the area's origin square, which many tables read as the intent. |
| Players Can Exclude Area Targets | Off | Players can click a creature in an area they place to leave it out, even if the area would hit it. The Director always can. |
| Configure Ability Templates | On | Adds a Configure Template button to abilities with an area, to set its colour, visibility and region behaviours once for every use. Players can set up their own. |
| Clear Placed Areas | On | Clear an ability's area off the map at the end of the turn, or after the time below if that comes first. Ongoing abilities keep theirs until their chosen moment, auras until the encounter ends. |
| Seconds Before Clearing | 5 | How long a placed area stays before it is cleared, when the ability is not marked Ongoing. The end of the turn still clears it sooner. |

### Applying Results

These work on Target Damage's panel, on Draw Steel 1.1. On Draw Steel 1.2, each target's section shows its own potency verdict, see [Target Sections](Target-Sections).

| Setting | Default | What It Does |
|---|---|---|
| Apply My Abilities Automatically | Off | When you use one of your own abilities on targets, apply everything as soon as the result is in, one effect at a time. Grabs, teleports and pushes without Auto stay manual. For the Director, that is every creature no online player owns. Everyone sets their own. |
| Potency Checks | Show | Checks each condition with a potency against the target and marks it Affected or Resisted. With auto-apply, conditions the target is affected by are applied too and resisted ones are skipped. |
| Sort Targets Nearest First | All Abilities | List the targets on a chat message from nearest to farthest from the creature using the ability, so Apply All and Auto Apply resolve the nearest first. Elsewhere they keep the order you targeted them in. |
| Shorter Apply Buttons | On | Buttons on Target Damage rows drop the word Apply, so Apply 5 Fire Damage reads 5 Fire Damage. Applied rows keep their wording. Everyone sets their own. |

### Roll Window

| Setting | Default | What It Does |
|---|---|---|
| Alternative Ability Roll UI | On | A different roll window that lists every bane and edge by name, and often where it came from. It also offers the situational banes and edges the rules describe but nothing tracks for you, ready to tick on. |
| Roll Windows Stay Out of the Way | On | When a roll window opens, it moves off the creatures taking their turn and the ability's targets, staying as close to the middle of the screen as it can and clear of the sidebar, chat and other windows. It only moves when it opens. Everyone sets their own. |

### Modifiers in Chat

| Setting | Default | What It Does |
|---|---|---|
| Power Roll Modifiers in Chat | On | Lists each target’s banes and edges by name under the roll result in chat. Rolls made in the Alternative Ability Roll UI keep their names and sources, and a later edit to a roll is listed too and can be taken off again. |
| Compact Modifier Pills | Off | Modifier pills in chat messages shrink to their amount and show their full detail on hover. Everyone sets their own. With Draw Steel: Battle Log active, this setting lives in Battle Log's settings instead, and your choice carries over. |
| Modifier Editors | On | Replaces the edit roll and edit damage windows on an ability in chat with compact editors in the Alternative Ability Roll UI style. What you add is listed under the roll or the damage and can be taken off again. |
| Cog Opens Add Modifier Directly | On | The cog on a damage or power roll row goes straight to adding one modifier, instead of opening the editor first. Hold Shift while clicking it for the full editor. |
| Modified Marker on Results | On | When modifiers changed a result, the target's name is underlined. Hover the name or picture to list the modifiers by section. Draw Steel 1.2. Everyone sets their own. |

### Damage Rules

| Setting | Default | What It Does |
|---|---|---|
| Damage Multiplier Override | On | Half and Double damage always apply last, after bonuses, penalties and Surges, whatever order they were added in. |
| No Multiplier Stacking | Off | A second Half, or a second Double, has no effect and shows dimmed. |
| Extra Damage of Another Type | Its Own Hit | When a surge or a trigger adds damage of a different type, it can land as its own hit with that type's immunity and weakness, or turn the whole damage into that type. The rules don't settle this yet. |

### Enrichers

| Setting | Default | What It Does |
|---|---|---|
| Advanced Enrichers | On | [Enrichers](https://github.com/MetaMorphic-Digital/draw-steel/wiki/Enrichers) in chat messages keep their own targets, roll once when the message posts, and apply straight from the text, with modifiers per target. |
| Post Roll Messages | Off | When an advanced enricher rolls, also post the system's separate roll chat message. Off, the roll and its results live only on the original message. |
| Super Compact Enrichers | Off | Enrichers show an icon and a number instead of words, like an arrow and 2 for Push 2. The tooltip still has every detail. Only changes what you see. Everyone sets their own. **Reload.** |
| Replace Apply Enrichers in Ability Text | Off | Turn the apply enrichers written into an ability’s description into plain text, and offer this module’s own buttons instead. Advanced Enrichers already handle these, so this is only useful with them off. |

### Class Features

| Setting | Default | What It Does |
|---|---|---|
| Class Features | (window) | Aid Attack, Judgement, Mark, the Shadow's and the Null's features, and Abyssal Evolution. See [Class Features](#class-features-1). |

---

## Class Features

Opened from the button at the bottom of the Ability Automation window. It has no switch of its own: the **Ability Automation** switch turns everything here off.

While Draw Steel: Triggers is active with its Feature Triggers setting on, **Judgement** and **Mark** are switched off and greyed out here, with a note that Triggers handles them.

### Maneuvers

| Setting | Default | What It Does |
|---|---|---|
| Aid Attack | On | Adds an Aid Attack button to the Aid Attack chat message. It marks the enemy you targeted so the next ally ability roll against them has an edge, and clears the mark once someone rolls against them or combat ends. |
| Aid Attack Effect Icon | icons/skills/social/diplomacy-handshake-blue.webp | Icon shown on a creature that has been aided. |

### Censor

| Setting | Default | What It Does |
|---|---|---|
| Judgement | On | Adds a button to the Judgement chat message to judge your target, then follows the judged creature: a reminder in chat each time Judgement can be used, and a prompt to judge someone new when the judged creature falls. |
| Judged Effect Icon | icons/magic/death/skull-humanoid-white-red.webp | Icon shown on a judged creature. |
| Seconds to Hold the Roll | 10 | When a judged creature makes a power roll, its roll buttons wait this long so the Censor can impose the bane or decline. 0 lets the roll go at once. |
| Purifying Fire | On | Adds an Apply Fire Damage button beside holy damage when the acting hero has Purifying Fire, so the damage can be dealt as fire and set off a target’s weakness to it. |

### Tactician

| Setting | Default | What It Does |
|---|---|---|
| Mark | On | Adds an Apply Mark button to every chat message that can mark, and prompts the Tactician to mark someone new within 10 squares when the marked creature falls. Knows which marks replace an earlier one and which do not. |
| Marked Effect Icon | icons/skills/targeting/crosshair-pointed-orange.webp | Icon shown on a marked creature. |

### Shadow

| Setting | Default | What It Does |
|---|---|---|
| Hesitation Is Weakness | On | Posts a chat notice with a Start Turn button when another hero’s turn ends and Hesitation Is Weakness can be used. Steps aside while Draw Steel: Triggers is handling turn changes. |
| I'm No Threat | On | Adds a button to the I'm No Threat chat message for choosing what the illusion looks like. The token takes that look until the Shadow makes a strike. |
| I'm No Threat Animals | (window) | Edit the animals a Shadow can disguise themselves as in the I'm No Threat panel. See [I'm No Threat Animals](#im-no-threat-animals). |
| I'm No Threat Effect Icon | icons/creatures/mammals/humanoid-fox-cat-archer.webp | Icon shown on a creature hidden behind an I'm No Threat illusion. |
| Crossfade | On | Adds the edge to a power roll when Crossfade applies, and posts a Disengage reminder in chat. Homebrew from SurfingBird’s (bendking) Shadow Reshade. Only shown with Homebrew Options on. |

### Null

| Setting | Default | What It Does |
|---|---|---|
| Psionic Martial Arts Size Check | On | A hero with Psionic Martial Arts uses Intuition instead of Might to work out whether they can grab a creature bigger than they are. Needs Conditions turned on. |
| No Speed Penalty While Grabbing | Off | A hero with Psionic Martial Arts keeps their full speed while grabbing a creature their own size or larger. Homebrew from Matte’s Null Unbroken. Only shown with Homebrew Options on. |

### Malice

| Setting | Default | What It Does |
|---|---|---|
| Abyssal Evolution | On | Adds a button to the Abyssal Evolution chat message for turning an abyssal minion into a horde creature of the same level. |

---

## I'm No Threat Animals

Opened from the button in the Shadow section of the Class Features window. It lists the animal forms offered when disguising with I'm No Threat, with **Add Animal** to add one and a button on each row to remove it. See [I'm No Threat](Im-No-Threat).

---

## Flat Effects

New flat effects start with these values.

| Setting | Default | What It Does |
|---|---|---|
| Flat Effects | On | Effects on an ability that happen however the power roll turns out. Turn this off and none of the settings below do anything, and no flat effect buttons appear in chat. Anything already set up on an ability is left untouched. |

### Cost

| Setting | Default | What It Does |
|---|---|---|
| Spend Resource On By Default | Off | A new flat effect starts with Spend Resource already ticked. |
| Default Spend Cost | 1 | What a new flat effect costs to use, when Spend Resource is ticked. |

### Damage and Movement

| Setting | Default | What It Does |
|---|---|---|
| Default Damage Formula | 2 + @chr | The damage a new flat damage effect starts with. |
| Default Damage Type | Untyped | The damage type a new flat damage effect starts with. |
| Default Movement Type | Push | Whether a new flat forced movement effect starts as a push, a pull or a slide. |
| Default Distance | 1 | How many squares a new flat forced movement effect starts out moving a creature. |

### Conditions

| Setting | Default | What It Does |
|---|---|---|
| Default Potency Strength | Average | The potency a new flat condition effect starts at. |
| Default End Condition | Default | When a condition from a new flat effect ends: the end of a turn, a save, or the end of the encounter. |

### Resources and Healing

| Setting | Default | What It Does |
|---|---|---|
| Default Resource Type | surge | Which resource a new flat resource effect gives, a Surge for instance. |
| Default Resource Amount | 1 | How much of it a new flat resource effect gives. |
| Default Heal Amount Type | Recovery Value | Whether a new flat heal effect starts from the target’s recovery value or from a formula you write. |
| Temporary Stamina By Default | Off | A new flat heal effect starts out granting temporary Stamina instead of healing. |

### Cleanse

| Setting | Default | What It Does |
|---|---|---|
| Repeatable Cleanse By Default | Off | A new flat cleanse effect starts with Repeatable already ticked. |

---

## Triggered Actions

| Setting | Default | What It Does |
|---|---|---|
| Triggered Action Tracker | On | Mark combatants with an Unspent Triggered Action when combat starts, take the mark away when they use a triggered action, and give it back at the start of each round. |
| Triggered Action Tracker Targets | All Combatants | Who is marked when combat starts. |
| Only Track Combatants With Triggered Abilities | On | Only mark a creature that actually has a triggered ability on its sheet. |

---

## Conditions & Damage

| Setting | Default | What It Does |
|---|---|---|
| Conditions | On | Handle frightened, taunted, bleeding, grabs and area damage for you, and ask who caused a frightened, taunted or grabbed creature. Turn this off and none of the settings below do anything. **Reload.** |
| Status Icons | (window) | Every status and its icon in one place. Click one to pick a new image. |

### Chat Buttons

| Setting | Default | What It Does |
|---|---|---|
| Effect Buttons Follow Your Target | On | Effect buttons in chat apply to the creature you have targeted rather than the one you have selected, and players can use them on creatures they do not own while the Director is online. |
| Damage Buttons Follow Your Target | On | Damage buttons in chat apply to the creatures you have targeted rather than the ones you have selected, and players can use them on creatures they do not own while the Director is online. |
| Area Damage Automation | On | Name the damage buttons on area abilities, and stop a minion in a squad losing more Stamina to one area than it has. |
| Shift-Click Applies to Targets | On | Shift-click an apply enricher (effects and conditions) to apply it to your targets instead of your selected tokens, even creatures you don't own. The enricher shows a crosshair while Shift is held. |

While Draw Steel: Target Damage is active, Damage Buttons Follow Your Target and Area Damage Automation show greyed out here and keep their current value.

### Conditions

| Setting | Default | What It Does |
|---|---|---|
| Frightened | On | A frightened creature cannot willingly move closer to whatever frightens it. The system handles its bane and edge. |
| Taunted | On | Adds an Apply Taunted button to Target Damage messages, on Draw Steel 1.1. The system handles the double bane. |
| One Judgement, One Mark | On | A new judgement ends the Censor's last one, and a creature carries one mark: Mark ends the Tactician's oldest (two with Anticipation). Works with the system's own effect and Combat Tools' alike. |
| Allow Illegal Movement | Off | Let a creature move anyway when a condition should stop it, warning you instead of blocking the move. |

### Bleeding and Recurring Damage

| Setting | Default | What It Does |
|---|---|---|
| Bleeding | On | A bleeding creature loses 1d6 + their level Stamina whenever they use a main action, use a triggered action, or make a test or ability roll using Might or Agility. Once per action. |
| Bleeding Automation Mode | Auto-Apply (with undo) | Whether that Stamina loss is applied for you, with an undo, or just rolled for you to apply yourself. |
| Recurring Damage | Auto-Apply (with undo) | Effects with recurring damage deal it at the start of the affected creature's turn: applied for you with an undo, posted for you to apply, or left alone. |

### Grab

| Setting | Default | What It Does |
|---|---|---|
| Grab | On | A grabbed creature is dragged along when its grabber moves, and the grab ends on forced movement, teleports and escapes. The system handles the bane. End grabs from the Grab panel. |
| Director Bypasses Size Check | On | The Director can grab or knock back a creature of any size, ignoring the size limit. |
| Restrict Automatic Grab Buttons to Director | Off | Only the Director sees the buttons that apply or end a grab outright, with nobody rolling for it. |

---

## Forced Movement

| Setting | Default | What It Does |
|---|---|---|
| Forced Movement | On | Resolve forced movement for you: the panel for setting up a push, slide or pull, and the chat messages that report what happened. |

### Moving

| Setting | Default | What It Does |
|---|---|---|
| Animation Step Delay (ms) | 80 | How long a forced move pauses on each square it crosses. Set it to 0 for no animation. |
| Auto Path My Forced Movement | Off | Forced movement from your own abilities starts with Auto, so the push or pull finds its own path when you apply it. For the Director, that is every creature no online player owns. Everyone sets their own. |

### Confirmations

| Setting | Default | What It Does |
|---|---|---|
| Resolve Falls Automatically | On | When a creature falls, the system's fall confirmation message is applied automatically and can be undone afterwards. Forced movement falls always resolve immediately. |
| When Creatures Fall | Right After They Move | When an airborne creature checks if it falls during combat: right after it moves, or at the end of its turn as the core Draw Steel system does. Forced movement falls always happen as part of the forced movement. |
| Fly Status Counts as Flying | Off | A creature with the Fly status counts as flying, staying airborne and making any forced movement against it vertical, even without a fly speed. |
| Friendly Fire Confirmation | On | Ask in chat when a forced move would send an ally into something and hurt them. |
| Allow Allies to Dodge | Off | Allow smaller allies to get out of the way of big enemies using a chat confirmation prompt. Requires Friendly Fire Confirmation. |

### Rules

| Setting | Default | What It Does |
|---|---|---|
| Fall Damage Cap | 50 | The most damage one fall can deal, however far the drop. |
| Corner Cut Movement | Collide on Corner Cuts | What happens when forced movement cuts the corner of a wall. Collide on Corner Cuts treats it as hitting the wall. Block Corner Cutting refuses the path instead, which is rougher going. |
| Wiggly Lines for Push/Pull | Off | A push or a pull you draw by hand does not have to travel in a straight line. Strictly against the rules, but it is fun, so it is here. |
| Corpses Block Movement | Off | Creatures that have fallen still block forced movement, and cannot be shifted out of the way. |
| Below the Ground Counts as Burrowing | On | A creature at a negative elevation cannot be moved by force, since it counts as burrowing. Turn this off on maps whose ground goes below elevation 0. A creature with the Burrow status is still safe either way. |
| Burrow and Fly Statuses Decide | Off | The Burrow and Fly statuses settle how a creature is moved, whatever its elevation: a burrowing creature cannot be moved by force at all, and a flying one is always moved up or down rather than across. A flying creature is one with the Fly status that can fly, see Fly Status Counts as Flying. |

### Buttons

| Setting | Default | What It Does |
|---|---|---|
| Restrict Modify Button to Director | Off | Only the Director sees the pencil for changing a forced move after the fact. Turn it off to let players use it too. |
| Quick Forced Movement Button | On | With more than one target, add a small forced movement button to the collapsed target header, beside the damage button. The damage button shrinks to an icon and a number to make room. |

### Wall Builder

| Setting | Default | What It Does |
|---|---|---|
| Wall Builder Settings | (window) | Adjust material costs, damage values, wall restrictions, and wall builder defaults. Director only. See [Wall Builder Settings](#wall-builder-settings). |

---

## Wall Builder Settings

Opened from the button at the bottom of the Forced Movement window.

| Setting | Default | What It Does |
|---|---|---|
| Default Material | stone | Material selected when the Wall Builder opens. |
| Default Height Bottom |  | Starting bottom elevation for new wall squares. Blank means no lower limit. |
| Default Height Top |  | Starting top elevation for new wall squares. Blank means no upper limit. |
| Rubble is Invisible | Off | When a wall block is broken, the rubble tile becomes invisible. The block remains invisible when fixed. Rubble is still detectable in Wall Builder's Inspect mode. |

The same window holds the per material rules: the forced movement cost to break through, the collision damage dealt, the tile opacity, which of move, sight, light and sound the material blocks, and its icon. Custom materials are added and removed here too. See [Wall Builder](Wall-Builder).

---

## Stealth

The master switch needs a reload, because the statuses it registers are set up while the module starts.

| Setting | Default | What It Does |
|---|---|---|
| Draw Steel Stealth | On | Adds the Hidden and Concealment the Draw Steel rules have but the Draw Steel system does not, and stops Foundry hiding invisible and burrowing creatures from everyone else entirely. **Reload.** |

### Visuals

| Setting | Default | What It Does |
|---|---|---|
| Stealth Markers | On | Marks every creature a selected token is hidden from: white for cannot see you, yellow for lost sight of you this turn, red for would spot you. Click a red marker to make the reveal official. |
| Blur Concealed Creatures | 3 | Blurs the artwork of a concealed creature, leaving its bars and name readable. Changes only your own screen, and 0 turns it off. |

### Hiding

| Setting | Default | What It Does |
|---|---|---|
| Sneaking in Combat (House Rule) | Off, by the Book | By the book, any movement during combat ends hiding. Either option lets a hidden creature move at half speed and stay hidden, checking cover or concealment along the whole path or only at each end of it. |
| Fully Hide Hidden Creatures | Off | A player stops seeing any creature that is hidden from every token they look through, the way invisible tokens vanish in plain Foundry. The Director always sees everything. |
| Fully Hide Hidden Objects | On | A hidden terrain object is not drawn at all for players until somebody finds it with the Search maneuver. On by default, because where a hidden object sits is exactly what the search is for. The Director always sees everything. |

### Being Revealed

| Setting | Default | What It Does |
|---|---|---|
| Reveal Automatically | On | Moving, using an ability or being force moved ends hiding by the book, and with this on it simply happens. Off asks instead, with a red spiked eye to click, right click to wave off, or let fade. |
| Reveal Prompt Fades After | 10 | Seconds a red spiked eye stays before it fades away unanswered. Only matters with Reveal Automatically off. |

### Observation

| Setting | Default | What It Does |
|---|---|---|
| Unobserved Ground Shown | 3 | How far around a hiding creature the observation picker looks when showing ground an enemy cannot watch. Context only, and larger numbers cost more on a walled map. |
| Unobserved Squares to Suggest Hiding | 1 | When more than this many squares next to a creature are out of an enemy's view, the picker suggests that enemy is not observing them. Set to 0 for any unwatched square to count. |

### Cover and Concealment

| Setting | Default | What It Does |
|---|---|---|
| Cover Bane | On | Shows a Cover bane in the roll dialog for damage dealing abilities when no corner of your space can see more than two corners of the target's. |
| Low Cover | On | Lets low walls, furniture and objects give cover without blocking line of effect, the way a wall you can shoot over does. Adds a Low Cover Wall tool, a tickbox on every wall, and a cover setting on creature and object sheets. |

---

## Line of Effect

This window has no master switch. Each setting is its own.

### Line of Effect

| Setting | Default | What It Does |
|---|---|---|
| True Line of Effect | Off | Judge targeting by the book’s corner to corner line of effect, and apply the same rule to Foundry’s vision and fog. |
| Corner Precision | Normal | Where the corner to corner lines start and end. Nobody sees through a wall they stand flush against, whichever you pick. |
| Everyone Knows Where Everyone Is | On | Draw Steel says every combatant in an encounter knows where the others are, so each one shows through the fog of war as a greyed out stand in. The target pickers still leave out anyone you have no line of effect to. |
| Grey Out What You Cannot See | On | While a token is selected, any creature it has no line of effect to is drawn in black and white, the way an unseen combatant is. A quick read of who is actually reachable. Everyone sets their own. |

### Peek

Peek is a house rule. See [the Peek macro](Macro-Reference#peek) for what it does.

| Setting | Default | What It Does |
|---|---|---|
| Offer to Peek Around Corners | Off | When a creature standing against a wall uses a ranged ability or a strike, and leaning out of its square would reach something it cannot reach now, it is offered the chance to peek first. |
| Only Offer to Creatures That Can Move | On | A creature with a speed of 0 is never offered the chance to peek, since leaning out of your square is still moving. |
| Peek Distance | 0.15 | How far out of its own square a peeking token leans, as a fraction of one square. Capped below half, because a token more than halfway across would settle into the space it peeked towards rather than back home. |
| Peek Duration (ms) | 1200 | How long the lean and the settle back take. Slower is funnier. |

---

## Squad Tools

| Setting | Default | What It Does |
|---|---|---|
| Squad Tools | On | Squad labels, turns taken together, the squad bar and squad targeting. Turn this off and none of the settings below do anything. |

### Group Actions

Group Actions also needs **Ability Targeting**, in Ability Automation, and shows greyed out while that is off. See [Squad Targeting](Squad-Targeting).

| Setting | Default | What It Does |
|---|---|---|
| Group Actions | On | When a minion uses a signature ability, choose a target for every minion in the squad that can reach one, and roll the squad’s ability against all of them at once. |
| Auto-Assign Stamina Priority | Focus Healthy (More Stamina) | Which enemies take the extra free strikes when a squad has more minions than enemies. Every enemy is covered by one minion first. |
| Squad Targeting Icon | icons/svg/dice-target.svg | Icon shown on each minion while the squad’s targets are being picked. |

### Squad Labels

| Setting | Default | What It Does |
|---|---|---|
| Squad Labels | On | At the start of combat, offer to number each minion squad and show that number on every minion token, with its own icon for the captain. |
| Show Labels on Tokens | On | Put the labels on the tokens for you. With this off, squads are still renamed at the start of combat and the Squad Labels macro adds the labels when you want them. |
| Free the Captain’s Seat | On | When a squad’s captain dies, the seat opens so the squad can take a new captain. A captain whose whole squad is gone is free to lead another. |
| I Am The Captain Now | On | Ask the Director to pick a captain for any minion squad without one, at the start of combat and at the start of each round. |
| Skip the Captain Picker When Obvious | Off | When there are exactly as many candidates as there are squads needing a captain, hand them out without asking. |
| Auto-Rename Preference | Ask Every Time | Whether to ask before renaming squads at the start of combat, or always do the same thing. |

### Turns

| Setting | Default | What It Does |
|---|---|---|
| Squads Take Their Turn Together | On | A minion squad acts all at once: every minion takes the same turn, start of turn effects fire for all of them, and the turn marker sits under each one. |
| Mentor Pairs Take Their Turn Together | On | A hero and their retainer or companion act on the same turn without being put in a group. Start and end of turn effects fire for both, and the turn marker sits under both. |
| Subtle Turn Markers | On | Replace the turn marker under whoever is acting with a soft pulsing glow. |
| Colored Glow | On | Tint the glow to match the token: a player’s own colour, or a numbered squad’s colour. |

### Squad HUD

| Setting | Default | What It Does |
|---|---|---|
| Squad HUD | On | One floating bar for each minion squad, instead of a Stamina bar on every minion. It shows the squad name, a segment for each minion still standing, and the squad’s Stamina. Hovering a minion or the bar draws lines to the rest of the squad. |
| Squad HUD Size | 1 | How big the floating squad bar is. Everyone sets their own. It already scales with the scene grid, so small changes go a long way. |
| Squad HUD Player Visibility | Full (bar and Stamina numbers) | How much of the squad bar players see. The Director always sees all of it. |

### Damage Panels

| Setting | Default | What It Does |
|---|---|---|
| Group Squads in Damage Panels | On | Folds a damage panel's target rows into a collapsible section per squad, so a message that hits a whole minion squad reads as one line instead of eight. Targets outside a squad are left where they are. Everyone sets their own. |
| Open Squad Sections by Default | Off | Squad sections start open rather than collapsed. Whichever way a section is left is remembered on this device for that message. Everyone sets their own. |

---

## Death Tracker

Death Tracker is now a module of its own. Its settings are on its own [Settings Reference](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki/Settings-Reference).

---

## Party Tools

| Setting | Default | What It Does |
|---|---|---|
| Party Tools | On | Adds an Overview tab to the party sheet tallying skills, languages and characteristics across members and their followers, and marks up skill and language picks during advancement. |
| Offer to Set the Party Up | On | On load, if the party is missing anybody a player has assigned in their User Config, whisper the Director a button that adds them, creating the party first if there is none. It asks once, not again while it is still near the bottom of the log. |

### Languages

| Setting | Default | What It Does |
|---|---|---|
| Show Languages | On | The Languages block on the party Overview. Off leaves the skills and characteristics behind, for a table that does not track who speaks what. |
| Ignore Dead Languages | Off | Dead languages start marked as ignored on the party Overview, since they're more niche. The Director can still right click to un-ignore them, or left click to make them preferred. |

### Ignored Picks

| Setting | Default | What It Does |
|---|---|---|
| Players Can Pick Ignored Options | Off | Off means a skill or language the Director marked ignored cannot be ticked during advancement. It still shows, struck through, so the player can see it was ruled out rather than wonder where it went. |
| Warn Players About Ignored Picks | On | Whisper a player when something they already have is marked ignored, on load and whenever the Director changes the marks. An offline player gets it the next time they log in. |

---

## Module Button Visibility

Everyone sets their own, except Show Wall Builder Button.

| Setting | Default | What It Does |
|---|---|---|
| Group Buttons in Toolbox | Off | Tuck this module’s buttons under a single Combat Toolbox button in the token controls, instead of listing them all. |
| Show Forced Movement Button | On | Show the Forced Movement button in the token controls. Needs Forced Movement turned on. |
| Show Grab Button | On | Show the Grab panel button in the token controls. Needs Conditions and Grab turned on. |
| Show Teleport Button | On | Show the Teleport button in the token controls. Needs the Teleport Tool turned on. |
| Show Damage & Conditions Button | On | Show the Damage & Conditions button in the token controls. Needs Conditions turned on. |
| Show Wall Builder Button | On | Show the Wall Builder button in the Walls controls. Director only. |

---

## Compatibility

Each section shows only while that module is active.

### DS Terrain Designer

| Setting | Default | What It Does |
|---|---|---|
| High Ground Edge | On | Offer the High Ground edge when the attacker is standing higher than the target. |
| Collide on 1-Square Elevation Steps | Off | A creature pushed into ground one square higher collides with it instead of climbing up. Steps down are unaffected. |

### Health Estimate

| Setting | Default | What It Does |
|---|---|---|
| Minion Health Estimate Display | Squad Count Label | What Health Estimate shows for minions in a squad during an encounter. Minions with no squad, or outside an encounter, are unaffected. |

The window also lists Draw Steel: Ability HUD and an **Automatic Integrations** section. Those are notes on what DSCT does with each module, with nothing to set.

---

## Debug Only

These appear only while **Debug Mode** is enabled, and are grouped here by the window they show up in.

### Forced Movement

| Setting | Default | What It Does |
|---|---|---|
| Undo Expiration Check | Off | An undo stops working once the creature has moved on from where the move left it. |
| Experimental Obstacle Arrow | Off | A discarded arrow design that shaded the parts of a move crossing an obstacle. Kept for reference, and it needs debug mode as well. |

### Squad Tools

| Setting | Default | What It Does |
|---|---|---|
| Get Stick Bugged | Off | Teaches the squad Stamina bars a new skill. |
| Chat Trigger: Get Stick Bugged | On | Does something when you get stick bugged in chat. |

---

## Notes

- The Compatibility window only shows sections for modules you actually have active, so it looks different from world to world. With none of them active, its button just tells you so.
- A few settings are per client rather than per world, meaning each player sets their own. The tables above say so where it applies.
- Players can open the Ability Automation (and its Class Features window), Forced Movement, Line of Effect, Party Tools and Module Button Visibility windows, and the Settings Report. They only see the settings in them that are theirs to set; world settings stay with the Director.

## Related Pages

- [Settings Overview](Settings-Overview)
- [Effect Flags](Effect-Flags)
- [Module API](Module-API)
