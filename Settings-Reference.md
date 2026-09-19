# Settings Reference

Every DSCT setting, in the order it appears in its own menu. Find them under **Settings > Module Settings > Draw Steel: Combat Tools**, where each group below opens as its own submenu.

Each group starts with a master toggle. Turning that off disables everything under it without discarding your other choices.

A setting that only takes effect after a reload carries a blue **Reload** badge. There are five: the Stealth System master toggle, Conditions, Ability Automation, and the Death Marker with its icon. Everything else applies as soon as you save, and saving a menu only asks you to reload when one of those five actually changed.

DSCT requires **libWrapper**, **socketlib**, **Color Picker** and **Draw Steel: Target Damage**, and Foundry installs them with it. A great deal of the module works by patching Foundry and the system through libWrapper, and a great deal more is presented inside the Target Damage panel, so nothing here is written as though either might be missing.

---

## Main Settings List

These sit directly in the module settings list rather than in a submenu.

| Setting | Default | What It Does |
|---|---|---|
| Sample Macro Import Prompt | Ask | When to offer importing the sample macros on load. |
| Enhanced Abilities Prompt | Ask | When to offer adding the enhanced content to every actor in the world. |
| Keep Enhanced Abilities Current | Off | On every load, and for every actor created, adds the enhanced entries an actor is missing and brings older copies up to date. Answering the prompt sets this. |
| Overwrite On Import | Ask the first time | What to do when you import something the compendiums carry an enhanced version of. Asking lists what would be overwritten, with a link to each, before anything is written. |
| Enable Teleport Tool | On | UI and API to enable teleporting a controlled token across the battlemap. |
| Debug Mode | Off | For developers trying to figure out problems with the module, provides verbose debug messages into the console. |

---

## Forced Movement

| Setting | Default | What It Does |
|---|---|---|
| Forced Movement | On | Controls all Forced Movement functionality like the panel and chat messages, as well as all related automation. |
| Animation Step Delay (ms) | 80 | Time in milliseconds between each square of animated forced movement. Set to 0 to disable animation. |
| Fall Confirmation | Off | Show a confirmation prompt in chat before resolving a token falls. |
| Friendly Fire Confirmation | On | Show a confirmation prompt in chat when forced movement would cause an ally to take collision damage. |
| Restrict Modify Button to Director | Off | Only the Director can see the pencil modify button on forced movement chat messages. Disable to let all players use it. |
| Quick Forced Movement Button | On | When multiple targets are present, adds a condensed Forced Movement button to the collapsed target header alongside the damage button. The damage button is shortened to icon and number only to fit both. |

---

## Conditions & Damage

| Setting | Default | What It Does |
|---|---|---|
| Conditions | On | Controls all Condition automation functionality. **Reload.** |
| Applied Effect Retargeting | On | Makes it so applied effect buttons on ability messages apply to Targeted token instead of selected token, and allows players to apply effects to unowned tokens if Director is online. |
| Applied Damage Retargeting | On | Makes it so damage buttons on ability messages apply to Targeted tokens instead of selected tokens, and allows players to apply damage to unowned tokens if Director is online. |
| Neutralize Ability Enrichers | On | Replaces clickable [[/apply]] buttons in ability chat messages with plain text and injects DSCT-handled apply buttons instead. Disable if you prefer the DS system's default enricher behavior. |

### Frightened

| Setting | Default | What It Does |
|---|---|---|
| Frightened | On | Automates all aspects of the frightened condition as per the Draw Steel rules. |
| Frightened Effect Icon | icons/svg/terror.svg | Icon used for the Frightened active effect applied by DSCT. |
| Allow Illegal Movement | Off | Allow actors to move even under conditions that would forbid it, but provide a reminder of the condition that should prevent movement. |

### Taunted

