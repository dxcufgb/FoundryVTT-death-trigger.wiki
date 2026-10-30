# The alert card

Alerts the GM when a creature with a **death-triggered feature** is reduced to 0 HP, such as
*Undead Fortitude* (zombies), *Death Burst* (mephits), *Death Throes*, *Relentless* or *Rejuvenation*.

- The GM gets a whispered chat card: **"{creature} got reduced to 0 HP, remember the death trigger!"**, with a sound.
- The card has a **Use** button for each matching feature (in dnd5e this is the same as using it from the sheet) and a button to open the feature's sheet. On a system where items can't be used, **Use** posts the feature's description to chat as a normal (not whispered) message.
- Only alerts once per "death"; if the creature is healed and drops again, it alerts again.
- System agnostic: reads HP from the system's main token bar (or a path you set). Tested with dnd5e 5.2.5.

A feature counts as a death trigger when its name is in [the Death Trigger list](The-Death-Trigger-List). The ban button next to each feature on the card excludes it; see [Excluding Features](Excluding-Features).

The sound, its volume, the HP path and whether player-owned actors are checked are set in [Settings](Settings).
