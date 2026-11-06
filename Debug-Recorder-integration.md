# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. Without the recorder nothing changes. It records only counts, true/false values, document types, the system's package id and the module's own codes. It never records actor, token, item or list-entry names, card text, file names or the HP path text.

**Snapshot**

- `isGM`, `isResponsibleGM`, `activeGMPresent`, `systemId`
- `hpPathSource`: `setting`, `system` or `fallback`
- `soundSet`
- `list`: `present`, `version`, `features`, `matchTypes`, `custom`, `withAliases`, `triggerTypes`, `cacheBuilt`, `cacheSize`
- `alertedActors`
- `checkOutcomes`: the count per detection outcome
- `errors`: counts and the last code

**Breadcrumbs**

- **Detection:** `hp.check`, with the outcome `alert`, `noTriggers`, `playerOwned`, `alreadyAlerted`, `alreadyDown`, `hpNotNumber` or `revived`
- **Alert card:** `alert.post`, `alert.sound`, `card.button`, `card.exclude`
- **Items:** `item.use` (which method was used), `item.use.error`, `item.configure`
- **List:** `list.ensure`, `list.merge`, `list.add`, `list.remove`, `list.import` (`noFile`, `invalid`, `declined` or `replaced`), `list.export`, `list.reset`, `list.error`