| Setting | Default | What It Does |
|---|---|---|
| Taunted | On | Automates all aspects of the taunted condition as per the Draw Steel rules. |
| Taunted Effect Icon | systems/draw-steel/assets/icons/flag-banner-fold-fill.svg | Icon used for the Taunted active effect applied by DSCT. |

### Bleeding

| Setting | Default | What It Does |
|---|---|---|
| Bleeding | On | Automates all aspects of the bleeding condition as per the Draw Steel rules. |
| Bleeding Effect Icon | icons/svg/blood.svg | Icon used for the Bleeding active effect applied by DSCT. |
| Bleeding Automation Mode | Auto-Apply (with undo) | Controls whether Bleeding automatically applies damage and offers an undo, or just reminds to roll damage. Options: Auto-Apply (with undo), Manual (post roll to apply). |

### Grab

| Setting | Default | What It Does |
|---|---|---|
| Grab | On | Automates all aspects of the grab condition as per the Draw Steel rules, active grabs can be ended via the Grab panel. |
| Grabbed Effect Icon | icons/skills/melee/unarmed-punch-fist-yellow-red.webp | Icon used for the Grabbed active effect applied by DSCT. |
| Grabber Effect Icon | icons/magic/control/debuff-chains-shackle-movement-red.webp | Icon used for the Grabber active effect applied to the grabbing token. |
| Director Bypasses Size Check | On | The Director can execute Knockback and Grab regardless of target size. |
| Restrict Automatic Grab Buttons to Director | Off | Only the Director can see and click the Apply Grab and End Grab buttons in the Grab Panel, which bypass the need for a check. |

### Area Damage

| Setting | Default | What It Does |
|---|---|---|
| Area Damage Automation | On | Labels damage buttons on area abilities and caps area damage dealt to squad minions at their max stamina. |
| Squad Stamina Overclamp Guard | Off | Prevents a squad's total stamina from exceeding alive-minion count times individual max stamina after an update. Disable if sequential undo/revival causes stamina to clamp incorrectly. |

---

## Death Tracker

| Setting | Default | What It Does |
|---|---|---|
| Death Tracker | On | Automatically hide defeated enemies from combat, preceded by an optional death animation, log their defeat in chat. Defeated creatures stay in place, tinted red, and can still be force moved. |
| Alternative Minion Defeat UI | On | Replace the Draw Steel system's minion defeat selection dialog with the Death Tracker's automated defeat processing. |
| Auto-Assign Damaged Minion on Death | On | Controls automated minion death selection. On: the Death Tracker tracks which minion was hit and automatically chooses who dies when a squad takes partial damage. Off: only full squad wipes are resolved automatically; partial kills require the Director to assign deaths manually. |
| Pick Ambiguous Deaths | On | Director only. Shows a canvas picker when it is unclear which minions should die (more or fewer must die than took damage, or no damage was tracked at all). When off, the system picks automatically. |
| Dim Highlight All Candidates | On | In the death picker, show a faint targeting reticle (50% opacity) and ghost X mark (10% opacity) on all valid candidates. Hovering a token brings its reticle to full brightness. Turn off if you prefer a cleaner canvas. |
| Director Controls All Death Picks | Off | Forces the death picker to always open for the Director, regardless of which player triggered the damage. Hides the per-player cede option. |
| Let Director Pick Deaths | Off | When on, the Director receives your death picker instead of you. Useful if you prefer not to manage death picks during play. |
| Death Animation Duration (ms) | 2000 | How long the red fade-out animation lasts before the token settles into its defeated state. Set to 0 to skip. |
| Skip Animation on Mass Kill | On | When 8 or more tokens are killed simultaneously, skip the red fade animation to reduce lag. Tokens still snap to their final defeated state instantly. |
| Show Death Marker | Off | Place a Death Marker tile under defeated NPC tokens. The tile follows if the token is moved and disappears when revived. |
| Death Marker Icon | icons/commodities/bones/skull-hollow-worn-blue.webp | Icon for the Death Marker tile. |
| Clear Defeated Tokens at Combat End | Off | All defeated tokens are removed from the scene when combat ends. |
| Clear Effects on Revive | Off | Reviving a creature automatically removes all active conditions and effects. |
| Clean Up Orphaned Combat Tracker Entries | On | Automatically removes Combat Tracker entries whose token or actor no longer exists. Runs on load and whenever a token or actor is deleted. |
| Players Can Undo Deaths via Target Damage | On | Allows players to utilize the undo button. |

