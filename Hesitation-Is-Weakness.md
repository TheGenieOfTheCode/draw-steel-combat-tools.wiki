# Hesitation Is Weakness

Offers a hero with **Hesitation Is Weakness** the chance to take their turn right after another hero's, for 1 of their Heroic Resource.

## How It Works

When a hero ends their turn, Combat Tools looks for another hero in the combat who has Hesitation Is Weakness, has not taken their turn yet this round, and has at least 1 of their Heroic Resource (Insight for a Shadow).

If there is one, a chat message says they may take their turn now and what it costs. It has a **Start (name)'s Turn** button, shown to the Director and to the hero's owners.

Clicking it:

1. Spends 1 of the hero's Heroic Resource.
2. Makes the hero the active combatant, so their turn starts straight away.

The message then shows **(Turn Started)**, and any other open offer for that hero closes too. Offers nobody used close at the start of the next round.

> **Visual coming soon**

## Requirements

- The hero must have the **Hesitation Is Weakness** feature on their sheet.
- **Hesitation Is Weakness** must be on in the **Class Features** window, under Shadow. Open it from the Class Features button in Ability Automation.
- **Ability Automation** must be on.

## Settings

| Setting | What It Does |
|---|---|
| Hesitation Is Weakness | Turns the offer on or off |

## Notes

- A hero ending their own turn never offers it to themselves.
- A turn started through Hesitation Is Weakness does not offer it again when it ends, so it cannot chain.
- If the hero has acted or spent their last Heroic Resource since the offer was posted, clicking the button shows a warning instead of starting the turn.
- Players can click the button for their own hero; the Director's game applies it.
- When Draw Steel: Triggers is active this automation stands down. Triggers offers Hesitation Is Weakness on its Trigger Stack instead, so this chat message is not posted.
