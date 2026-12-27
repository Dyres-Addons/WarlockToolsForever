# CurseForge listing

Copy-ready text for the CurseForge project form. Keep it aligned with README.md
and the tested client; do not advertise clients or versions that have not been
tested.

## Project fields

| Field | Value |
| --- | --- |
| Name | Warlock Tools Forever |
| Class | Addons |
| Main category | Warlock. Keep it identical to the TOC `## Category`, which groups the AddOn in the in-game AddOn list. |
| Additional categories | Bags & Inventory (CurseForge allows up to 4; unrelated ones can send the project back for changes). |
| Author shown | Dyre, set through the CurseForge account's username |
| License | MIT License |
| Logo | artwork/warlock-tools-forever-logo.png (1024 x 1024) |
| Source | https://github.com/Dyres-Addons/WarlockToolsForever |
| Issues | https://github.com/Dyres-Addons/WarlockToolsForever/issues |
| Donation | Ko-fi, https://ko-fi.com/dyre_janelle (the project's Donation field) |
| Relations | Dyre's Toolkit (`dyres-toolkit`), Dyre's Shields Up (`dyres-shields-up`), Dyre's Buff Reminders (`dyres-buff-reminders`), and Dyre's Debuff Tracker (`dyres-debuff-tracker`, project 1777574), Required Dependency (1.3.0: the shield display, cooldown chimes, Nightfall sound, and Demon Armor reminder moved to the first two; 1.11.0: the DoT tracker, DoT damage prediction, the smart curse, and the Control bar moved to Dyre's Debuff Tracker; Dyre's Sounds is no longer needed); Weapon Skills Forever (`weapon-skills-forever`), Optional Dependency. Each CI upload sends them (`RELATIONS` in scripts/publish_curseforge.py); set them on the project too if the form asks. Dyre's Threat and Combat Tools (`dyres-threat-and-combat-tools`): Optional Dependency since 1.19.0 (the pet taunt warning). |

## Summary

Soul Shard cleanup, one-click stones, a DoT tracker, a Fear and Banish bar, procs, and reminders for Warlocks. For WoW: Forever and Classic Era.

## Screenshots

Upload the PNG files in the project's Images (Media) tab, each with its title
and caption. CurseForge's support pages state no format for these images
(only the logo must be a PNG), so use the PNGs. Every file is in this
repository, also the shots that show a companion AddOn's feature.

| File | Title | Caption |
| --- | --- | --- |
| artwork/screenshots/shard-counter-and-stones.png | Shard counter and Stones bar | Your Soul Shard count sits right above the Stones bar, with your Soulstone and Healthstone one click away. With Dyre's Buff Reminders installed, the Demon Armor icon above them glows when your armor is off. |
| artwork/screenshots/healthstone-tooltip.png | One-click Healthstones | Left-click uses your Healthstone, right-click makes one, and middle-click uses your best one on yourself. The tooltip tells you what each click does right now. |
| artwork/screenshots/stones-bar-column.png | Stones bar as a column | Unlock your frames and click the arrow on the Stones bar to switch it between a row and a column. |
| artwork/screenshots/soul-shards-tooltip.png | Your shard limit | Hover the shard counter to see your shards and your limit. Right-click it to delete every shard above your limit. |
| artwork/screenshots/demon-armor-reminder.png | Demon Armor reminder | With Dyre's Buff Reminders installed, your Demon Armor icon glows when your armor is off. Click it to put your armor back on. |
| artwork/screenshots/dots-and-dies.png | DoTs and DIES | With Dyre's Debuff Tracker installed, your DoTs show on the mob's nameplate, your target frame, and the tracker. DIES shows up when your DoTs will finish the mob, so you can stop casting and move on. |
| artwork/screenshots/dot-tracker-looks.png | DoT tracker looks | With Dyre's Debuff Tracker installed, pick the DoT tracker's look. Bars gives each DoT a bar with the time left, and Compact puts each mob on one short row. Both show DIES when your DoTs will finish the mob. |
| artwork/screenshots/dot-tracker-bars.png | DoT tracker bars | With Dyre's Debuff Tracker installed, the DoT tracker shows your target's name and health, then a bar for each of your DoTs with the time left. Your DoTs show under the target frame too, and DIES shows on both when your DoTs will finish the mob. |
| artwork/screenshots/dot-tracker-compact.png | DoT tracker, Compact | With Dyre's Debuff Tracker installed, pick the Compact look for a smaller tracker: one row per mob with its health bar and an icon for each DoT. DIES shows beside the row when your DoTs will finish the mob. |
| artwork/screenshots/demonic-brand.png | Demonic Brand | With Dyre's Debuff Tracker installed, a red pentagram shows over the mob your Searing Pain branded, so you know your demon's next attack on it gets the bonus. |
| artwork/screenshots/righteous-fury-warning.jpg | Warnings in a group | In a group where you aren't the tank, a message on screen tells you to turn off what could pull mobs off the tank. You get one for your Voidwalker's taunt on autocast, and this Paladin got one for Righteous Fury. |
| artwork/screenshots/sacrifice-shield.png | Sacrifice shield | With Dyre's Shields Up installed, your Voidwalker's Sacrifice shows as a purple crescent beside you, with the amount it can still absorb. |
| artwork/screenshots/settings-main.png | One settings page | Warlock Tools Forever's main page has an on and off switch for every part, from Soul Shards to Reminders, so you turn on only what you use. |
| artwork/screenshots/settings-dot-tracker.png | Settings: DoT Tracker | With Dyre's Debuff Tracker installed, set up the DoT tracker right from Warlock Tools Forever's settings: the look, empty slots, and each panel's health text, frame, size, and the way it grows. |
| artwork/screenshots/settings-crowd-control.png | Settings: Crowd Control | Keep the Fear and Banish macros, show timers on nameplates, pick the Banish marker, and choose which crowd control your group hears about. |
| artwork/screenshots/settings-chimes.png | Settings: Chimes | With Dyre's Buff Reminders installed, a chime tells you when Death Coil, Howl of Terror, Shadow Ward, and your other cooldowns are ready. Pick a sound for each one. |