---

## Squad Tools

| Setting | Default | What It Does |
|---|---|---|
| Enable Squad Tools | On | Master toggle for all squad tools features. Disabling this turns off squad labels, simultaneous turns, and the squad HUD. |

### Squad Labels

| Setting | Default | What It Does |
|---|---|---|
| Enable Squad Labels | On | Prompts to apply purely visual squad label effects to squads when combat starts. Optionally renames squads to match numbers with labels. |
| Auto-Apply Label Effects | On | When enabled, label effects (the group number and role icons visible on tokens) are applied automatically. When disabled, groups are still renamed at combat start but label effects must be applied manually via the Squad Labels macro. |
| Auto-Relabel on Group Changes | On | When a squad is fully wiped or all its minions die, automatically rename remaining groups to fill numbering gaps and reapply labels. |
| I Am The Captain Now | On | Prompt the Director to assign a captain to minion squads that lack one at the start of combat or start of the round. |
| Captain Shortcut Assignment | Off | When enabled and the number of available captain candidates exactly matches the number of squads needing a captain, automatically assign each candidate to a squad without opening the picker. |
| Auto-Rename Preference | ask | Controls what happens at combat start when squad labels are applied. Choose a saved preference or reset to always ask. |

### Simultaneous Turns

| Setting | Default | What It Does |
|---|---|---|
| Simultaneous Squad Turns | On | When a squad group takes its turn, all minions in the squad activate simultaneously. Each member's initiative is decremented, start-of-turn effects fire for all of them, and the combat marker appears under every squad token. |
| Mentor Pair Turns | On | When a hero, their retainer, or their companion takes a turn, the whole pair activates together without needing a combatant group. The partner's initiative is decremented, start and end of turn effects fire for both, and the combat marker appears under both tokens. |

### Subtle Turn Markers

| Setting | Default | What It Does |
|---|---|---|
| Subtle Turn Markers | On | Replace turn markers on active combatant tokens with a soft pulsing glow. |
| Colored Glow | On | Tint the glow with the group color. Player tokens use their player color; numbered squads use their group color. |

### Squad HUD

| Setting | Default | What It Does |
|---|---|---|
| Squad HUD | On | Replaces individual minion token Stamina bars with a shared floating bar for each squad. The bar shows the squad name, a segmented fill per minion, and live Stamina numbers. Hovering any minion or the bar fades in lines linking the bar to each squad member. |
| Squad HUD Size | 1 | Scales the size of the floating Squad HUD. Per-client: each player sets it independently. The HUD is sized proportionally to the scene grid, so this is a fine-tuning knob. |
| Squad HUD Player Visibility | Full (bar and Stamina numbers) | Controls what players see of the Squad HUD. Directors always see the full HUD. Options: Full (bar and Stamina numbers), Bar only (no Stamina numbers), Hidden (individual token bars restored). |

### Squad Targeting

| Setting | Default | What It Does |
|---|---|---|
| Squad Action Bonus Free Strikes | On | When a minion squad uses a signature ability and multiple minions target the same enemy, adds the extra free strike damage to that target's damage total in the Target Damage panel. |
| Auto-Assign Stamina Priority | Focus Healthy (More Stamina) | When auto-assigning targets for a squad action, determines which enemies receive extra free strikes from overflow minions. Coverage (one minion per enemy) is always resolved first. Options: Focus Healthy (More Stamina), Finish Wounded (Less Stamina), Spread Evenly. |
| Squad Targeting Icon | icons/svg/dice-target.svg | Icon displayed on each minion token during squad target selection. |

