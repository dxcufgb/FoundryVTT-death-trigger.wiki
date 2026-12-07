# Death Trigger Alerts

> **Deprecated.** This module has been merged into **[Dxcufgb's Reminders](https://github.com/dxcufgb/FoundryVTT-reminders/wiki)**. Install Reminders instead; Death Trigger Alerts will not receive further updates. Your list and settings are moved over for you: see [Moving from Death Trigger Alerts](https://github.com/dxcufgb/FoundryVTT-reminders/wiki/Moving-from-Death-Trigger-Alerts). The GM sees a one-time notice about it when a world starts. The pages below are kept for worlds that still use this module.

System-agnostic helper that alerts the GM with a whispered chat card and a sound when an NPC with a death-triggered feature (Undead Fortitude, Death Burst, Death Throes, ...) is reduced to 0 HP, with a button to use that feature.

| | |
| --- | --- |
| **Foundry VTT** | v13 |
| **System** | any (reads HP from the system's main token bar) |
| **Tested with** | dnd5e 5.2.5 |
| **Replaced by** | [Dxcufgb's Reminders](https://github.com/dxcufgb/FoundryVTT-reminders/wiki) |
| **Latest release** | [Releases](https://github.com/dxcufgb/FoundryVTT-death-trigger/releases/latest) |

## Start here

1. [Installation](Installation): install from the manifest URL.
2. [The Alert Card](The-Alert-Card): what the GM gets when a creature drops to 0 HP.
3. [The Death Trigger List](The-Death-Trigger-List): which features count, and adding, removing, exporting and importing them.
4. [Excluding Features](Excluding-Features): stop one feature from triggering the alert.
5. [Settings](Settings): every option.

## For module authors

The [API](API) page covers `game.modules.get("dxcufgbs-death-trigger").api`, the alert card's flags and the list format.

## Help

Something not working? See [Troubleshooting](Troubleshooting) first, then [open an issue](https://github.com/dxcufgb/FoundryVTT-death-trigger/issues).
