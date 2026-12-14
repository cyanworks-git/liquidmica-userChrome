# Changelog

Liquid Mica updates are listed from newest to oldest. This page is updated as new changes are made.

## 2026-12-14
### Vertical tabs
* Smoothed the transition between the narrow and expanded sidebar when “Expand sidebar on hover” is enabled.
  * With this option enabled, pinned tabs appear in a single-column list when expanded to keep the layout consistent.
* Added a divider below the last pinned tab and more space between pinned and regular tabs when vertical tabs are at their minimum width or “Expand sidebar on hover” is enabled.
* Adjusted the spacing between the tabs and the New Tab button at minimum width.
### Zen Mode
* Floorp sidebar panels displayed as popups no longer disappear along with the sidebar.
  * You may still need to reopen the panel after interacting with a web page.
### Changed
* Added consistent spacing between the address bar and the confirmation popup for closing multiple tabs.
* Softened the button gradients in the Picture-in-Picture playback speed menu and gave them purple accents in Nova mode.
* Restyled Floorp’s Downloads panel (`about:downloads`) to match the theme.
### Fixed
* Fixed inconsistent mute and close button sizes in the tab search and management menu, along with incorrect selected-tab and hover styles in dark mode.
* Improved text contrast in extension permission prompts: the list of sites in light mode, and all text other than the site list and buttons in dark mode.
* Removed the rectangular background showing behind the extension installation confirmation and improved the contrast of the text in the disabled-extension warning.

## 2026-12-11
### Vertical tabs
* Adjusted padding and spacing for pinned and regular tabs and made their selected and hover styles consistent.
* Darkened hover and selected-tab backgrounds to make those states easier to tell apart.
* Moved the tab group divider below the last tab in the group when the tab strip is minimized.
* Refined group dividers, group hover styles, and the tab list.
### Zen Mode
* When you move the pointer into the corner, the title bar, vertical tabs (if enabled), and Floorp sidebar now appear as floating overlays. Firefox’s built-in sidebar panel is disabled in this mode.
  * This change addresses performance and display limitations.