---

## Triggered Actions

| Setting | Default | What It Does |
|---|---|---|
| Triggered Action Tracker | On | Automatically place the Unspent Triggered Action effect on set combatants when combat starts, which then gets removed upon using a Triggered Action ability and is refreshed at round start. |
| Triggered Action Tracker Targets | All Combatants | Who should receive the Triggered Action tracker at the start of combat? Options: All Combatants, Heroes Only, NPCs Only. |
| Only Track Combatants With Triggered Abilities | On | Apply Unspent Triggered Action effect only to combatants that have at least one triggered ability on their sheet. |

---

## Flat Effects

| Setting | Default | What It Does |
|---|---|---|
| Enable Flat Effects | On | Master switch for flat special effects. When off, no flat effect buttons or automation appear in chat and the flat types are hidden from the new effect picker. Existing flat effects on abilities are kept safe and untouched. |

### Spend Resource Defaults

| Setting | Default | What It Does |
|---|---|---|
| Spend Resource On By Default | Off | New flat effects of any type start with the Spend Resource toggle enabled. |
| Default Spend Cost | 1 | The resource cost new flat effects start with when Spend Resource is enabled. |

### Damage Defaults

| Setting | Default | What It Does |
|---|---|---|
| Default Damage Formula | 2 + @chr | The damage formula new flat damage effects start with. |
| Default Damage Type |  | The damage type new flat damage effects start with. Options: Untyped. |

### Forced Movement Defaults

| Setting | Default | What It Does |
|---|---|---|
| Default Movement Type | Push | The movement type new flat forced movement effects start with. Options: Push, Pull, Slide. |
| Default Distance | 1 | The distance formula new flat forced movement effects start with. |

### Applied Condition Defaults

| Setting | Default | What It Does |
|---|---|---|
| Default Potency Strength | average | The potency strength new flat applied condition effects start with. |
| Default End Condition |  | The effect end new flat applied condition effects start with. |

### Resource Gain Defaults

| Setting | Default | What It Does |
|---|---|---|
| Default Resource Type | surge | The resource type key new flat resource gain effects start with, such as surge. |
| Default Resource Amount | 1 | The amount new flat resource gain effects start with. |

### Heal Defaults

| Setting | Default | What It Does |
|---|---|---|
| Default Heal Amount Type | recoveryValue | Whether new flat heal effects start using the recovery value or a custom formula. |
| Temporary Stamina By Default | Off | New flat heal effects start set to grant temporary Stamina instead of healing. |

### Cleanse Defaults

| Setting | Default | What It Does |
|---|---|---|
| Repeatable Cleanse By Default | Off | New flat cleanse effects start with the Repeatable toggle enabled. |

---

## Ability Automation

| Setting | Default | What It Does |
|---|---|---|
| Ability Automation | On | Master toggle for all ability automation. **Reload.** |

### Targeting

| Setting | Default | What It Does |
|---|---|---|
| Ability Targeting | On | Intercepts ability macro rolls to show a target picker before the roll dialog. Disable if you prefer to set targets manually before rolling. |
| Always Re-Pick Targets | Off | Clears whatever you had targeted when an ability resolves, so the target picker always opens instead of accepting the selection you already had. |
| Auto-Confirm Target Selection | Off | When the required number of targets are selected in a target picker (ability targeting, Power Word: Kill, Raise Dead), automatically confirm without needing to press Enter. Also skips the picker entirely when the valid target count is at or below the ability's target maximum. |
| Group Actions | On | Enables automated group actions for minion squads. When a squad member uses a signature ability, all squad members within range coordinate to target the same enemy. Requires Draw Steel: Target Damage. |

### Ability Areas

