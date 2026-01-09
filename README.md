# Gruvbox Theme for Gemini CLI

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[Gruvbox](https://github.com/morhetz/gruvbox) dark and light color themes for [Gemini CLI](https://github.com/google-gemini/gemini-cli).

Gruvbox is a retro groove color scheme with warm, earthy tones that is easy on the eyes.

## 🎨 Themes

| Theme | Description |
|-------|-------------|
| **Gruvbox** | Dark theme with warm colors |
| **Gruvbox Light** | Light theme with faded color variants |

## 📦 Installation

### Option 1: Download and Configure

1. Download the theme file to your home directory:

```bash
# For Dark theme
curl -o ~/.gemini/gruvbox-dark.json \
  https://raw.githubusercontent.com/Ray0907/gemini-cli-gruvbox-theme/main/themes/gruvbox-dark.json

# For Light theme
curl -o ~/.gemini/gruvbox-light.json \
  https://raw.githubusercontent.com/Ray0907/gemini-cli-gruvbox-theme/main/themes/gruvbox-light.json
```

2. Add to your `~/.gemini/settings.json`:

```json
{
  "ui": {
    "theme": "~/.gemini/gruvbox-dark.json"
  }
}
```

Or for the light theme:

```json
{
  "ui": {
    "theme": "~/.gemini/gruvbox-light.json"
  }
}
```

3. Restart Gemini CLI

### Option 2: Inline in settings.json

You can also add the theme directly to your `~/.gemini/settings.json`:

```json
{
  "ui": {
    "customThemes": {
      "Gruvbox": {
        "name": "Gruvbox",
        "type": "custom",
        "Background": "#282828",
        "Foreground": "#ebdbb2",
        "LightBlue": "#83a598",
        "AccentBlue": "#83a598",
        "AccentPurple": "#d3869b",
        "AccentCyan": "#8ec07c",
        "AccentGreen": "#b8bb26",
        "AccentYellow": "#fabd2f",
        "AccentRed": "#fb4934",
        "Comment": "#665c54",
        "Gray": "#928374",
        "DiffAdded": "#3c4427",
        "DiffRemoved": "#4c2422",
        "DiffModified": "#458588",
        "GradientColors": ["#fb4934", "#fabd2f", "#b8bb26"]
      }
    },
    "theme": "Gruvbox"
  }
}
```

Then use `/theme` command in Gemini CLI to select your custom theme.

## 🎨 Color Palette

### Dark Theme

| Element | Color | Hex |
|---------|-------|-----|
| Background | ![#282828](https://via.placeholder.com/15/282828/282828.png) | `#282828` |
| Foreground | ![#ebdbb2](https://via.placeholder.com/15/ebdbb2/ebdbb2.png) | `#ebdbb2` |
| Red | ![#fb4934](https://via.placeholder.com/15/fb4934/fb4934.png) | `#fb4934` |
| Green | ![#b8bb26](https://via.placeholder.com/15/b8bb26/b8bb26.png) | `#b8bb26` |
| Yellow | ![#fabd2f](https://via.placeholder.com/15/fabd2f/fabd2f.png) | `#fabd2f` |
| Blue | ![#83a598](https://via.placeholder.com/15/83a598/83a598.png) | `#83a598` |
| Purple | ![#d3869b](https://via.placeholder.com/15/d3869b/d3869b.png) | `#d3869b` |
| Cyan | ![#8ec07c](https://via.placeholder.com/15/8ec07c/8ec07c.png) | `#8ec07c` |

### Light Theme

| Element | Color | Hex |
|---------|-------|-----|
| Background | ![#fbf1c7](https://via.placeholder.com/15/fbf1c7/fbf1c7.png) | `#fbf1c7` |
| Foreground | ![#3c3836](https://via.placeholder.com/15/3c3836/3c3836.png) | `#3c3836` |
| Red | ![#9d0006](https://via.placeholder.com/15/9d0006/9d0006.png) | `#9d0006` |
| Green | ![#79740e](https://via.placeholder.com/15/79740e/79740e.png) | `#79740e` |
| Yellow | ![#b57614](https://via.placeholder.com/15/b57614/b57614.png) | `#b57614` |
| Blue | ![#076678](https://via.placeholder.com/15/076678/076678.png) | `#076678` |
| Purple | ![#8f3f71](https://via.placeholder.com/15/8f3f71/8f3f71.png) | `#8f3f71` |
| Cyan | ![#427b58](https://via.placeholder.com/15/427b58/427b58.png) | `#427b58` |

## 🔮 Future Plans

Once [Gemini CLI Extensions support custom themes](https://github.com/google-gemini/gemini-cli/issues/16192), this will be converted to a proper extension for one-click installation:

```bash
gemini extensions install https://github.com/Ray0907/gemini-cli-gruvbox-theme
```

## 📝 Credits

- Color scheme based on [morhetz/gruvbox](https://github.com/morhetz/gruvbox)
- Inspired by [highlight.js Gruvbox theme](https://github.com/highlightjs/highlight.js/blob/main/src/styles/base16/gruvbox-dark-hard.css)

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.
