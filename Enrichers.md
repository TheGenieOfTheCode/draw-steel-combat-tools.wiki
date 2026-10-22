# Enrichers

DSCT adds a `[[/teleport]]` inline enricher you can use in ability descriptions, journal entries, and chat messages to create a clickable teleport button.

## Teleport Enricher

```
[[/teleport <distance> <options>]]{optional label}
```

Clicking the link opens the [Teleport](Teleport) panel pre-filled with the specified distance. If a fixed source is specified, that token is targeted directly without requiring a selection.

Adding `swap` or `adjacent` sets the teleport mode. Both of those modes need a second token as the other end, so target exactly one token before clicking. The link says so in its tooltip.

### Arguments

Arguments are space-separated. Distance should come first; all other arguments are order-independent.

| Argument | Type | Description |
|---|---|---|
| `N` | Number | Distance in squares |
| `@m`, `@a`, `@i`, `@p`, `@v`, `@r` | Formula | Distance derived from the actor's characteristic (Might, Agility, Intuition, Presence, Vitality, Reason) |
| `@spend` | Formula token | Replaced at runtime with the Malice spent value from the chat message |
| `true` / `false` | Boolean | Enable or disable the teleport animation |
| `#rrggbb` | Hex color | Particle color for the teleport animation |
| `N` (second number) | Number | Animation duration in milliseconds |
| `swap` or `teleswap` | Keyword | Swap places with the targeted token instead of teleporting to a free square |
| `adjacent` | Keyword | Teleport to a free square next to the targeted token |
| Token ID or `Actor.actorId` | String | Pin the enricher to a specific token; bypasses the current selection |

### Custom Labels

Append `{Your Label}` after the closing `]]` to override the default button text. Characteristic substitutions (`@m`, `@p`, etc.) resolve inside labels too.

### Examples

```
[[/teleport 5]]
```
Teleport 5 squares using the selected token.

---

```
[[/teleport @p+3]]
```
Teleport a number of squares equal to the actor's Presence + 3.

---

```
[[/teleport 7 #ff4400 1200]]{Blink Strike}
```
Teleport 7 squares with a red particle effect over 1.2 seconds, labeled "Blink Strike".

---

```
[[/teleport @spend+5]]
```
Distance scales with Malice/Heroic Resources spent. Useful in some Malice features and particularly some level 1 class features.

---

```
[[/teleport 5 swap]]
```
Swap places with the targeted token, if it is within 5 squares.

---

```
[[/teleport @a adjacent]]{Shadow Step}
```
Appear next to the targeted token, within a number of squares equal to the actor Agility, labeled "Shadow Step".

### Shift-Click

Holding **Shift** when clicking the enricher teleports the currently targeted token instead of the selected one. This does not apply to the swap and adjacent modes, which already use your target as the other end.

## System Apply Enrichers

The Draw Steel system uses `[[/apply]]` enrichers in ability descriptions to produce condition buttons. DSCT does not add these, but it can take them over.

With **Replace Apply Enrichers in Ability Text** enabled, the system buttons in ability chat messages are turned into plain text, and DSCT injects its own apply buttons in their place. Those buttons know which token they belong to, respect the DSCT condition automation, and gain an undo. Turn the setting off to leave the system enrichers alone.

The [Damage & Conditions panel](Damage-and-Conditions-Panel) also writes an `[[/apply]]` enricher into the message it posts to chat, so the condition can be applied by whoever it lands on.
