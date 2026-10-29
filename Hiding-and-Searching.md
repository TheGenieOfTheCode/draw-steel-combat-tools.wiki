# Hiding and Searching

Hide and Search are both maneuvers (*Heroes*, Hide and Sneak p. 258 to 259). They ship as **enhanced abilities**, so they appear on every actor and post a message you can act on. See [Enhanced Abilities](Enhanced-Abilities) for how they get there.

## Hiding

Using **Hide** works out who could lose track of you, asks the Director which of them actually has, and applies the result.

The module first strikes off anyone you cannot hide from: creatures with a clear view and nothing in the way, and creatures whose own features say nobody can hide from them at all. What is left goes to the Director in the [Observation Picker](Observation-Picker), coloured by whether the module thinks each one has lost you. The Director's answer is final.

You end up **Hidden from** whoever the Director says was not watching, individually. Cancelling the picker abandons the Hide rather than falling back to a guess.

### What breaks it

Being hidden ends when you do something that would give you away:

- moving, unless you are sneaking
- using an ability
- being forced to move
- teleporting

Each of those is configurable. You can have hiding end outright, or have the module ask you first, per event. When something does reveal you, the whisper telling you so says **which rule did it**.

### Sneaking

Sneaking is in the book (*Heroes* p. 259). What is a house rule is allowing it during an encounter, which is what **Sneaking in Combat** does. It is off by default.

With it on, moving while hidden applies the **Sneaking** condition instead of revealing you. The module creates and removes that condition itself, so you are not left with a stray status in your palette.

It has two modes. **Every Square of the Move** scans the whole route and reveals you if any square along it was in the open. **Start and End of the Move** only looks at each end. The first is stricter and slower, the second forgiving and fast.

## Searching

**Search** rolls the Intuition test for you and puts a row on the message for each creature that might be found.

The Director, or the owner, rolls each hidden creature from its own row. Beating it reveals that creature. The searcher can then **point it out to allies within 10 squares**, which reveals it to them as well without anyone rolling again.

A hero token rerolls the test in place, on the message.

With **Fully Hide** on, the hidden section of the Search message stays locked for players until somebody is found, so the message does not leak the answer.

Every name on the message pings its token when you click it. Hold shift and the ping pulls everyone else to it as well.

### Hidden terrain objects

Some terrain objects are hidden, and the same Intuition test finds them (*Monsters* p. 331). Objects never roll against you. How far you reach depends on the test alone:

| Test | You find hidden terrain objects |
|---|---|
| 11 or lower | adjacent to you |
| 12 to 16 | within 5 squares of you |
| 17 or higher | within 10 squares of you |

Mark an object hidden by giving its token the **Hidden** condition. The module treats any actor of type object this way. You need line of effect to what you find, so an object behind total cover stays hidden however well you roll.

Found objects go to the searcher, and **point out** shares them with allies exactly as it does creatures.

**Fully Hide Hidden Objects** is the sibling of the creature setting and is **on** by default, which is the opposite of how creatures are treated. Where a hidden object sits is the whole point of searching for it, so until somebody finds one it is not drawn for players at all. The Director always sees every object.

Nothing else reveals a hidden object. Moving it, ending the encounter and the ordinary reveal rules all leave it alone, so only a successful search or the Director removing the condition brings it out.

## Being revealed

**Auto Reveal** decides whether losing your hiding place is automatic or asked about. When it asks, the prompt waits for the number of seconds you set before deciding for you, so play does not stall on somebody being away from the keyboard.

## Stealth markers

**Stealth Markers** draw who is hidden from whom on the canvas, so the Director can see the state of play without clicking through tokens. They respect Fully Hide, so a player never sees a marker that gives away something the rules are hiding from them.

## Related Pages

- [Stealth Overview](Stealth-Overview)
- [The Observation Picker](Observation-Picker)
- [Cover and Concealment](Cover-and-Concealment)
