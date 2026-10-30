# Excluding features

There are three ways to stop a feature from triggering the alert:

- **On the alert card:** click the ban button next to the feature and choose
  - **Only this creature** (this token; shown for unlinked tokens),
  - **All {creature} creatures** (the actor in the sidebar, so every token made from it), or
  - **Remove "…" from the Death Trigger list**.
- **On the feature's sheet** (GM only): the **Death trigger** button in the sheet's header (in the ⋮ menu on dnd5e sheets) lets you choose *Automatic* (follow the list), *Always a death trigger* or *Never a death trigger*. Choose *Automatic* to undo an exclusion.
- **With the context menu:** *Remove from Death Trigger list*. See [The Death Trigger List](The-Death-Trigger-List#adding-and-removing-features).

A feature set to *Always* or *Never* on its own sheet ignores the list.

From a macro: `item.setFlag("dxcufgbs-death-trigger", "trigger", false)` (never), `true` (always), or `item.unsetFlag("dxcufgbs-death-trigger", "trigger")` (automatic).
