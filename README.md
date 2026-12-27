# gnome-customizations

A **GNOME**-inspired **Firefox** `userChrome.css` customization that restyles context menus with light/dark adaptive colors, rounded surfaces, and hidden clutter—built to expand with additional tweaks.

## Features

- **Adaptive light and dark palette:** Uses CSS variables (`--uc-*`) with `prefers-color-scheme: dark` support to match **GNOME** system themes.
- **Rounded context menus:** Applies clean border radii, spacing, and subtle hover/active states to `menupopup`, `panel`, `menuitem`, and `menu` elements.
- **Clutter pruning:** Hides `menuseparator` lines and removes rarely used context-menu entries (including **uBlock Origin**'s *Block element* option).

## Setup & Usage

1. Open **Firefox** and navigate to `about:config`.
2. Search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to `true`.
3. Open `about:support`, find **Profile Directory**, and click **Open Directory**.
4. Create a `chrome` folder inside your profile directory if it does not already exist.
5. Copy `userChrome.css` from this repository into `chrome/`.
6. Restart **Firefox** to apply the styles.

## Customization

All core visual tokens are defined at the top of `userChrome.css`:

- `--uc-border-color`: Border color for menus and panels (default: `transparent`).
- `--uc-border-radius`: Corner radius for popups and panels (default: `12px`).
- `--panel-background-color`: Surface background for light and dark modes.
- `--uc-text`: Primary text color.
- `--uc-hover`: Hover, focus, and active item background.
- `--uc-selected`: Selected item background.

To restore any hidden context-menu item, remove its selector from the `display: none !important;` block at the bottom of the file.

## Notes

Internal **Firefox** XUL and menu element IDs can change between browser releases, so some selectors may need occasional updates after major upgrades.
