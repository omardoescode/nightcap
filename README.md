# Nightcap

A dark, flat, editor-style theme for [Obsidian](https://obsidian.md), with a light mode. Inspired by the Zed editor; not affiliated with Zed Industries.

The colours are based on [Vesper](https://github.com/raunofreiberg/vesper) by Rauno Freiberg.

![Nightcap](screenshot.png)

| Dark | Light |
| --- | --- |
| ![Dark mode](images/dark.png) | ![Light mode](images/light.png) |

## Focus mode

No tabs, no status bar, one bright line. The note gets all the space. Move the pointer to the top or bottom edge, and the bar comes back over the note.

![Focus mode with one bright line and no bars](images/focus.png)

- **Focus mode** hides the tab rows and the status bar. The note does not move when they come back.
- **Dim other lines** keeps the line with the cursor bright and fades the other text, callouts, tables and embeds. You choose how much.
- Use one of them, or both. With Nightcap Bar, the zoom button also hides the two sidebars.

Both are off by default. Turn them on in Style Settings, under **Nightcap → Window**. Each one is also a command: to give it a key, open **Settings → Hotkeys** and search for **Toggle Focus mode** or **Toggle Dim other lines**.

## File panel and changes

A compact file panel with icons for each kind of file. The buttons above the list show while the pointer is on the panel.

![The file panel with Git colours, and change bars beside the line numbers](images/sidebar.png)

With the [Git](https://github.com/Vinzent03/obsidian-git) plugin you also get thin change bars beside the line numbers, a change preview and a diff view, all in the same colours. Code blocks with the language `diff` use them too.

## More

- Flat tabs, a path row and a status bar at the full width.
- Neutral dark greys with the peach and mint of Vesper, and a light mode. Text contrast is WCAG AA in both.
- Compact callouts, each type in its own colour.
- Bold, italic and highlighted text each in a soft colour of its own.
- One accent of its own: the accent colour in **Settings → Appearance** does not change it.
- Colours, callouts and file icons also on mobile.
- No network access: the icons are inside `theme.css`, and the theme loads no fonts.

<details>
<summary>More screenshots: callouts, code and a table, change preview</summary>

![Callouts](images/callouts.png)

![Split view with code and a table](images/split.png)

![Change preview below a change bar](images/changes.png)

</details>

> [!NOTE]
> Fonts in the screenshots: [OpenMono](https://github.com/anomalyco/openmono) (Kinky) for text and code, and [SF Pro Display](https://developer.apple.com/fonts/) for the interface. The theme includes neither. To get the same look, install them and set them in the **Fonts** section in Style Settings.

## Nightcap Bar

[Nightcap Bar](https://github.com/omardoescode/nightcap-bar) is an optional companion plugin. It adds the back and forward buttons, the new tab, split and zoom buttons, file icons and extensions in tabs, relative line numbers, Git colours in the file panel, and the buttons and Git branch in the status bar. The screenshots show the theme with this plugin. The theme is complete without it.

## Install

In Obsidian, open **Settings → Appearance → Themes → Manage** and search for **Nightcap**.

By hand: put `theme.css` and `manifest.json` from the [latest release](https://github.com/omardoescode/nightcap/releases/latest) in `<vault>/.obsidian/themes/Nightcap/`, then select the theme.

## Options

All options are optional. To change them, install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin.

<details>
<summary>Screenshot of the options</summary>

![The options in Style Settings](images/options.png)

</details>

| Section | Options |
| --- | --- |
| Fonts | Text, interface and code font. Empty uses the fonts from **Settings → Appearance** |
| Window | Two-tone panes, **Always show the tab close button**, **Compact file panel**, **Focus mode**, **Dim other lines** and their strength |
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