* Updated the animations for vertical tabs (when enabled) and the Floorp sidebar to match the floating layout.
* The title bar’s “Show Sidebar” button is hidden by default when Zen Mode is enabled.
* In vertical tab mode, the Firefox sidebar button is no longer shown at the bottom because that sidebar is disabled.
* Vertical tabs and the Floorp sidebar now appear in front of the address bar.
### Nova design
* Restored white-toned text in the address and search bars in dark mode.
* Restored gray tones for icons in the title bar and similar areas.
* Changed the Firefox sidebar panel’s checkbox and link accents to purple to match Nova.
### Changed
* Replaced the previous icon set with [Keyline](https://keylineicons.com), adding icons to most menu items.
  * Keyline is used under the MIT License. See the included `LICENSE.txt` in the `menu-icons` folder.
* Applied the shared menu styling to the translation popup, Firefox sidebar menus and overflow menus, container menus, bookmark popups, and related context menus.
* Matched the styling of the Firefox sidebar panel’s upper corners to the title bar and restored the gray hover state on its close button.
* Adjusted the rounded border around the web content area.
* Adjusted tab preview positioning and padding. When no preview image is available, the width now adapts to the content.
* Restyled the Library window to match the theme.
### Fixed
* Restored Mica blur in the background when using split tabs.
* Added a temporary fix for the missing ChatGPT icon when chatgpt.com is added as a panel in the Floorp sidebar.
* Fixed some active buttons still appearing blue.
* Fixed primary and standard buttons failing to use purple accents in Nova.
* Fixed vertical tabs not appearing on corner hover after switching from horizontal to vertical tabs in Zen Mode.
* Fixed tab group dividers appearing out of alignment or moving along with tabs.
* Fixed tab group creation and editing fields retaining dark-mode styling in light mode, as well as overlapping hover styles.
* Fixed the translation popup’s settings button appearing white in light mode and text and icons turning white when hovering over classic-style buttons.
* Made light-mode hover styles in the top menu and tab search and management menu match the shared context menu style.

## 2026-11-30
### Important
Firefox 162 makes **Nova the default design with no option to switch it off**. Liquid Mica has been updated to keep the original look and feel. See the Nova-specific changes below.
### Nova design
* Restored dark gray icons (white in dark mode) in place of Nova’s purple tones.
* Restored rounded rectangles for the address bar, buttons, context menu highlights, and autocomplete. Button backgrounds still use Nova’s purple tones.
* Restored the translucent blur in the address-bar dropdown and made the lower corner radius match the upper corners.
* Restyled the “Ask about this text” popup that appears when selecting text to match the original context menus more closely.
### Changed
* Disabled the menu opening and closing fade animation because it was not behaving as intended.
* Restyled the new playback speed menu in Picture-in-Picture to match the theme.
* Added a small divider between split tabs.
### Fixed
* Made Picture-in-Picture’s top buttons (close and return to tab) use the same hover backgrounds as the bottom buttons in light mode. Picture-in-Picture retains a slightly dark background in either theme.
* Fixed the Floorp sidebar panel’s top bar not displaying correctly in light mode.
* Fixed the divider appearing outside the split tabs in horizontal mode or below the first tab in vertical mode.
* Fixed the search engine name and arrow not displaying correctly in the search engine picker on the left of the address bar in light mode.
* Fixed hover styles not appearing correctly in the Firefox sidebar.
* Fixed the edit bookmark and save password popups showing dark backgrounds in light mode.
* Fixed the external app launch permission prompt not displaying correctly in light mode.
* Fixed rectangular backgrounds and missing theme styles in form validation messages, input suggestions, and Firefox Relay notifications.
* Removed the rectangular background behind the middle-click autoscroll icon.

## 2026-10-09
### Changed
* Renamed files to use the default filenames. In particular, changed `userContents` to `userContent` so Firefox can apply it correctly.
* Added light-mode support. Visible issues were addressed where possible, but some areas may still be unstyled.
* Rounded the Picture-in-Picture window corners using a Windows setting and restyled the controls to match the theme.
### Fixed
* Reduced tab area heights to avoid clipping after Floorp 12.19.0 lowered the default Proton tab bar height. Standard Firefox is unaffected.
* Restored the translucent background of the address-bar dropdown after it became opaque in Firefox 157.
* Reduced the selected tab’s outer shadow so it no longer gets clipped.
* Fixed the sign-in prompt in the application menu being squashed by fixed sizing while signed out.
* Made extension permission update prompts and address and password autocomplete match the theme.
* Fixed tabs snapping to the far right when dragged in split view.

## 2026-09-06
### Changed
* Restyled the password autocomplete menu introduced in Firefox 155 to match the theme.
### Fixed
* Removed the extra rectangular hover highlight in the address bar’s search engine picker.
* Made the location permission prompt match the theme.
* Fixed broken styling in the Mozilla Sync sign-in-again notification (still needs verification).
* Restored Mica blur on the toolbar in Floorp’s Zen Mode.

## 2026-08-25
### Changed
* Unnamed tab groups are now shown as a bar instead of a square.
### Fixed
* Fixed missing tab group menu styles.
* Fixed the tab group divider protruding only on the selected tab.
* Fixed tabs that should be hidden by a group remaining visible in horizontal tab mode.
* Fixed the hidden tab count wrapping because its display area had a fixed size.

## 2026-08-22
### Fixed
* Made prompts for sites to open apps or services match the theme.
* Made ordinary menu buttons consistently square, except buttons that need a flexible width, such as Mozilla VPN.
* Made the AI tooltip that appears on text selection match the theme.
* Fixed the address bar’s DRM button remaining in its hover state.
* Fixed hover areas not resizing to fit when two icons appeared in the address bar.
* Removed hover styling from disabled buttons.

## 2026-08-17
### Changed
* Made AI-related menus match the theme.
### Fixed
* Fixed overlapping buttons and persistent hover states when two icons appeared on the left of the address bar.

## 2026-08-14
### Fixed
* Fixed button hover highlights not retaining a square shape.
* Fixed the container indicator backgrounds in vertical and horizontal tabs.
* Fixed mismatched heights, overly dark backgrounds, and overlapping hover styles for split tabs in horizontal mode.

## 2026-08-13
### Fixed
* Fixed the selected tab background appearing gray in vertical tab mode.

## 2026-08-11
Initial release.
