# The Death Trigger list

A feature counts as a death trigger when its name is in the world's **Death Trigger list**.

- The module ships a default list in `data/death-triggers.json`: monster features such as *Undead Fortitude* and *Death Burst*, plus D&D 5E (2014) and 5.5E (2024) class features, feats, species traits, spells and magic items that trigger on death or at 0 HP.
- The first time a GM opens a world with this version, the list is copied into that world. From then on each world has its own copy, and changes in one world don't affect others. Names typed into the old *Death trigger feature names* setting are carried over.
- When a module update adds new entries to the default list, they are added to every world's copy the next time a GM opens it (the GM gets a notification naming them). Each new entry is only added once: if you remove it, it stays removed. Entries you already have, or added yourself under the same name, aren't duplicated.
- Names are matched ignoring case, apostrophe style and text in parentheses, so *Great Weapon Master* matches the entry *Great Weapon Master (Hew)*. Monster entries match anywhere in the name, so *Undead Fortitude (1/Day)* still counts.

## Adding and removing features

Right-click an item in the **Items** sidebar, in an Item **compendium**, or on a **dnd5e actor sheet** (features, spells, inventory) and choose:

- **Add to Death Trigger list** when the item isn't in the list, or
- **Remove from Death Trigger list** when it is.

These options are only shown to the GM.

**Remove** first drops the entries that match the name exactly. Only when there are none does it drop a broad monster entry that matches anywhere in the name, so removing *Relentless Rage* keeps the monster entry *Relentless* (a second **Remove** drops that one too).

## Exporting and importing

**Module settings → Export Death Trigger list** downloads the world's current list as `death-triggers-<world id>.json`.

**Module settings → Import Death Trigger list** lets you pick an exported file and use it in this world. Before anything changes, the GM is warned that the world's current list will be replaced permanently and that this can't be undone, and is asked to confirm. **Yes** replaces the list; **No** closes the dialog and leaves the list as it was. Export the current list first if you might want it back.

From a macro: see [API](API) (`exportList()`, `importList()`, `resetList()` and the rest). The file format is on the [API](API#data) page.
