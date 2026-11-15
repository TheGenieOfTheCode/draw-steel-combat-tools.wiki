# Module API

The full DSCT API is available at `game.modules.get('draw-steel-combat-tools').api`. Intended for macro authors and module developers.

---

## Forced Movement

| Function | Description |
|---|---|
| `api.forcedMovement(options)` | Execute a forced movement programmatically |
| `api.forcedMovementUI()` | Open the Forced Movement panel |

Every forced movement chat message carries flags for logs under `flags['draw-steel-combat-tools']`: `isFmUndo`, `targetTokenId`, `targetSceneId`, `finalPos` (`x`, `y`, `elevation` of the landing square), `noMove` when the move was cut to 0 squares, and `fmLog`, which holds `movement` (push, pull or slide), `vertical`, `moved` (squares actually moved) and `source` (`name`, `src`, `tokenId`, `sceneId` of the creature that caused it, or null). A message covering several creatures has `isCombined` and an `entries` list, each entry with its own `fmLog`.

---

## Movement Handlers

Another module can take over forced movement, teleports or falls. Each registration replaces the last, and registering `null` hands the job back to Combat Tools.

| Function | Description |
|---|---|
| `api.registerForcedMovementHandler(handler)` | `handler.forcedMovement(options)` runs every push, pull and slide, from enrichers, rows and the panel. `handler.bypassNextFmGate()` is called in place of Combat Tools' own. An optional `handler.ownsMessage(message)` returning true makes Combat Tools leave that chat message's undo alone |
| `api.registerTeleportHandler(handler)` | `handler.teleport(tokenDocument, { distance, color, duration, adjacentTo })` runs every teleport except moving a creature into another's space, and returns an id. An optional `handler.teleswap(documentA, documentB, { distance, color, duration })` runs swaps and returns an object of ids keyed by token ID. An optional `handler.undo(tokenDocument, id)` lets an advanced enricher undo either |
| `api.registerFallHandler(fn)` | `fn(token, targetElevation, { silent, skipConfirm })` replaces `api.fall` everywhere |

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
| `api.presetChoose(ability, picks)` | Answer an ability's [Choose](Choose) prompt ahead of its next use. Returns true when the picks fit |
| `api.squadAttack(ability, assignments)` | Use a minion squad's ability with each minion's target already chosen. `assignments` is a Map, or a list of pairs, from minion token ID to target token ID |
| `api.globalModifiers.addRoll(message, modifiers)` | Add power roll modifiers to every target of an ability's chat message |
| `api.globalModifiers.addDamage(message, modifiers)` | Add damage modifiers to every target of an ability's chat message |

`ability` is the ability item or its UUID. `picks` is a choice's name or index, a list of them for a Choose effect that picks several, or an object keyed by Choose effect name or ID when the ability has more than one. The picks last 5 minutes.

