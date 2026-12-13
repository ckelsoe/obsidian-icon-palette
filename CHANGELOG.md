# Changelog

## [Unreleased]

## [1.0.1] - 2026-12-13

### Added

- 7 new icons: 3 from Devicon and 4 from Simple Icons (4,459 in all). No icons were removed.

### Changed

- The Docker and Nx icons from Simple Icons use their new logos.

## [1.0.0] - 2026-12-08

Icon Palette is now 1.0. Features and settings are unchanged from 0.5.6, and no action is needed to update.

## [0.5.6] - 2026-12-07

### Fixed

- With the LYT Mode or Ukiyo theme in Obsidian 1.16, the file explorer keeps its side padding again, so items no longer touch the sidebar edge.

## [0.5.5] - 2026-12-07

### Fixed

- File and folder icons in the file explorer, and tag icons in the tags view, show again in Obsidian 1.16. Obsidian 1.16 wraps these views in an extra layer, and the plugin no longer found them. Thanks to Rolf Kleef for the report and the fix ([#63](https://github.com/ckelsoe/obsidian-icon-palette/issues/63)).

## [0.5.4] - 2026-12-03

### Added

- 161 new icons: 135 from Devicon and 26 from Simple Icons. No icons were removed.

## [0.5.3] - 2026-11-13

### Fixed

- Drag-to-reorder ghosts and color parsing set their styles in a way the marketplace scan accepts. Nothing changes in use.

## [0.5.2] - 2026-11-13

### Changed

- Settings search now finds the Rulebook, Saved colors and View unused icons rows. They were drawn by hand and hidden from search. Each has search terms too, so "rules", "swatches" or "orphaned" finds the right row.

### Fixed

- A translation file can no longer add keys the English strings do not have. A key such as `__proto__` in one could have changed every object in the app. The bundled translations never did this.

## [0.5.1] - 2026-11-04

### Changed

- The plugin no longer calls `Menu.close()`, which Obsidian 1.14 deprecated. It calls `Menu.hide()`, which does the same thing. No change in behavior.

## [0.5.0] - 2026-10-16

### Added

- Tag icons on Kanban boards with "Move tags to card footer" turned on. The Kanban plugin draws those footer tags itself, so they never had icons or colors. They now get both, and keep them as cards are added and edited. Tags left in the card text already had icons.

### Fixed

- Tag icons and colors now show in the editor (Live Preview), not only in reading view. With "Show tag pill icons" on, the editor never drew them. They now also sit inside the tag's pill when another plugin, such as Pretty Properties, restyles tags. The tag you are editing shows no icon until the cursor leaves it.
- Icon Palette no longer holds on to tags, properties, and other elements after they leave the page. Their click and right-click handlers kept them in memory until the plugin was turned off, which added up in long sessions.

## [0.4.2] - 2026-08-11

### Fixed

- Editing the rule on a bookmarked folder no longer corrupts it. The rule was saved, deleted, and refreshed as if it were a file rule, so a folder bookmark's rule changes were written to the wrong place. Folder bookmark rules now edit correctly.
- The "Show quick switcher icons" and "Show 'Move file' icons" settings are now independent. Turning one off still showed icons in that dialog as long as the other was on. Each setting now controls only its own dialog.

## 0.4.1 - 2026-08-10

### Fixed

- The "Matches" button in the rule editor now correctly disables, with a "No conditions added" tooltip, when a rule has no conditions yet. The previous check never triggered, so the button stayed active on a rule that could not match anything.

## 0.4.0 - 2026-08-09

### Added

- A Discord link in the settings footer and the README. Questions, ideas, and general discussion now have somewhere to go that is not a GitHub issue. The invite never expires. A GitHub issue is still the better home for anything that needs tracking.
- Saved colors can now have a name. In Settings, each saved color shows its hex code next to an editable name field, so you can label a color "Brand blue" and still see its code. Named colors show their name in the icon picker's color menu; unnamed ones show their hex.
- You can now add a saved color straight from Settings, with an optional name, without opening the icon picker first.

### Changed

- The saved colors list in Settings is now one row per color, each with its own name field and a separate remove button. Removing a color is a deliberate button press now, rather than clicking the swatch itself, which was easy to trigger by accident.

### Fixed

- The links in the settings footer no longer run together. The separators between them depended on plain whitespace, which the layout dropped, so the row could read `GitHub|Report issues`. They are spaced by the layout now.

### Security

- Updated build-time dependencies (`fast-uri`, `js-yaml`, and `brace-expansion`) to their patched versions to clear dependency advisories. These are used only when building the plugin and are never part of the plugin you install.

## 0.3.3 - 2026-07-25

### Added

- Settings now appear in Obsidian's built-in settings search on Obsidian 1.13 and later. Every toggle, dropdown, and slider in the plugin's settings can be found by searching from the top of the Settings window, the same as Obsidian's own settings. Older versions keep the existing settings screen unchanged.

## 0.3.2 - 2026-07-25

### Fixed

- Icon picker search results could not scroll to the top when they wrapped past the visible height, leaving the first rows of icons unreachable. The results grid now anchors to the top so every row can be scrolled into view.

## 0.3.1 - 2026-07-05

### Added

- Settings now show a footer with the plugin version and links to the GitHub repository and issue tracker.

## 0.3.0 - 2026-07-05

### Added

- Save a custom color once and reuse it. In the icon picker's color menu, "Save current color" stores the color you picked as a swatch that then appears in the menu alongside the theme colors, one click away every time. Select a saved swatch again to choose "Remove saved color", or manage the whole set from a new "Saved colors" section in the plugin settings.

## 0.2.0 - 2026-07-05

### Added

- Right-click a file or folder to apply a pinned or recently used icon and color combination in one click, from a "Pinned & recent icons" submenu, without opening the picker. The submenu appears only once you have pinned or applied a combo, and applies to every file in a multiple selection.

### Fixed

- Single-file "Change icon..." routed through the multiple-file path because the target file was captured before it was resolved.

## 0.1.0 - 2026-07-05

Initial Icon Palette release, based on a clean fork of the MIT-0 licensed
[Iconic](https://github.com/gfxholo/iconic) and [Better Icons](https://github.com/christianlempa/obsidian-iconic).

- Set custom icons and colors on files, folders, tabs, tags, properties, bookmarks, and ribbon commands.
- Icon libraries: Lucide, emoji, Simple Icons, and Devicon.
- Rulebook to apply icons automatically by name, extension, path, tags, properties, or date.
- Select multiple files, bookmarks, or properties to apply an icon at once.
- Reapply recently used icon and color combinations from a Recent row in the picker, and pin favorites to a Pinned row (secondary-click or long-press to pin and unpin).
- Icon picker results wrap across two rows and scroll vertically instead of a single horizontal strip.

### Fixed

- Rulebook "is before now" / "is after now" datetime conditions never matched, because the operators received an empty value instead of the current time.
- Rulebook "none contain" / "none start with" / "none end with" conditions were case-sensitive, so an uppercase value never matched a tag; they now match case-insensitively like the "any" and "all" operators.
- Renaming or deleting a folder now re-keys or removes the custom icons of its descendants, instead of orphaning or leaking them in settings.
