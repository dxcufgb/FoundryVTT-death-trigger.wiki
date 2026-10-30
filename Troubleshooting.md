# Troubleshooting

**No alert for a player character or companion.**
**Only check non-player creatures** is on by default and skips actors that have a player owner. Turn it off in [Settings](Settings).

**No second alert for the same creature.**
The module only alerts once per "death". If the creature is healed and drops again, it alerts again.

**My system keeps HP somewhere else.**
Set **HP attribute path** in [Settings](Settings) to the path inside `actor.system`. Left empty, the module uses the system's main token bar.

**A feature isn't recognised.**
A feature counts when its name is in [the Death Trigger list](The-Death-Trigger-List) or it is set to *Always a death trigger* on its own sheet. Names are matched ignoring case, apostrophe style and text in parentheses. Right-click the item and choose **Add to Death Trigger list**, or set it to *Always a death trigger* on its sheet; see [Excluding Features](Excluding-Features).

**Removing a feature from the list didn't stop the alert.**
**Remove** first drops only the entries that match the name exactly, so a broad monster entry can still match; a second **Remove** drops that one too. See [The Death Trigger List](The-Death-Trigger-List#adding-and-removing-features).

**I don't see the Add / Remove options when I right-click.**
These options are only shown to the GM.

**Use posts the description instead of using the feature.**
On a system where items can't be used, **Use** posts the feature's description to chat as a normal (not whispered) message.

**No sound.**
Check **Alert sound** and **Alert volume** in [Settings](Settings). An empty **Alert sound** means no sound. The sound is played only for the GMs, when the card is posted.

**The API is undefined in my module.**
The API is set in the module's `ready` hook. Look it up when you need it; see [API](API#from-another-module).

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-death-trigger/issues) with your Foundry and game system versions.
