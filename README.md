# Nightcap

A dark, flat, editor-style theme for [Obsidian](https://obsidian.md), with a light mode. Inspired by the Zed editor; not affiliated with Zed Industries.

![Nightcap in dark mode](images/dark.png)

> [!NOTE]
> The font in the screenshots is [OpenMono](https://github.com/anomalyco/openmono), in its Kinky variant. The theme does not include it. To get the same look, install OpenMono Kinky and select it in the theme's **Fonts** section in Style Settings.

## Nightcap Bar

[Nightcap Bar](https://github.com/omardoescode/nightcap-bar) is an optional companion plugin. It adds the back and forward buttons, the new tab, split and zoom buttons, file icons and extensions in tabs, relative line numbers, and the buttons and Git branch in the status bar. The screenshots show the theme with this plugin. The theme is complete without it.

## What you get

- Flat tabs, a path row and a status bar at the full width.
- The dark colours of Vesper, and a light mode with WCAG AA text contrast.
- Compact callouts, each type in its own colour.
- Your accent colour from **Settings → Appearance** also works.
- No network access: the theme loads no fonts or images.

![Callouts](images/callouts.png)

| Light | Sidebar |
| --- | --- |
| ![Light mode](images/light.png) | ![Open sidebar](images/sidebar.png) |

## Install

In Obsidian, open **Settings → Appearance → Themes → Manage** and search for **Nightcap**.

By hand: put `theme.css` and `manifest.json` from the [latest release](https://github.com/omardoescode/nightcap/releases/latest) in `<vault>/.obsidian/themes/Nightcap/`, then select the theme.

## Options

All options are optional. To change them, install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin.

| Section | Options |
| --- | --- |
| Fonts | Text, interface and code font. Empty uses the fonts from **Settings → Appearance** |
| Window | Two-tone panes, focus mode, dim other lines |
| Reading and editor | Line width, highlight the active line, **Block cursor**, **Blinking cursor**, **Hide line numbers** |
| Headings | Size of H1 to H4, space above, line below H1 and H2 |
| Lists, tables and code | Space between list items, table row stripes, code block corners |
| Callouts, tags and embeds | Corners, callout tint, frame around embedded notes |

- **Block cursor** makes the text cursor a block, also in Vim insert mode. It needs an Obsidian installer with Chrome 144 or later. If nothing changes, install the newest version from [obsidian.md](https://obsidian.md/download).
- **Blinking cursor** is on by default. The cursor never blinks if your system asks for reduced motion.
- **Hide line numbers** removes the numbers and their space. If it is off, the theme follows **Show line number** in the editor options.

## Credits

- [Vesper](https://github.com/raunofreiberg/vesper) by Rauno Freiberg (MIT): dark colours.
- [Prism](https://github.com/damiankorcz/Prism-Theme) by Damian Korcz (MIT): the idea of two-tone panes.

The licence texts are in [THIRD-PARTY.md](THIRD-PARTY.md).

## Licence

[MIT](LICENSE)
