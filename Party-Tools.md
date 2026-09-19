# Party Tools

The party sheet is where the Director marks who the heroes are. **Party Tools** adds an **Overview** tab to it that answers three questions about the group as a whole, and carries what it learns into the advancement picker so it is in front of players while they are choosing.

Everything here is on by default and lives under **Party Tools** in the module settings.

## The Overview tab

Three blocks, laid out like the Features tab on a hero sheet.

**Skills** and **Languages** are grouped and collapsible, with a coverage count in each header, so you can see at a glance where the party is thin before opening anything. Skills use the five categories the system defines. Languages use the split from *Heroes* p. 57: the ancestry tables, the human regional languages, and the dead languages.

A solid pill means somebody has it, and a number appears when more than one person does. A dotted, faded pill is a gap. Hovering any pill names who has it.

**Characteristics** is a grid, a row per characteristic and a column per member, with the highest value in each row picked out in bold. There is no party best column, because the standard array means the best is the same number for everyone.

### Followers count

A follower is an item on a hero carrying its own skills, languages and characteristics (*Heroes*, Sages and Artisans). They are counted everywhere a member is. In the tallies they show as "Name, follower of Hero", and in the characteristics grid they sit after the heroes behind a dividing line, with their names in italics.

## Preferred and ignored

The Director can mark any skill or language so the party can see what is worth taking.

- **Left click** a pill to mark it **preferred**. It gains a brighter, heavier border.
- **Right click** to mark it **ignored**. It is struck through and faded back.
- Clicking the same way again clears the mark.

Marks are saved to the party sheet, so they persist and every player sees them.

**Show Languages** turns the whole Languages block off for a table that does not track who speaks what. Skills and characteristics stay.

**Ignore Dead Languages** starts every dead language ignored without the Director marking them one by one. It is off by default, and only supplies a default: right clicking a dead language writes a real mark that overrides it either way.

## In the advancement picker

When a player picks skills or languages during advancement, each option is annotated:

- A **count badge** for options somebody else in the party already has, tooltipped with their names. The hero doing the levelling is left out of that count, so a badge always means somebody else.
- A **star** for preferred and a **crossed circle** for ignored, matching the Overview.

**Players Can Pick Ignored Options** is off by default, which means an ignored option cannot be ticked. It still shows, struck through, so a player can see it was ruled out rather than wonder where it went. The Director is never blocked.

**Warn Players About Ignored Picks** whispers a player when something their character already has is marked ignored, on load and whenever the Director changes the marks. A player who is offline gets it the next time they log in. The whisper always carries the full current list, and it is rewritten or replaced rather than repeated, so it does not pile up.

## Setting the party up

On load the Director is whispered a nudge if the party is missing anybody, with a button that fixes it. If there is no party actor at all, the button creates one and makes it primary first.

Who it adds:

- Every character a player has **assigned in their User Config**. Ownership is deliberately not the test, since a player can own a shelf of actors that are nobody's idea of a party member.
- **Companions**, which nobody assigns in User Config, when their mentor is one of those assigned characters.

If the party has some members but not all of them, the whisper names who is missing. It asks once and stays quiet while that ask is still near the bottom of the log.

## Related Pages

- [Settings Overview](Settings-Overview)
- [Enhanced Abilities](Enhanced-Abilities)