| Setting | Default | What It Does |
|---|---|---|
| Configure Ability Templates | On | Adds a Configure Template button to abilities with an area, storing that ability's colour, player visibility, highlighting and region behaviours. |
| Clear Placed Areas | On | A placed area is removed once it stops mattering, rather than sitting on the map. Abilities marked Ongoing keep theirs until the expiry event they name. |
| Seconds Before Clearing | 5 | How long a non-ongoing area lasts before it is cleared, or the end of the turn, whichever comes first. |

### Ability Range

| Setting | Default | What It Does |
|---|---|---|
| Enforce Ability Range | On | Prevents Ability Roll UI from opening if target is out of range. |
| Director Bypasses Range Enforcement | Off | Director is exempt from range enforcement. |

### Visible Modifiers

| Setting | Default | What It Does |
|---|---|---|
| Alternative Ability Roll UI | Off | Replaces the standard ability roll UI with an enhanced variant which displays modifiers by name, sometimes with their sources. Includes various unimplemented situational banes and edges that exist within the rules. |
| Power Roll Modifiers in Chat | On | Shows each target's power roll modifiers by name under the roll result in ability messages. Rolls made through the Alternative Ability Roll UI keep their modifier names and sources, and retroactive roll edits appear as removable modifiers. |
| Modifier Roll Editor | On | Replaces the edit roll window on ability messages with a compact modifier editor in the Alternative Ability Roll UI style. Modifiers added there become removable modifiers under the roll. |
| Modifier Damage Editor | On | Replaces the edit damage window on ability messages with a modifier editor in the Alternative Ability Roll UI style, including surge spending, damage type changes, and named modifiers that appear under the damage button. |
| Cog Opens Add Modifier Directly | On | Clicking the edit cog on damage and power roll rows jumps straight to the Add Modifier dialog instead of opening the modifier editor window first. Existing modifiers stay toggleable and removable in chat, and holding Shift while clicking the cog still opens the full editor. |
| Damage Multiplier Override | On | Half and Double damage modifiers always apply after bonuses, penalties, and surges, regardless of the order they were added in. |
| No Multiplier Stacking | Off | Duplicate Half (or Double) damage modifiers beyond the first have no effect and render dimmed. |

### Enrichers

| Setting | Default | What It Does |
|---|---|---|
| Neutralize Ability Enrichers | On | Replaces clickable [[/apply]] buttons in ability chat messages with plain text and injects DSCT-handled apply buttons instead. Disable if you prefer the DS system's default enricher behavior. |

### Aid Attack

| Setting | Default | What It Does |
|---|---|---|
| Aid Attack | On | Adds an Aid Attack button to the Aid Attack chat card which applies and sets a hook to remove the effect. |
| Aid Attack Effect Icon | icons/skills/social/diplomacy-handshake-blue.webp | Icon used for the Aid Attack active effect applied by DSCT. |

### Class: Censor

| Setting | Default | What It Does |
|---|---|---|
| Judgement | On | Adds an action button to the Judgement chat card to mark the target, then tracks the judged creature and posts chat reminders for each trigger and a prompt to reapply Judgement as a free triggered action when the judged is defeated. |
| Judged Effect Icon | icons/magic/death/skull-humanoid-white-red.webp | Icon used for the Judged active effect applied by DSCT. |
| Lock Ability Roll UI on Judgement Bane Trigger | On | When a judged creature makes a power roll, the Ability Roll UI is disabled briefly so the Censor has time to impose the bane or decline. |
| Bane Reminder Lock Duration (seconds) | 10 | How long in seconds the Ability Roll UI is locked when a Judgement bane reminder is posted. |
| Purifying Fire | On | Adds an Apply Fire Damage button alongside holy damage buttons when the acting hero has the Purifying Fire ability, so they can deal fire damage instead and trigger the target's fire weakness. |

### Class: Tactician

| Setting | Default | What It Does |
|---|---|---|
| Mark | On | Adds an Apply Mark button to the chat cards of all Mark-applying abilities, then posts a prompt to reapply Mark as a free triggered action when the marked target is defeated. Keeps track of marks which override when reapplied and those that don't. |
| Marked Effect Icon | icons/skills/targeting/crosshair-pointed-orange.webp | Icon used for the Mark active effect applied by DSCT. |

