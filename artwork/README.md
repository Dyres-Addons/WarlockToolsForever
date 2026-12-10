# Warlock Tools Forever logo

Original vector artwork: a glowing violet pentacle edged in gold, its star's
points meeting the circle, with a small soul gem at its heart, on a rich
dark-brown background. It shares its frame and colors with the Weapon Sets
Forever and Weapon Skills Forever logos. The design has no font or
external-image dependencies.

- `warlock-tools-forever-logo.svg`: editable, resolution-independent source.
- `warlock-tools-forever-logo.png`: 1024 x 1024 PNG master.
- `warlock-tools-forever-logo-512.png`: 512 x 512 PNG for square project images.

The PNGs are rendered from the SVG with headless Chrome, for example:

```sh
chrome --headless=new --hide-scrollbars --window-size=1024,1024 --force-device-scale-factor=0.5 --screenshot=warlock-tools-forever-logo-512.png warlock-tools-forever-logo.svg
```

Use these files for project pages and distribution branding. Keep this directory
out of the runtime release ZIP; the TOC uses a built-in client icon.

## Screenshots

In-game captures by the author on WoW: Forever, in `screenshots/` (listing
titles and captions are in docs/CURSEFORGE_LISTING.md). Every shot in the
listing is here, also the ones that show a companion AddOn's feature
(Dyre, 2026-12-09: "everything is in one place for each addon").

- `screenshots/shard-counter-and-stones.png` (2026-11-27; the main gallery
  image): a Warlock in an inn, the shard counter at 9 over the Stones bar
  (1 Soulstone, 1 Healthstone), the Demon Armor reminder glowing above them,
  and the action bars. Taken before 1.15.0: the bar has no Spellstone or
  Firestone button yet.
- `screenshots/dot-tracker-bars.png` (2026-12-08): a Warlock fighting a
  Greymist Oracle: the target frame with its three DoT icons and a DIES
  badge, and the DoT tracker (Dyre's Debuff Tracker) in the Bars look with no
  row background and no border: the name and health bar with the striped
  damage-to-come block and DIES ("76% | 398"), then Curse of the Elements,
  Bane of Agony, and Corruption.
- `screenshots/dot-tracker-compact.png` (2026-12-08): the same fight in the
  DoT tracker's Compact look: the target frame with four DoT icons and DIES,
  and one Compact row with DIES outside its left edge, the health bar with
  the striped block ("71% | 408"), and four DoT icons with their times.
  DIES outside the row needs Dyre's Toolkit 2.25.2 (released 2026-12-08).
- `screenshots/dot-tracker-looks.png` (2026-12-08): the two shots above as
  one composite, Bars over Compact, each with a gold title and a one-line
  caption, on a dark background with a gold border (1143 x 696). The same
  image as Dyre's Debuff Tracker's forever-warlock-tracker-looks.png.
- `screenshots/demonic-brand.png` (2026-12-08, converted from Dyre's WebP):
  Dyre's Debuff Tracker's red Demonic Brand pentagram over a Giant
  Foreststrider's nameplate, with the nameplate dots, the DoT icons, and the
  striped damage-to-come block on the plate; a second mob shows grey dots.
- `screenshots/healthstone-tooltip.png` (2026-11-27): close up, the
  Healthstone tooltip (left-click use, right-click greyed "you already carry
  every rank", middle-click use your best) over the Stones bar.
- `screenshots/soul-shards-tooltip.png` (2026-11-27): the shard counter's
  tooltip, "9 of 10 (manual limit)" and the right-click delete line, with
  the Stones bar under it.
- `screenshots/stones-settings.png` (2026-11-27): Options, Warlock Tools
  Forever, Stones page. Taken before 1.15.0: its Spellstone and Firestone
  rows say "(Coming soon)", while 1.15.0 has those buttons. The caption names
  only the rows that are current; retake it on 1.15.0. Not in the listing
  (Dyre, 2026-11-29: four settings pages instead).
- `screenshots/settings-main.png` (2026-11-27; extra): the main page with its
  nine on and off switches and the WTF tree open.
- `screenshots/settings-dot-tracker.png` (2026-11-27): the DoT Tracker page
  (Dyre's Debuff Tracker's settings shown in WTF): Theme Bars, Hide empty DoT
  slots, and the Target panel's rows.
- `screenshots/settings-crowd-control.png` (2026-11-27): the Crowd Control
  page: control macros, nameplate timers, Banish marker, "Tell your group"
  for Fear, Banish, Enslave Demon, Howl of Terror, and the bar sizes.
- `screenshots/settings-chimes.png` (2026-11-27): the Chimes page (Dyre's
  Buff Reminders' chimes shown in WTF), Death Coil to Inferno, each with a
  sound.

Copies of shots from the companion AddOns' artwork (2026-12-09), the same
pictures under the same names:

- `screenshots/stones-bar-column.png`: the Stones bar as a column, from
  Dyre's Toolkit.
- `screenshots/demon-armor-reminder.png`: the Demon Armor reminder icon,
  from Dyre's Buff Reminders.
- `screenshots/dots-and-dies.png`: DoTs on the nameplate, the target frame,
  and the tracker, with DIES, from Dyre's Debuff Tracker.
- `screenshots/righteous-fury-warning.jpg`: the group warning on a Paladin,
  from Dyre's Buff Reminders.
- `screenshots/sacrifice-shield.png`: the Voidwalker's Sacrifice crescent,
  from Dyre's Shields Up.

The Announce page (11-27 171051) is left out: it shows the old default texts
that named the AddOn and the "sloth-like pace" line, removed on 2026-11-28.
Retake it on the current version.

Retake a screenshot when the feature it shows changes visibly.

This artwork is covered by the repository's MIT License. Copyright (c) 2026
Dyre. Include the applicable license notice with distributed copies.
