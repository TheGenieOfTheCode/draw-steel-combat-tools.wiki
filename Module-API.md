# Module API

The full DSCT API is available at `game.modules.get('draw-steel-combat-tools').api`. Intended for macro authors and module developers.

---

## Forced Movement

| Function | Description |
|---|---|
| `api.forcedMovement(options)` | Execute a forced movement programmatically |
| `api.forcedMovementUI()` | Open the Forced Movement panel |

---

## Conditions

| Function | Description |
|---|---|
| `api.applyStatus(target, statusId, { source, end })` | Apply any status to a token or actor. `end` is a system end such as `'turn'`, `'save'` or `'encounter'`. For Frightened, Taunted and Grabbed, `source` is the token or actor causing it; leave it out and the source picker asks. Returns the effect, or null if the picker was cancelled |
| `api.removeStatus(target, statusId)` | Remove a status from a token or actor |
| `api.statusSources(actor, statusId)` | The actor UUIDs recorded as the source of a status |
| `api.sourcedStatuses()` | The statuses that always need a source |

Applying Grabbed with `applyStatus` makes a full grab, the same as the Grab panel. `api.applyFrightened` and `api.applyTaunted` still work for older macros, and call `applyStatus`.

---

## Grab

| Function | Description |
|---|---|
| `api.grab(grabber, target, { forceApply, ignoreSizeCheck, tier, maxGrabs })` | Grab with two tokens: roll the Grab ability, or apply it outright with `forceApply` |
| `api.grabPanel()` | Open the Grab panel |
| `api.endGrab(grabbedTokenId, { silent, customMsg })` | End the grab on a grabbed token |

---

## Teleport

| Function | Description |
|---|---|
| `api.teleport(options)` | Run a teleport. Called with nothing, it opens the panel instead |
| `api.burstTeleport(options)` | Teleport every token within a burst radius, one at a time |
| `api.teleportUI()` | Open or close the Teleport panel |

`api.teleport()` takes `distance`, `sourceId`, `targetId`, `mode` (`normal`, `swap`, or `adjacent`), `animate`, `colorHex`, and `duration`. See [Teleport](Teleport).

---

## Death Tracker

`api.revive()`, `api.raiseDead()`, `api.reviveAll()` and `api.powerWordKill()` still work here for older macros: they hand over to Death Tracker when it is enabled, and say it is needed when it is not. New code should call Death Tracker's own api, on its [Module API](https://github.com/TheGenieOfTheCode/draw-steel-death-tracker/wiki/Module-API) page.

---

## Ability Automation

| Function | Description |
|---|---|
| `api.judgement(options)` | Apply the Judged condition |
| `api.mark(options)` | Apply the Marked condition |
| `api.aidAttack(options)` | Apply the Aid Attack edge |
| `api.triggeredActions()` | Open the Triggered Actions panel |
| `api.disguisePanel()` | Toggle I'm No Threat |
| `api.damageConditionsUI()` | Open the D&C panel |

---

## Squad Labels

| Function | Description |
|---|---|
| `api.squadLabels()` | Trigger an immediate re-label of all squads |
| `api.renameSquads()` | Rename squads by their combat group |

---

## Transformation

| Function | Description |
|---|---|
| `api.transform(options)` | Transform a token to a different actor |
| `api.transformPicker(options)` | Open the actor-grid transformation picker |
| `api.abyssalEvolution(options)` | Trigger Abyssal Evolution for a demon creature |
| `api.monsterFilter` | Predicate factory library for filtering actors |

---

## Wall Builder

| Function | Description |
|---|---|
| `api.wallBuilder()` | Open the Wall Builder panel |
| `api.convertWalls(options)` | Batch-convert selected walls to a material |
| `api.mergeWalls()` | Merge selected collinear wall segments |

---

## Setup & Utility

| Function | Description |
|---|---|
| `api.installMacros()` | Install the macro compendium |
| `api.distributeAbilities()` | Add DSCT abilities to all actors |
| `api.fall(token, targetElev, options)` | Drop a token to an elevation, applying fall damage |
| `api.parsePowerRollState(message)` | Parse power roll state from a chat message |
| `api.applyRollMod(options)` | Apply a roll modifier |
| `api.cleanupPixi()` | Clear all stale DSCT PIXI overlays |
| `api.isFMActive()` | Returns true if an FM execution is in progress |

---

## Pickers and Overlay

| Function | Description |
|---|---|
| `api.pickerOverlay.begin(options)` | Start the shared picker chrome, returning a handle |
| `api.pickerOverlay.end(focus)` | End it, optionally panning to a world point |
| `api.colorTokenPicker(options)` | Run a token picker with per-token colors |

The handle returned by `begin` carries `setStatus`, `flashWarning`, `setTokens`, `setHoleRects`, `setReady`, and `end`. See [Target Pickers](Target-Pickers).

---

## Visible Modifiers

| Function | Description |
|---|---|
| `api.rollDialog.addPill(app, options)` | Add a modifier to an open roll dialog |
| `api.rollDialog.addResultPill(messageId, targetKey, pill)` | Add a modifier under one target's result on a message already in chat, including a Base Roll or a potency change |
| `api.rollDialog.potencyVerdict({ actor, characteristic, value, shift, force, resistWith })` | Run the potency check for one target, returning the potency, the target's score and whether it is affected |
| `api.rollDialog.potencyEffectsOf(messageId, targetKey)` | List the effects with a potency that a message applies to one target, as `{ effectId, label }` |
| `api.damagePills.registerProvider(fn)` | Register a provider of extra damage modifiers |
| `api.damagePills.open(config)` | Open the damage modifier editor directly |
| `api.damagePills.fold(base, pills)` | Compute the final amount from a base and a modifier list |
| `api.damagePills.displayList(pills)` | Resolve a modifier list into what should be shown |
| `api.damagePills.pillType(pills)` | Read the damage type a modifier list overrides to |
| `api.damagePills.typeLabel(type)` | Localized label for a damage type |

A provider is called with the chat message and returns `{ opId, pill }` entries. An `opId` of `'*'` fans one modifier across every damage row in the message. See [Visible Modifiers](Visible-Modifiers), [Potency Checks](Potency-Checks) and [Effect Modifiers](Effect-Modifiers).

---

## Conditions (Advanced)

| Function | Description |
|---|---|
| `api.setRollDialogLock(app, locked, reasons)` | Lock or unlock a roll dialog |
| `api.bypassNextFmGate()` | Let the next forced movement skip its gating checks |
| `api.isFMActive()` | Whether a forced movement is currently running |
| `api.deathTrackerExcludedTypes` | Actor types Death Tracker leaves alone. The same set as Death Tracker's own when it is enabled |
| `api.socket` | The module socket, once it is registered |

---

## Notes

- All API functions are available from the browser console during a session.
- Functions that modify world state (update actors, tokens, etc.) require Director privileges or are routed via socket automatically.
- The `api.monsterFilter` predicate library returns composable filter functions for use with `Array.prototype.filter` on actor lists.
