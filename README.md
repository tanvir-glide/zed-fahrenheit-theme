# Fahrenheit

Fahrenheit is a dark color theme for the Zed code editor. It is a port of the Fahrenheit theme for VS Code.

The theme has a black background. It uses warm orange, tan, and brown colors.

## Install

Use these steps to install the theme as a dev extension:

1. Download this repository.
2. Open Zed.
3. Open the command palette.
4. Run `zed: install dev extension`.
5. Select the `zed-fahrenheit-theme` folder.
6. Open the theme selector with `theme selector: toggle`.
7. Select `Fahrenheit`.

## Files

- `extension.toml` is the Zed extension manifest.
- `themes/fahrenheit.json` holds all theme colors.

## Differences from the VS Code theme

- Borders use `#262626`. The VS Code theme uses `#000000`. Black borders are not visible on a black background.
- Zed does not have keys for menus, inputs, dropdowns, breadcrumbs, and peek views. These colors are not ported.
- Zed does not use semantic token colors. The `syntax` section of the theme file sets these colors.
- Object keys in JSON and JavaScript use the `property` color `#a8a8a8`. The VS Code theme uses `#ffaf5f`.

## Edit the theme

Change a color in `themes/fahrenheit.json`. Zed loads the change when you install the extension again.