## Description

Paste this with the description editor in Markdown mode. Pasted into the rich
text editor, the headings, bullets, and bold show as raw, escaped markdown.

Per-file changelogs need no manual text: each CI upload uses the version's
`CHANGELOG.md` section, through `release-notes.md`.

```markdown
I play a Warlock, and I got tired of juggling a pile of separate AddOns and a bag full of Soul Shards just to do the basics well. **Warlock Tools Forever (WTF)** is my answer. It's one AddOn with one settings page, and it covers everything I use, from shard cleanup to DoT tracking to a warning when your Voidwalker is about to pull aggro off the tank.

Some of it comes from five of my other AddOns, and the CurseForge app installs all five with Warlock Tools Forever: Dyre's Toolkit, Dyre's Shields Up, Dyre's Buff Reminders, Dyre's Debuff Tracker, and Dyre's Sounds. Each one does one job well and works on every class that needs it, and Warlock Tools Forever brings them together as an integrated suite that gives Warlocks the tools they need for the best experience possible. The whole suite's settings show right on WTF's pages. Each part has its own on/off switch on WTF's main page, so you can turn on only what you want without disabling them in the AddOn list.

### Soul Shards
- WTF deletes the extra shards that Drain Soul and Shadowburn create. Your limit matches your soul bags, or you can set your own.
- Shards you bring in yourself from the bank, mail, or a trade are never deleted. In a dungeon or raid, WTF cleans up the extras you got inside as you leave.
- The **shard counter** shows how many shards you have. It turns red when you're running low and green when you're at your limit.
- Right-click the counter to delete every shard above your limit.

### Stones
- The **Stones bar** has Soulstone, Healthstone, Spellstone, and Firestone buttons. Left-click uses your best stone, and right-click makes one. You can lay it out as a row or a column.
- On Forever, Spellstones and Firestones go on your weapon. Their buttons glow when you carry one and your weapon has neither on (needs Dyre's Toolkit).
- Target a friend and left-click the Healthstone button, and WTF trades them the best Healthstone they can use. If you don't have one for them, it makes one first.
- WTF keeps two macros up to date for your action bars, **! Healthstone** and **! Soulstone**.
- WTF remembers who has your Soulstone and tells you when it ends. It also reminds you when no Soulstone is up or you're out of Healthstones.

### Announcements
- When you summon someone, Soulstone them, or trade them a Healthstone, WTF tells your group or whispers that player. You can edit every message or turn it off.
- WTF emotes when you make a Healthstone or a Soulstone.

### Your demon's whip
- **Mute the demon's whip** stops your Succubus or Incubus from cracking that whip in your ear. It's off until you turn it on. Their voices stay, but other whips that use the same sounds go quiet too.

### DoTs and crowd control, with Dyre's Debuff Tracker installed
- The **DoT tracker** shows your DoTs on your target, your focus, and every other mob you've DoTed. It covers your curse, Corruption, Immolate, Siphon Life, and your Bane, in the colors and order you pick. Each DoT has its own Track checkbox, so you can leave out the ones you don't need.
- **Nameplate dots** show you at a glance which mobs still need a DoT.
- A block on the mob's health bar shows the damage your DoTs still have to deal. **DIES** shows up when that damage will finish the mob, so you can stop casting and move on.
- With the **smart curse**, a plain click on the Curse slot casts Curse of the Elements. Hold Ctrl for Tongues, Shift for Recklessness, or Ctrl+Shift for Weakness. A letter on the slot shows the best curse for the mob: T for Tongues on a caster, else E or W. It comes with a "! Curse" macro and a key binding.
- The **Fear and Banish bar** shows a timer for each mob you control, with optional timers under their nameplates.
- The **! Fear**, **! Banish**, and **! Seduction** macros cast on the mob under your mouse, or on your target if there isn't one.
- Your group can get a message when you Fear, Banish, Enslave Demon, or cast Howl of Terror.
- A red **Demonic Brand** pentagram shows over the mob your Searing Pain branded, so you know your demon's next attack on it gets the bonus.

### Procs, reminders, and chimes, with Dyre's Buff Reminders installed
- **Nightfall** and **Decimation** show arcs on your screen when they proc, with an optional sound, so you don't miss an instant Shadow Bolt or Soul Fire.
- The **Demon Armor** reminder shows when your armor is off. Click it to cast your armor.
- The **demon bar** shows when you don't have a demon out, with a button for each demon you know. One click summons the one you want.
- **Soul Link** and **Demonic Sacrifice** reminders show once you have the talents. With a demon out, you see both: pick one and the other goes away. With Demonic Pact, the demon bar also shows after a sacrifice, and the demon you sacrificed is marked red.
- In a group where you aren't the tank, a message warns you while your Voidwalker's Torment or Suffering is on autocast.
- **Cooldown chimes** play a sound just before Death Coil, Howl of Terror, Shadow Ward, and other spells are ready again.
- The **Drain Life flash** shows an icon while you channel Drain Life with your health already high, so you can stop and save your mana.
- The **low mana warning** and **low health warning** tell you when your mana or health is low, on screen and with a sound when a fight starts. Both are off until you turn them on.
- A **Soulstone warning** shows a message and plays a sound when the Soulstone you put on someone has 1 minute left, even in a fight, so you're ready to put up a new one. Thanks to edwin_isme619 on CurseForge for the idea.
- Counters show your Infernal Stones and Demonic Figurines.
- **Weapon oil** shows a red icon when you carry a wizard or mana oil and your weapon has none on. **Well Fed** does the same while you have no food buff, and it's off until you turn it on. Change them, or turn the whole bar off, on the **Consumables** page.

### Shields, with Dyre's Shields Up installed
- The **shield display** is a crescent beside your character. It drains as your Shadow Ward, your Voidwalker's Sacrifice, or any other absorb takes damage.

### Frames and settings
- Type `/wtf unlock` or `/dyre unlock` to move your frames. A grid shows up, and frames snap to each other and to my other AddOns' frames. Type `/wtf lock` when you're done.
- While your frames are locked, hold Ctrl and drag a frame to move just that one.
- WTF never opens a popup or forces a layout on you, and every part has an off switch.
- Your settings and frame places are part of your Dyre's Toolkit profile. You can copy them to another character, or export them as one line of text.

### Commands
- `/wtf` opens the settings.
- `/wtf shards` shows your shards and your limit.
- `/wtf stones` shows who has your Soulstone and which stones you carry.
- `/wtf unlock`, `/wtf lock`, and `/wtf reset` move your frames or put them back.
- `/warlocktools` does the same as `/wtf`, in case another AddOn already uses `/wtf`.

### What gets installed
The CurseForge app installs Dyre's Toolkit, Dyre's Debuff Tracker, Dyre's Buff Reminders, and Dyre's Shields Up with WTF, and Dyre's Sounds with the last two. If one of them is missing, WTF still works, tells you once at login what to install, and its settings page says what that AddOn would add. Weapon Skills Forever works well with WTF, but you don't need it.

### Compatibility
WTF is made for World of Warcraft: Forever 1.60.1, tested on build 70888. It also runs on Classic Era, where Forever-only parts such as Demonic Brand don't show. If a game update removes something WTF needs, WTF turns itself off and tells you in one chat line.

WowUp 2.24.0 or later can install WTF from the repository URL, because the GitHub releases carry the data WowUp needs.

Let me know what you think! Questions, ideas, or bugs go in the comments.

Dyre's AddOns are free. If you enjoy them, you can support them on Ko-fi:

[![Buy Me a Coffee at ko-fi.com](https://raw.githubusercontent.com/Dyres-Addons/DyresToolkit/main/artwork/kofi-button.png)](https://ko-fi.com/dyre_janelle)

Source and issues (MIT): https://github.com/Dyres-Addons/WarlockToolsForever
```