### Class: Shadow

| Setting | Default | What It Does |
|---|---|---|
| Hesitation Is Weakness | On | Posts a chat notification with a Start Turn button when another hero ends their turn and the Hesitation Is Weakness ability can be triggered. |
| I'm No Threat | On | Adds an I'm No Threat button to the I'm No Threat chat card. The buttons open a UI that allows picking a visual for the illusion, adds the active effect, and removes it when a power roll is made. |
| I'm No Threat Effect Icon | icons/creatures/mammals/humanoid-fox-cat-archer.webp | Icon used for the I'm No Threat active effects applied by DSCT. |
| Enable Crossfade Automation | On | Automates the Crossfade feature from SurfingBird's (bendking) Shadow Reshade supplement. Automatically adds an edge to the power roll when Crossfade applies, and posts a Disengage reminder to chat. |

### Class: Null

| Setting | Default | What It Does |
|---|---|---|
| Psionic Martial Arts Size Check | On | Actors with Psionic Martial Arts use Intuition instead of Might for grab size checks. Requires Grab Automation. |
| No Speed Penalty While Grabbing | Off | Actors with Psionic Martial Arts do not have their speed halved while grabbing a creature of equal or larger size. Homebrew from Matte's Null Unbroken. |

### Malice

| Setting | Default | What It Does |
|---|---|---|
| Enable Abyssal Evolution Button | On | Injects an Abyssal Evolution button into chat when the Abyssal Evolution ability is used. |

---

## Home Rules

| Setting | Default | What It Does |
|---|---|---|
| Home Rules | Off | Master toggle for all home rule options. |
| Homebrew Options | Off | Enable support for third-party supplements and homebrew content. |

### Pickers

| Setting | Default | What It Does |
|---|---|---|
| Cancel Pickers on Right Click | Off | Right-clicking on the canvas cancels any active DSCT selection UI. |
| Distance Lines to Targets | On | While controlling a single token, targeting other tokens draws a dashed line in your player color to each target with the distance in squares. Per client. |

### Vision

