# Teleport

Teleport moves a token across the battlemap without travelling the space between, in three modes: to a free square, swapping places with another token, or landing next to one.

> **Visual coming soon**

## Opening the Panel

Click the **Teleport** button in the token controls, or call `api.teleportUI()`. The button can be hidden with the **Show Teleport Button** setting while leaving the rest of the tool working.

The panel shows the token that will teleport and, next to it, the token you have targeted. The teleporting token is whichever one you have selected. If you have none or several selected, use **Pick Token** to choose one on the canvas and pin it.

Holding **Shift** when clicking Execute teleports the token you have targeted rather than the one you have selected.

## Modes

| Mode | What it does | Needs a target |
|---|---|---|
| Teleport | Moves the token to any free square within the distance | No |
| Teleswap | Swaps the two tokens' places, keeping their elevations | Yes |
| Adjacent | Moves the token to a free square touching the target | Yes |

Teleswap checks that the two tokens are within the distance of each other, and that both destinations are actually free, before it moves anything. If either end is blocked, nothing happens and it says so.

The parameters below the mode buttons control the distance, whether the token fades out and back in, the color of that phase effect, and how long it takes.

## Choosing a Destination

Teleport uses the shared [picker overlay](Target-Pickers). The scene dims, valid squares are lit through it, and the square under your cursor fills in the teleport's phase color.

A square is a valid destination when:

- No living creature occupies it. Objects are an exception; you can land on one, and defeated tokens do not block at all.
- Nothing solid stands there. An obstacle tile blocks unless it is broken or an open door.
- Anything you would land on top of is within reach. You can teleport onto a wall or platform, but not onto a surface higher above you than the teleport's own distance.

If the destination is above the ground, the token falls after arriving, through the same falling chat message as forced movement, and **Undo Teleport** takes back the fall too. A square with a creature in it is only off limits when the token would arrive at that creature's height, so you can teleport into the air above someone and fall onto them. See [Vertical Movement & Falls](Vertical-Movement-and-Falls).

## What Teleporting Clears

A teleporting token leaves behind anything that depended on where it was standing:

- Any grab it is part of ends, whether it was the one holding or the one held
- The **grabbed**, **restrained**, and **prone** conditions are removed

All of this is recorded so that undoing the teleport puts it back.

## Undo

Every teleport posts a chat message with an undo button. Undoing restores position and elevation, and reapplies the grabs and conditions that were cleared.

Teleswap undo is a single action that moves both tokens back together.

If the token teleports again, the older message expires, so you cannot undo your way back through a chain into a stale position. With **Undo Expiration Check** enabled, an undo also expires if the token has been moved by other means since.

## The Teleport Enricher

You can put a teleport link directly into an ability description or journal entry:

```
[[/teleport 5]]
[[/teleswap @P+3]]
[[/teleport 3 adjacent]]{Blink Behind}
```

The first number is the distance, which can also be a formula reading the actor's characteristics. Adding `swap` or `adjacent`, or writing `[[/teleswap]]`, sets the mode. See [Enrichers](Enrichers#teleport) for every option.

In a journal, clicking it teleports your selected token, and swap and adjacent use your targeted token as the other end.

In a chat message with [Advanced Enrichers](Advanced-Enrichers) on, the enricher shows faces for the creatures that teleport: the user when the sentence before it says "you", otherwise the chat message's targets. Swap and adjacent use the user, or the `source=` creature, as the other end, so `[[/teleport 5 swap]]` after "the target" swaps the target with the user. Its cog changes the distance and the mode for each target, and clicking a face again undoes that teleport.

## The Flat Teleport Effect

Abilities can carry teleportation as a [flat effect](Flat-Effects#teleport), which puts a teleport enricher in the ability's text with no power roll involved. Its distance can read the actor's characteristics as well as `@spend`, so an ability that scales with what you spend beyond its cost teleports further when you spend more.

On top of the three modes, it can move a creature the user picks into the target's space, and it can teleport the target instead of the user. **Partner Keywords** and **Partner Can Be** limit which creatures can be the other end of a swap or an adjacent teleport, for abilities that only work with minions or with creatures of a certain kind.

## Teleport Buttons on Abilities

When an ability message mentions teleporting anywhere in its text, DSCT adds a **Teleport** button to that message which opens the panel. It is a shortcut rather than an automation: the ability does not fill in a distance, so this is most useful for abilities whose teleport you would otherwise have to set up by hand.

An ability with a flat Teleport effect does not get this button, since its enricher already does the job. For an ability that should teleport with a set distance and no setup, use the [flat effect](Flat-Effects#teleport) or an enricher in its description.

## Burst Teleport

`api.burstTeleport()` teleports everything within a radius of a source token, one at a time. You choose which token moves next and where it goes, and each destination is reserved as it is taken so two tokens cannot be sent to the same square.

| Option | Meaning |
|---|---|
| `sourceId` | The token at the center. Defaults to your selected token |
| `radius` | How far the burst reaches, in squares. Defaults to 2 |
| `filter` | Which tokens are caught in it |
| `excludeSource` | Leave the center token where it is |

## Settings

| Setting | What It Does |
|---|---|
| Teleport Tool | Shows the toolbar button, and the automatic Teleport button on ability messages |
| Show Teleport Button | Show or hide the toolbar button on its own |

Teleport also follows the shared movement settings: **Resolve Falls Automatically**, **Fall Damage Cap**, and **Undo Expiration Check**.

## API

| Function | Description |
|---|---|
| `api.teleportUI()` | Open or close the Teleport panel |
| `api.teleport(options)` | Run a teleport directly. Called with no options, it opens the panel instead |
| `api.burstTeleport(options)` | Run a burst teleport |

`api.teleport()` accepts `distance`, `sourceId`, `targetId`, `mode` (`normal`, `swap`, or `adjacent`), `animate`, `colorHex`, and `duration`. In swap and adjacent modes it uses `targetId`, or your single targeted token if you leave it out.

Another module can take over teleports with `api.registerTeleportHandler`, see [Module API](Module-API#movement-handlers).

## Related Pages

- [Flat Effects](Flat-Effects)
- [Advanced Enrichers](Advanced-Enrichers)
- [Target Pickers](Target-Pickers)
- [Vertical Movement & Falls](Vertical-Movement-and-Falls)
- [Grab System](Grab-System)
- [Enrichers](Enrichers)
- [Module API](Module-API)
- [Settings Reference](Settings-Reference)
