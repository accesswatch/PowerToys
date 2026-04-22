# Accessibility: Dynamic UI lacks live-region announcements for status/progress text (ZoomIt-focused)

Problem (ZoomIt scope):
Dynamic ZoomIt states (break timer countdown, recording status, snip result, live-zoom state) are not consistently exposed via `AutomationProperties.LiveSetting`, so screen readers may not announce state transitions.

Impacted ZoomIt areas:
- Break timer countdown and expiration banners shown during Break mode.
- Recording start/stop status and progress indicators when using ZoomIt recording.
- Snip/snip-OCR completion banners or notifications.

How verified:
- Repo grep shows `AutomationProperties.LiveSetting` is rarely used; `ZoomItPage.xaml` and runtime areas that produce dynamic state rely on TextBlocks and status UI without live-region attributes.

End-user experience (ZoomIt):
- Screen reader users do not receive live announcements when a break timer starts/expires, when recording begins/ends, or when a snip completes — they must rely on sound (if enabled) or manual polling, which is error-prone and inaccessible.

ZoomIt UI impact (PM view):
- Severity: High for timed and real-time features (Break, Recording, Live Zoom). Lack of live announcements can cause critical miscommunication (missed breaks, missed recording start/stop), leading to negative user impact and support requests.

Steps to reproduce (ZoomIt-focused):
1. Start a Break with a visible countdown while running a screen reader.
2. Observe that the countdown and expiration are not announced automatically.
3. Start and stop a recording and observe the recording status is not announced.

Proposed fix (ZoomIt-scoped):
- Mark dynamic TextBlocks and status regions with `AutomationProperties.LiveSetting="Polite"` for non-critical updates (countdown) and `Assertive` for urgent announcements (break expired, recording stopped with error).
- Ensure recording/snipping completion banners are exposed as live regions with contextual text (e.g., "Recording started", "Recording saved to <path>").
- Add test scenarios verifying live announcements for Break and Recording states.

Acceptance criteria (ZoomIt):
- Break start/expiry, recording start/stop, and snip completion are announced to screen readers with appropriate politeness level and contextual text.

Work completed (local, not pushed):
- Marked dynamic Demo/Break file description bindings in `src/settings-ui/Settings.UI/SettingsXAML/Views/ZoomItPage.xaml` as polite live regions so changes to the description are announced to assistive tech. Committed on branch `accessibility/zoomit-live-regions` (commit 744beb3f54).
- Marked hotkey and dynamic description `MarkdownTextBlock` elements in `ZoomItPage.xaml` with `AutomationProperties.LiveSetting="Polite"` so hotkey string updates and record/snippet descriptions are announced. Committed on `accessibility/zoomit-live-regions` (commit fe448d46a8).

Remaining runtime work (ZoomIt runtime):
- Recording start/stop and recording completion/saved notifications (runtime overlays): add UI Automation notification events or expose ephemeral on-screen status via a UIA-notification-compatible element. Files to change: `src/modules/ZoomIt/ZoomIt/VideoRecordingSession.cpp`, `GifRecordingSession.cpp`, and `Zoomit.cpp`.
- Break countdown and expiry announcements: raise a UIA notification or send a WM_* accessibility notification when the break expires. Files to change: `src/modules/ZoomIt/ZoomIt/BreakTimer.cpp` and `ZoomItBreak/ZoomItBreakScr.cpp`.

Proposed runtime approach:
- At key lifecycle points (Break started, countdown tick if desired, Break expired; Recording started, Recording saved, Recording failed; Snip completed), raise a UI Automation notification via the platform API so screen readers announce the textual status ("Break started: 00:10 remaining", "Recording started", "Recording saved to C:\\path\\file.mp4"). Use `UiaRaiseNotificationEvent` or `IUIAutomation` notification helpers in the native code where UI overlays are produced.
- Add targeted smoke tests (manual + automation) verifying that calling the notification path produces an announceable message (Narrator/NVDA verification).

Next steps:
1. Implement runtime UIA notification calls in the runtime ZoomIt code and add small smoke tests.
2. Review and sign off with manual screen reader checks (Narrator or NVDA) for Break and Recording flows.
3. Push PRs from `accessibility/*` branches to a fork once runtime changes are implemented.

