# Nightcap

A dark, flat, editor-style theme for [Obsidian](https://obsidian.md), with a light mode. Inspired by the Zed editor; not affiliated with Zed Industries.

The colours are based on [Vesper](https://github.com/raunofreiberg/vesper) by Rauno Freiberg.

![Nightcap](screenshot.png)

![Dark mode](images/dark.png)

![Light mode](images/light.png)

![Sidebar](images/sidebar.png)

![Change bars beside the line numbers](images/changes.png)

![Callouts](images/callouts.png)

![Split view with code and a table](images/split.png)

> [!NOTE]
> Fonts in the screenshots: [OpenMono](https://github.com/anomalyco/openmono) (Kinky) for text and code, and [SF Pro Display](https://developer.apple.com/fonts/) for the interface. The theme includes neither. To get the same look, install them and set them in the **Fonts** section in Style Settings.

## Nightcap Bar

[Nightcap Bar](https://github.com/omardoescode/nightcap-bar) is an optional companion plugin. It adds the back and forward buttons, the new tab, split and zoom buttons, file icons and extensions in tabs, relative line numbers, Git colours in the file panel, and the buttons and Git branch in the status bar. The screenshots show the theme with this plugin. The theme is complete without it.

## What you get

- Flat tabs, a path row and a status bar at the full width.
- A compact file panel with icons for each kind of file. The buttons above the list show while the pointer is on the panel.
- With the [Git](https://github.com/Vinzent03/obsidian-git) plugin: thin change bars beside the line numbers, a change preview and a diff view, all in the same colours. Code blocks with the language `diff` use them too.
- Neutral dark greys with the peach and mint of Vesper, and a light mode. Text contrast is WCAG AA in both.
- Compact callouts, each type in its own colour.
- Your accent colour from **Settings → Appearance** also works.
- Colours, callouts and file icons also on mobile.
- No network access: the icons are inside `theme.css`, and the theme loads no fonts.

## Install

In Obsidian, open **Settings → Appearance → Themes → Manage** and search for **Nightcap**.

By hand: put `theme.css` and `manifest.json` from the [latest release](https://github.com/omardoescode/nightcap/releases/latest) in `<vault>/.obsidian/themes/Nightcap/`, then select the theme.

## Options

All options are optional. To change them, install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin.

![The options in Style Settings](images/options.png)

| Section | Options |
| --- | --- |
| Fonts | Text, interface and code font. Empty uses the fonts from **Settings → Appearance** |
| Window | Two-tone panes, **Always show the tab close button**, **Compact file panel**, focus mode, dim other lines |
| Reading and editor | Line width, highlight the active line, **Block cursor**, **Blinking cursor**, **Hide line numbers** |
| Headings | Size of H1 to H4, space above, line below H1 and H2 |
| Lists, tables and code | Space between list items, table row stripes, code block corners |
| Callouts, tags and embeds | Corners, callout tint, frame around embedded notes |

- **Always show the tab close button** is off by default: the button shows while the pointer is on the tab.
- **Compact file panel** is on by default. Off gives Obsidian's own panel.
  Restart Obsidian after the first install or update if the file panel looks uneven. With Nightcap Bar this is not necessary.
- **Block cursor** makes the text cursor a block, also in Vim insert mode. It needs an Obsidian installer with Chrome 144 or later. If nothing changes, install the newest version from [obsidian.md](https://obsidian.md/download).
- **Blinking cursor** is on by default. The cursor never blinks if your system asks for reduced motion.
- **Hide line numbers** removes the numbers and their space. If it is off, the theme follows **Show line number** in the editor options.

### Change bars

They come from the Git plugin: turn on **Signs** in its settings. Mint is new, peach is changed and red is deleted. A click on a bar opens the change.

## Credits

- [Vesper](https://github.com/raunofreiberg/vesper) by Rauno Freiberg (MIT): the palette and the mood of the theme.
- [Modern Vesper](https://github.com/caiolandgraf/modern-vesper-zed) by Caio Landgraf (MIT): the pink in code, and dark surface greys.
- [Charmed Icons](https://github.com/jmesrje/zed-charmed-icons) by jmesrje, icons by [littensy](https://github.com/littensy/charmed-icons) (MIT): the file and folder icons.
- [Prism](https://github.com/damiankorcz/Prism-Theme) by Damian Korcz (MIT): the idea of two-tone panes.

The licence texts are in [THIRD-PARTY.md](THIRD-PARTY.md).

## Licence

[MIT](LICENSE)
