# Accessibility: Icon-only Buttons and FontIcons missing accessible names


Problem (ZoomIt scope):
Icon-only `FontIcon` header icons and certain `Button` elements in `ZoomItPage.xaml` lack accessible names, so screen readers cannot convey their purpose to users configuring ZoomIt.

Impacted ZoomIt areas:
- `ZoomItPage.xaml` header icons on SettingsExpander controls (e.g., Zoom, LiveZoom, Draw, DemoType, Break, Record, Snip groups).
- Icon-only Buttons inside ZoomIt cards (e.g., `ZoomIt_Type_Font_Button`, `ZoomIt_DemoType_File_BrowseButton`, `ZoomIt_Break_SoundFile_BrowseButton`).

How verified:
- Read `ZoomItPage.xaml` and located `HeaderIcon` `FontIcon` uses and multiple `Button` elements created without `AutomationProperties.Name` or `ToolTip` in the ZoomIt view.

End-user experience (ZoomIt):
- A screen reader user cannot determine the function of icon-only header icons or browse/action buttons in ZoomIt settings, making it difficult to change the font, pick demo files, or interact with break/record settings.

ZoomIt UI impact (PM view):
- Severity: Medium–High. Key configuration actions (font selection, browse for demo file, set break sound) are obscured for assistive tech users, harming task completion and increasing support burden.

Steps to reproduce (ZoomIt-focused):
1. Open `Settings -> ZoomIt`.
2. Navigate to the Demo Type card or Type Font card with a screen reader.
3. Focus the icon-only buttons and observe the screen reader does not announce their purpose.

Proposed fix (ZoomIt-scoped):
- Add `AutomationProperties.Name` (localized) to each actionable icon-only `Button` and `AppBarButton` in `ZoomItPage.xaml` (e.g., `ZoomIt_Type_Font_Button` => "Select type font").
- If the icon is purely decorative, mark it with `AutomationProperties.AccessibilityView="Raw"`.
- Add a static check that flags icon-only `Button` elements in ZoomIt files missing accessible names.

Acceptance criteria (ZoomIt):
- Screen reader users can hear clear names for all actionable icon-only buttons and header icons in ZoomIt settings (e.g., "Select type font", "Browse demo file").

GitHub issue: https://github.com/microsoft/PowerToys/issues/47170

Status: Tracked upstream — this local tracker is closed. Follow the canonical issue above for updates, PR links, and reviewer discussion.

Work completed (local, not pushed):
- Added `AutomationProperties.LiveSetting="Polite"` for several dynamic description fields in `src/settings-ui/Settings.UI/SettingsXAML/Views/ZoomItPage.xaml` to improve announcement behavior for Demo/Break file changes (branch `accessibility/zoomit-live-regions`, commit 744beb3f54).
- Created focused per-fix branches for other accessibility fixes (local only):
	- `accessibility/zoomit-icon-names` — icon/button name fixes (committed locally).
	- `accessibility/zoomit-shortcut-automation` — `ShortcutControl` AutomationPeer and name exposure (committed locally).
	- `accessibility/zoomit-focus-order` — tab-entry / focus-order changes (committed locally).
	- `accessibility/zoomit-tests-ci` — test stubs and `TEST_PLAN_ZOOMIT_ACCESSIBILITY.md` (committed locally).
	- `accessibility/zoomit-keyboard-accelerators` — decorative FontIcon adjustments (committed locally).

Notes:
- All work so far is local and has not been pushed to `microsoft/PowerToys`. I will not push upstream unless you ask and provide a target fork/remote.
- Remaining work includes adding `AutomationProperties.Name` to icon-only buttons where appropriate, marking purely decorative icons with `AutomationProperties.AccessibilityView="Raw"`, and implementing runtime UI Automation notifications for Break/Recording overlays (see `issues/007-dynamic-ui-live-regions.md`).
 - Remaining work includes adding `AutomationProperties.Name` to icon-only buttons where appropriate, marking purely decorative icons with `AutomationProperties.AccessibilityView="Raw"`, and implementing runtime UI Automation notifications for Break/Recording overlays (see `issues/007-dynamic-ui-live-regions.md`).
 - Also marked hotkey/description `MarkdownTextBlock` elements in `ZoomItPage.xaml` with `AutomationProperties.LiveSetting="Polite"` to announce hotkey string updates and status descriptions (commit fe448d46a8 on `accessibility/zoomit-live-regions`).