The modifiers for `globalModifiers` take the same shape as the ones on [Visible Modifiers](Visible-Modifiers#for-module-developers), such as `{ kind: 'edge', amount: 1, reason: 'Flanking' }` for a roll or `{ kind: 'half', label: 'Shield' }` for damage. Both work on Draw Steel 1.1 and 1.2, and return how many modifiers were added. On 1.2 they go into every target section, and a roll modifier of kind `potency` changes the potency of each target's effects. See [Result Modifiers](#result-modifiers-draw-steel-12).

### Ability flags

These flags go on an ability item under `flags['draw-steel-combat-tools']`.

| Flag | Value | What it does |
|---|---|---|
| `chainTargets` | `{ links, range }` | After the roll, the user picks up to `links` more creatures or objects one at a time, each within `range` squares of the last, and each joins the targets with the same power roll |
| `spendTargets` | `{ max, per }` | The ability can take up to `max` extra targets, each costing `per` of its Spend. The ability window's Spend starts at what the extra targets need |
| `openingReach` | `true` | Targets out of sight can still be picked when a path through an opening reaches them within range. The picker draws the path |
| `templateSpawn` | `{ name, uuid }` | Placing the ability's area also places a hidden object token of that name filling it, removed with the area. The object actor is found by name, or created by the Director from `uuid`. Needs **Clear Placed Areas** on |

---

## Advanced Enrichers

`api.advancedEnrichers.registerKind(enricherId, kind)` gives another module's enricher the faces, apply and undo of [Advanced Enrichers](Advanced-Enrichers).

`enricherId` is the `id` of an enricher in `CONFIG.TextEditor.enrichers`. It needs an `onRender`, and has to be registered before `registerKind` is called.

| Field | Required | What it does |
|---|---|---|
| `id` | Yes | A name for the kind |
| `applyMany(ctx, docs)` | Yes | Applies the enricher to these token documents and returns `{ [tokenUuid]: record }`. A target with a record counts as applied. `ctx` holds `message`, `a` (the link) and `st` (the stored state) |
| `undo(doc, record)` | No | Undoes it for one target, given the record `applyMany` returned |
| `recipient` | No | `'targets'` (the default) starts with the chat message's targets, `'speaker'` starts with the user |
| `chipIcon` | No | A Font Awesome class, or a function of the link returning one |
| `test(element, a)` | No | Narrows which of this enricher's links the kind handles, when one enricher has several kinds |

```js
Hooks.once('setup', () => {
  game.modules.get('draw-steel-combat-tools')?.api?.advancedEnrichers?.registerKind('my.enricher', {
    id: 'myKind',
    recipient: 'speaker',
    async applyMany(ctx, docs) {
      const out = {};
      for (const doc of docs) out[doc.uuid] = { done: await doMyThing(doc, ctx.a.dataset) };
      return out;
    },
    undo: async (doc, record) => undoMyThing(doc, record),
  });
});
```

A chat message created with `flags['draw-steel-combat-tools'].autoApply` set to true treats every advanced enricher on it as one that applies automatically, so **Apply My Abilities Automatically** applies them all when it runs on that message.

---

## Services

Combat Tools offers these through CTLib's `services`, and asks for two that another module can offer. Call them with `ctlib.services.get(name)?.(...)`.

| Service | Offered by | What it does |
|---|---|---|
| `undoAutoEnrichers(message)` | Combat Tools | Undoes every applied advanced enricher on a chat message |
| `reapplyDamageRow(message, targetKey)` | Combat Tools | Clicks the Target Damage apply damage button again for one target, on a chat message that was applied automatically. Returns true when it did |
| `redealDamageRow(message, targetKey)` | Combat Tools | Undoes and reapplies the damage for one target, for instance after adding a modifier. Returns true when it did |
| `undoDamageRow(message, targetKey)` | Combat Tools | Undoes the damage for one target and leaves it unapplied, so a modifier can be added before it is applied again. Returns true when it did |
| `jumpToReach(casterToken, { range, candidates })` | Another module | Called and awaited before the target picker opens when nothing is in range, so the caster can be moved first. `candidates` are the token documents the ability could target at any distance |
| `canJumpToReach(casterToken, { range, candidates })` | Another module | Asked when nothing is in range. Returning true opens the target picker instead of warning that there are no valid targets |

`targetKey` is Target Damage's key for the target: the token's UUID with every `.` turned into `__`. The three damage row services are offered only while Target Damage is active, on Draw Steel 1.1.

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

`api.rollDialog.addPill` and the damage modifier helpers work on both systems. The functions that write to a chat message by `targetKey`, the provider, `damagePills.setEnabled` and `extraDamage` work with Target Damage, on Draw Steel 1.1. On Draw Steel 1.2, use [Result Modifiers](#result-modifiers-draw-steel-12) instead.

| Function | Description |
|---|---|
| `api.rollDialog.addPill(app, options)` | Add a modifier to an open roll dialog |
| `api.rollDialog.addResultPill(messageId, targetKey, pill)` | Add a modifier under one target's result on a message already in chat, including a Base Roll or a potency change. Draw Steel 1.1 |
| `api.rollDialog.extraBanes(app)` | The banes Combat Tools' own modifiers will add to an open roll dialog, such as Cover, as `{ global, targets }` with `targets` keyed by token id. Useful before the dialog renders |
| `api.rollDialog.potencyVerdict({ actor, characteristic, value, shift, force, resistWith })` | Run the potency check for one target, returning the potency, the target's score and whether it is affected |
| `api.rollDialog.potencyEffectsOf(messageId, targetKey)` | List the effects with a potency that a message applies to one target, as `{ effectId, label }`. Draw Steel 1.1 |
| `api.damagePills.registerProvider(fn)` | Register a provider of extra damage modifiers. Draw Steel 1.1 |
| `api.damagePills.setEnabled(message, { targetUuid, label, enabled })` | Switch a provider's damage modifier off or back on, by its label: the one for `targetUuid`, or the message-wide one when it is left out. Draw Steel 1.1 |
| `api.extraDamage.add(message, { targetUuid, id, amount, type, label, enabled })` | Add a separate damage row of its own type for one target. Draw Steel 1.1 |
| `api.extraDamage.setEnabled(message, { targetUuid, id, enabled })` | Switch such a row off or back on. Draw Steel 1.1 |
| `api.damagePills.open(config)` | Open the damage modifier editor directly |
| `api.damagePills.fold(base, pills)` | Compute the final amount from a base and a modifier list |
| `api.damagePills.displayList(pills)` | Resolve a modifier list into what should be shown |
| `api.damagePills.pillType(pills)` | Read the damage type a modifier list overrides to |
| `api.damagePills.typeLabel(type)` | Localized label for a damage type |

`addPill` takes negative amounts too: `{ kind: 'bane', amount: -1 }` negates a bane on that row.

A provider is called with the chat message and returns `{ opId, pill }` entries. An `opId` of `'*'` fans one modifier across every damage row in the message. See [Visible Modifiers](Visible-Modifiers), [Potency Checks](Potency-Checks) and [Effect Modifiers](Effect-Modifiers).

---

## Result Modifiers (Draw Steel 1.2)

On Draw Steel 1.2, `api.resultModifiers` adds and switches the modifiers in each target's section of an ability chat message. See [Target Sections](Target-Sections).

`target` is a token, a token document, an actor, a UUID, or the section's part ID. The `add` calls return true when they added the modifier, and false when the section was not found. Damage, power roll, potency and forced movement modifiers are also skipped, returning false, when the same one is already there.

| Function | Description |
|---|---|
| `api.resultModifiers.active()` | True on Draw Steel 1.2 with Target Damage off, when the functions below do anything |
| `api.resultModifiers.partFor(message, target)` | The target's section. With no target, the ability's own result |
| `api.resultModifiers.pills(message, target)` | The section's modifiers, as `{ partId, roll, damage }`, where `damage` is keyed by roll index |
| `api.resultModifiers.addDamage(message, target, pill, { index })` | Add a damage modifier, such as `{ kind: 'delta', value: 2, label: 'Fire Surge', src: 'Ash' }`. `index` picks the damage roll, the first by default |
| `api.resultModifiers.setDamageEnabled(message, target, { label, src, kind }, enabled)` | Switch damage modifiers with that label off or back on |
| `api.resultModifiers.addRoll(message, target, pill)` | Add a power roll modifier, such as `{ kind: 'edge', amount: 1, reason: 'Flanking' }`. The tier and damage are worked out again |
| `api.resultModifiers.setRollEnabled(message, target, { reason, src, kind }, enabled)` | Switch power roll modifiers with that reason off or back on |
| `api.resultModifiers.addPotency(message, target, { amount, reason, src, effectId })` | Raise or lower the potency of the target's effects, or of one effect with `effectId` |
| `api.resultModifiers.potencyEffects(message, target)` | List the target's effects with a potency, as `{ effectId, label }` |
| `api.resultModifiers.addEffect(message, target, pill)` | Add an applied effect modifier, with `effectId` and a `kind` of `effectEnd`, `saveMod`, `recurAmount`, `recurMult`, `recurType` or `recurIgnore` |
| `api.resultModifiers.addForced(message, target, { distance, label, desc, src, changes }, { index })` | Add a forced movement modifier. `distance` adds squares, and `changes` sets fields such as `movement`, `vertical` or `ignoreStability` |
| `api.resultModifiers.setForcedEnabled(message, target, { label, src }, enabled, { index })` | Switch forced movement modifiers with that label off or back on |
| `api.resultModifiers.addTarget(message, token)` | Add a target section for another creature, with the same power roll as the others |
| `api.resultModifiers.sections(message, target)` | Every modifier in the section, ready to show: `{ partId, roll, damage, forced, effects }`. `damage` and `forced` are keyed by index, `effects` by effect id. Each pill is `{ key, text, short, sub, note, global, off, tone, locked, srcTokenIds, lineFrom, lineStyle }`, where `note` is a line or list of lines for the tooltip, such as what a negated pill negates, `global` marks a global modifier shown in this target's section, where `tone` is `edge`, `bane`, `plus`, `minus` or `neutral`, `locked` is true while the result it belongs to is applied, and `srcTokenIds` lists the tokens it came from. Put the ids on the pill as `data-src-token-id` (one) or `data-src-token-ids` (comma separated), with `data-line-from` and `data-line-style` when given, and hovering it inside a chat message lights up those tokens and draws the source lines |
| `api.resultModifiers.toggle(message, target, key, enabled)` | Switch the pill with that `key` off or on, exactly as clicking it in its window does. Leave out `enabled` to flip it. Returns false for a locked pill |
| `api.resultModifiers.globalPills(message)` | The global power roll modifiers of a message with more than one target, in the same shape as `sections` |
| `api.resultModifiers.toggleGlobal(message, key)` | Switch a global modifier off or on for every target that is not applied yet |
| `api.resultModifiers.open(message, target, section, index)` | Open a modifier window: `section` is `roll`, `damage`, `forced` or `effect`, and `index` is the damage or forced movement index, or the effect id. Returns false while that result is applied |

Every modifier can carry `src` (the name of what caused it), `srcTokenId`, and `source` (`'trigger'`, `'surge'` or `'manual'`), which the tooltips show.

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
