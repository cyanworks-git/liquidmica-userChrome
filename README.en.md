<div align="center">
<img width="960" height="540" alt="liquid-mica-promo-loop" src="https://github.com/user-attachments/assets/116c8870-dcfd-4b97-b9b9-9d09030cfe18" />
  <div id="user-content-toc">
    <ul align="center" style="list-style: none; padding: 0; margin: 0;">
      <summary>
        <h1>Liquid Mica</h1>
      </summary>
      <img src="https://img.shields.io/badge/Firefox-162.0-FF7139?style=flat&logo=firefoxbrowser&logoColor=white"/>
      <img src="https://img.shields.io/badge/Firefox Developer Edition-162.0b3-0093EE?style=flat&logo=firefoxbrowser&logoColor=white"/>
      <img src="https://img.shields.io/badge/Floorp-12.21.5@162.0-5309E8?style=flat&logo=floorp&logoColor=white"/>
    </ul>

   </div>

A Firefox userChrome theme that blends the look of macOS Liquid Glass with Windows Mica.

[한국어](./README.md) | [Changelog(Korean)](./CHANGELOG.md)

</div>

## Overview

I wanted an alternative to the divisive Nova design and the plainer look of Proton. Liquid Mica grew out of a simple idea: what if Firefox combined the look of macOS Liquid Glass with the blur of Windows Mica? I built the theme by vibe coding with ChatGPT (Codex), with some help from Gemini and Claude.

Menus, dialogs, and notification popups have been restyled to match. Icons have been added to menus, and the theme adapts to vertical tabs as well.

## Installation

> [!WARNING]
> * This theme was tested on Windows 11 in dark mode. Light mode is not supported.
> * The theme uses the Windows Mica material and is not compatible with other operating systems.
> * The theme was tested on the browser versions shown above. Some styles may not work correctly on older versions.

### Before installing

1. Enter `about:config` in the Firefox address bar. If a warning appears, click `Accept the Risk and Continue`.
2. Find `toolkit.legacyUserProfileCustomizations.stylesheets` and double-click it to set it to `true`.
3. Find `widget.windows.mica` and double-click it to set it to `true`.
4. Find `widget.windows.mica.popups` and make sure it is set to either `1` or `2`. If it is set to `0`, change it to `1` or `2`.
5. Find `widget.windows.mica.toplevel-backdrop` and set it to `2`.
6. Find `svg.context-properties.content.enabled` and double-click it to set it to `true`.

### Installing and applying the theme

1. Select the `Code` tab at the top, then click `Code` → `Download ZIP` at the top of the repository.
2. Enter `about:profiles` in the Firefox address bar.
3. Under `Root Directory` for the profile you use, click `Open Folder`.
4. Move the `Chrome` folder from the extracted archive into the profile's root directory as-is.
5. Restart Firefox.

### Using Liquid Mica alongside another theme

To use Liquid Mica alongside another theme, move the `Chrome` folder from the archive into your existing `Chrome` folder, then rename the folder you just moved to `LiquidMica`.

To apply Liquid Mica, open `userChrome.css` and add the following:
<br>
```css
@import url("LiquidMica/userChrome.css");
```
<br>
<br>


<img width="100%" alt="6" src="https://github.com/user-attachments/assets/ed065261-dd11-450f-94e1-e5cc1d128cb6" />

## Floorp support

Liquid Mica also supports Floorp, which uses the same Gecko engine as Firefox. Floorp-specific styles are handled by `for_floorp.css`.

Unlike the default Floorp layout, the theme keeps Floorp's own sidebar on the left, and its location cannot currently be changed through Floorp Hub. When vertical tabs or the built-in Firefox sidebar are on the left, the Floorp sidebar sits immediately to their right, with its panel opening next to it.

Floorp-specific menus and windows have also been styled to match the theme.

### Installing the theme in Floorp

> [!NOTE]
> Use the `Proton` theme for Liquid Mica to display correctly.
> You can select it under `Menu (☰)` → `Floorp Hub` → `Tabs & Appearance`. The `Floorp Hub` menu entry may appear blank in the current version due to a translation issue.

1. At the top of this repository, select `Code` → `Download ZIP`.
2. In Floorp, select `Menu (☰)` → `Style` → `Open Stylesheet Folder` to open the `chrome` folder.
3. Copy the downloaded files into that folder.
4. Restart Floorp and check that the theme has been applied.

> [!TIP]
> * Four CSS files should appear under `Menu (☰)` → `Style`.
> * Only `userChrome.css` needs to be checked for all styles to apply.