| Setting | Default | What It Does |
|---|---|---|
| True Line of Effect | Off | Judges targeting by the book's corner to corner line of effect (*Heroes* p. 76) rather than from the looking creature's centre, and applies the same rule to Foundry's own vision and fog. See [Target Pickers](Target-Pickers#how-line-of-sight-is-judged). |
| Corner Precision | Normal | Where those corner to corner lines start and end. See [Corner Precision](Cover-and-Concealment#corner-precision). |
| Everyone Knows Where Everyone Is | On | Every combatant is drawn for everyone, even with no line of effect, as a plain stand in rather than the real token art. A creature you do have line of effect to is drawn normally. |
| Grey Out What You Cannot See | On | While a token is selected, any creature it has no line of effect to is drawn in black and white. Per client. |

### Peek

Peek is a house rule. See [the Peek macro](Macro-Reference#peek) for what it does.

| Setting | Default | What It Does |
|---|---|---|
| Offer to Peek Around Corners | Off | When a creature standing against a wall uses a ranged ability or a strike, and leaning out of its square would reach something it cannot reach now, it is offered the chance to peek first. |
| Only Offer to Creatures That Can Move | On | A creature with a speed of 0 is never offered the chance, since leaning out is still moving. |
| Peek Distance | 0.15 | How far out of its square a peeking token leans, as a fraction of one square. Capped below half, or settling back would drop it in the space it peeked towards. |
| Peek Duration (ms) | 1200 | How long the lean and the settle back take. |

### Forced Movement

| Setting | Default | What It Does |
|---|---|---|
| Fall Damage Cap | 50 | Maximum damage an actor can take from a single fall. |
| Corner Cut Movement | Collide on Corner Cuts | Collide on Corner Cuts (default): Diagonal movement clipping a wall to trigger collision damage. Block Corner Cutting: Diagonal movement through a wall corner is illegal for pathfinding, may be buggy. |
| Wiggly Lines for Push/Pull | Off | Push and Pull are not restricted to a straight line during manual path selection, strictly against the rules but it's fun so it's here. |
| Allow Allies to Dodge | Off | Allow smaller allies to get out of the way of big enemies using a chat confirmation prompt. Requires Friendly Fire Confirmation. |
| Corpses Block Movement | Off | Defeated tokens act as indestructible obstacles during forced movement. |
| Negative Elevation Blocks FM | On | Tokens at negative elevation cannot be forced-moved, treating underground position as burrowing. Disable on maps where terrain goes below elevation 0. Tokens with the Burrow status are still blocked when this is off. |
| Status Determines Movement Mode | Off | When enabled, the Burrow and Fly Foundry statuses alone determine movement mode regardless of elevation. Burrowing tokens cannot be forced-moved at any elevation; flying tokens always receive vertical forced movement. |

---

## Stealth

The master toggle needs a reload, because the statuses it registers are set up while the module starts.

| Setting | Default | What It Does |
|---|---|---|
| Draw Steel Stealth | On | The whole hiding, searching, cover and concealment system. **Reload.** |

### Visuals

| Setting | Default | What It Does |
|---|---|---|
| Stealth Markers | On | Draws who is hidden from whom on the canvas. |
| Blur Concealed Creatures | 3 | Blurs the artwork of a concealed creature. Scales with zoom. 0 turns it off. Per client. |

### Hiding

| Setting | Default | What It Does |
|---|---|---|
| Sneaking in Combat (House Rule) | Off | Lets a hidden creature move without being revealed, applying Sneaking instead. **Every square of the move** scans the whole route, **Start and end of the move** only looks at each end. |
| Fully Hide Hidden Creatures | Off | A creature hidden from every token a player can see through is not shown to that player at all. |
| Fully Hide Hidden Objects | On | A hidden terrain object is not drawn for players until somebody finds it with Search. The Director always sees it. |

### Being Revealed

| Setting | Default | What It Does |
|---|---|---|
| Reveal Automatically | On | Losing your hiding place reveals you without asking. Off asks first. |
| Reveal Prompt Fades After | 10 | Seconds the prompt waits before deciding for you. |

### Observation

| Setting | Default | What It Does |
|---|---|---|
| Unobserved Ground Shown | 3 | How far around a hider the observation picker surveys, as context in the hover. |
| Unobserved Squares to Suggest Hiding | 1 | How many squares of cover beside a hider it takes before a watcher is suggested to have lost them. |

### Cover and Concealment

| Setting | Default | What It Does |
|---|---|---|
| Cover Bane | On | A target with cover gives a bane, shown as a pill you can switch off. |
| Low Cover | On | The Low Cover Wall tool, the wall tickbox and the cover setting on creature and object sheets. |

---

## Party Tools

| Setting | Default | What It Does |
|---|---|---|
| Party Tools | On | Adds the Overview tab to the party sheet and the hints in the advancement picker. |
| Offer to Set the Party Up | On | Whispers the Director a button that adds every character a player assigned in their User Config, creating the party first if there is none. |
| Show Languages | On | The Languages block on the Overview tab. Off leaves skills and characteristics behind. |
| Ignore Dead Languages | Off | Dead languages start marked ignored on the Overview. Only a default, a real mark overrides it. |
| Players Can Pick Ignored Options | Off | Off means an ignored skill or language cannot be ticked during advancement. It still shows, struck through. |
| Warn Players About Ignored Picks | On | Whispers a player when something their character has is marked ignored. An offline player gets it on next login. |

## Compatibility

| Setting | Default | What It Does |
|---|---|---|
| Debug Mode | Off | For developers trying to figure out problems with the module, provides verbose debug messages into the console. |

### DS Terrain Designer

| Setting | Default | What It Does |
|---|---|---|
| High Ground Edge | On | Shows a High Ground edge modifier in the roll dialog when the attacker is standing on terrain at a higher elevation than the target. |
| Collide on 1-Square Elevation Steps | Off | Forced movement into a square 1 elevation higher triggers a collision instead of climbing it freely. Steps down are unaffected. |

### Health Estimate

| Setting | Default | What It Does |
|---|---|---|
| Minion Health Estimate Display | Squad Count Label | Controls how Health Estimate behaves on minion tokens that are part of an active combat squad. Outside of combat, or when a minion has no squad group, Health Estimate is unaffected. Options: Hide Label, Squad Count Label, Show Label. |

---

## Combat Logs

| Setting | Default | What It Does |
|---|---|---|
| Combat Turn Log | Off | Posts a chat message each time a combatant starts or ends their turn. |
| Combat Round Log | Off | Posts a chat message at the start of each new combat round. |

---

## Module Button Visibility

| Setting | Default | What It Does |
|---|---|---|
| Group Buttons in Toolbox | Off | Group the token control buttons under a single collapsible Combat Toolbox toggle. |
| Show Forced Movement Button | On | Show the Forced Movement toolbar button in the token controls. |
| Show Grab Button | On | Show the Grab Panel toolbar button in the token controls. |
| Show Teleport Button | On | Show the Teleport toolbar button in the token controls. |
| Show Damage & Conditions Button | On | Show the Damage & Conditions toolbar button in the token controls. |
| Show Wall Builder Button | On | Show the Wall Builder toolbar button in the Walls layer controls (Director only). |

---

## Wall Builder

Opened from the button inside the Forced Movement settings.

| Setting | Default | What It Does |
|---|---|---|
| Default Material | stone | Material selected when the Wall Builder opens. |
| Default Height Bottom |  | Starting bottom elevation for new wall squares. Blank means no lower limit. |
| Default Height Top |  | Starting top elevation for new wall squares. Blank means no upper limit. |
| Rubble is Invisible | Off | When a wall block is broken, the rubble tile becomes invisible. The block remains invisible when fixed. Rubble is still detectable in Wall Builder's Inspect mode. |

The same menu holds the per material rules: the forced movement cost to break through, the collision damage dealt, the tile opacity, which of move, sight, light and sound the material blocks, and its icon. Custom materials are added and removed here too. See [Wall Builder](Wall-Builder).

---

## I'm No Threat

Opened from the button inside the Ability Automation settings.

| Setting | Default | What It Does |
|---|---|---|
| Animal List |  | The animal forms offered when disguising with I am No Threat. |

---

## Debug Only

These appear only while **Debug Mode** is enabled, and are grouped here by the menu they show up in.

### Forced Movement

| Setting | Default | What It Does |
|---|---|---|
| Undo Expiration Check | Off | When enabled, undo buttons check whether the token has moved from its last position before allowing undo. |
| Experimental Obstacle Arrow | Off | A discarded arrow design that seeks to display which sections of the movement overlap obstacles. |

### Death Tracker

| Setting | Default | What It Does |
|---|---|---|
| Manual Mode | Off | Disables all automatic death processing (death animation, chat log, minion defeat handling). Orphaned combatant cleanup still runs. Use this if you want to trigger kills through macros or your own workflow. |

### Squad Tools

| Setting | Default | What It Does |
|---|---|---|
| Get Stick Bugged | Off | Teaches the squad Stamina bars a new skill. |
| Chat Trigger: Get Stick Bugged | On | Does something when you get stick bugged in chat. |

---

## Notes

- The Compatibility group only shows sections for modules you actually have active, so it looks different from world to world.
- A few settings are per client rather than per world, meaning each player sets their own.
- Settings shown in code style have no display name yet.

## Related Pages

- [Settings Overview](Settings-Overview)
- [Module API](Module-API)
