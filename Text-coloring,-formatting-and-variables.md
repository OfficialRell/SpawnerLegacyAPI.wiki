# Colors

With tags:
- `<red>` ($\color{#ff0000}\text{█}$)
- `<green>` ($\color{#00ff00}\text{█}$)
- `<light_blue>` ($\color{#8080ff}\text{█}$)

With hex:
- `<#ffff00>` ($\color{#ffff00}\text{█}$)
- `<#bd1e60>` ($\color{#bd1e60}\text{█}$)

---

# Gradients

- `<red-orange-yellow>` ($\color{#ff0000}\text{█}\color{#ff4000}\text{█}\color{#ff8000}\text{█}\color{#ffbf00}\text{█}\color{#ffff00}\text{█}$)
- `<blue-light_blue>` ($\color{#0000ff}\text{█}\color{#4040ff}\text{█}\color{#8080ff}\text{█}$)

Gradients support hex colors and mixing them with color tags.

---

# Formats

- bold: `<!bold>` or <!b>
- italic: `<!italic>` or <!i>
- underline: `<!underline>` or <!u>
- strikethrough: `<!strikethrough>` or <!s>
- obfuscated: `<!obfuscated>` or <!o>

---

# Unicode

This is useful if you want to add custom symbols without modifying the format of the file.

- `u+263A` ($\text{☺}$)
- `u+2764` ($\text{❤}$)

---

# Placeholders

Attributes:
- `%value:i%`: displays a number as an integer
- `%value:.n%`: display a number as a decimal with `n` decimal points
- `%value:sn%`: converts ticks to seconds (value / 20) with `n` decimal points; `n` is optional, defaults to 1
- `%value:r%`: converts a number to a Roman numeral

---

# Built-in color tags

| Color | As light | As dark |
| --- | --- | --- |
| $\color{#000000}\text{█}$ black `#000000` | $\color{#808080}\text{█}$ `#808080` | $\color{#000000}\text{█}$ `#000000` |
| $\color{#ffffff}\text{█}$ white `#ffffff` | $\color{#ffffff}\text{█}$ `#ffffff` | $\color{#808080}\text{█}$ `#808080` |
| $\color{#ff0000}\text{█}$ red `#ff0000` | $\color{#ff8080}\text{█}$ `#ff8080` | $\color{#7f0000}\text{█}$ `#7f0000` |
| $\color{#00ff00}\text{█}$ green `#00ff00` | $\color{#80ff80}\text{█}$ `#80ff80` | $\color{#007f00}\text{█}$ `#007f00` |
| $\color{#0000ff}\text{█}$ blue `#0000ff` | $\color{#8080ff}\text{█}$ `#8080ff` | $\color{#00007f}\text{█}$ `#00007f` |
| $\color{#ffff00}\text{█}$ yellow `#ffff00` | $\color{#ffff80}\text{█}$ `#ffff80` | $\color{#7f7f00}\text{█}$ `#7f7f00` |
| $\color{#ff00ff}\text{█}$ purple `#ff00ff` | $\color{#ff80ff}\text{█}$ `#ff80ff` | $\color{#7f007f}\text{█}$ `#7f007f` |
| $\color{#ff8000}\text{█}$ orange `#ff8000` | $\color{#ffbf80}\text{█}$ `#ffbf80` | $\color{#7f4000}\text{█}$ `#7f4000` |
| $\color{#ffbf00}\text{█}$ gold `#ffbf00` | $\color{#ffdf80}\text{█}$ `#ffdf80` | $\color{#7f5f00}\text{█}$ `#7f5f00` |
| $\color{#ff0080}\text{█}$ magenta `#ff0080` | $\color{#ff80bf}\text{█}$ `#ff80bf` | $\color{#7f0040}\text{█}$ `#7f0040` |
| $\color{#00ffff}\text{█}$ aqua `#00ffff` | $\color{#80ffff}\text{█}$ `#80ffff` | $\color{#007f7f}\text{█}$ `#007f7f` |
| $\color{#8000ff}\text{█}$ lilac `#8000ff` | $\color{#bf80ff}\text{█}$ `#bf80ff` | $\color{#40007f}\text{█}$ `#40007f` |
| $\color{#80ff00}\text{█}$ lime `#80ff00` | $\color{#bfff80}\text{█}$ `#bfff80` | $\color{#407f00}\text{█}$ `#407f00` |
| $\color{#00ff80}\text{█}$ mint `#00ff80` | $\color{#80ffbf}\text{█}$ `#80ffbf` | $\color{#007f40}\text{█}$ `#007f40` |
| $\color{#0080ff}\text{█}$ sky `#0080ff` | $\color{#80bfff}\text{█}$ `#80bfff` | $\color{#00407f}\text{█}$ `#00407f` |
| $\color{#bfbfbf}\text{█}$ silver `#bfbfbf` | $\color{#dfdfdf}\text{█}$ `#dfdfdf` | $\color{#606060}\text{█}$ `#606060` |
| $\color{#808080}\text{█}$ gray `#808080` | $\color{#bfbfbf}\text{█}$ `#bfbfbf` | $\color{#404040}\text{█}$ `#404040` |
| $\color{#00ffbf}\text{█}$ cyan `#00ffbf` | $\color{#80ffdf}\text{█}$ `#80ffdf` | $\color{#007f5f}\text{█}$ `#007f5f` |

Note, that when using the light or dark version of the color you must always use an underscore `_` (e.g. `light_red`, `dark_green`)

---

# Notes

If you want to show a literal tag, escape it with a backtick:

- `` `<red> `` will display `<red>` instead of applying a color
- `` `%value% `` will display `%value%`
