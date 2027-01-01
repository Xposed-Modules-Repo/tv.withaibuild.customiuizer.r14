# 米客 A14 — Changelog

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md) | English

## r2701.1

Changes since r2612:

- In Automatic VPN → Network rules → Apply automatic VPN to, choose All except selected networks or Selected networks only. An empty list allows every network in the first mode and pauses automatic connections in the second. Restart the device after first enabling Automatic VPN. Later rule changes take effect without a restart.
- With automatic disconnection enabled, leaving an allowed network immediately closes only a VPN connection the module can identify as its own. Connections of uncertain origin during a handoff stay open. Returning to an allowed network can reconnect the VPN if a trigger app is still in Recents. A manual disconnect still pauses automation.
- For supported VPN clients, the temporary connection screen opens in a separate task so it cannot bring the client's existing window to the foreground. The client may still briefly show its own connection prompt.
- Automatic VPN and Wi-Fi automation can match access points by name. Enter a BSSID to limit a rule to one access point. Grant precise location access at all times and allow access to nearby devices. With Location off, rules still work if the system supplies the connected Wi-Fi name. The current network is filled in only after connection completes.
- Lock screen trust distinguishes access points with the same Wi-Fi name. The Bluetooth list shows pairing status and lets you remove saved devices even after denying Nearby devices access. Leaving the settings page cancels pending scans.
- Long presses on the two lock screen shortcuts work independently. Disabling a long press restores the original tap action. Blocking a swipe on one side preserves the release gesture on the other side and the system snap-back animation.
- Fixed repeated double-tap actions when tapping the status bar or Control Center in quick succession. Cancelling a brightness adjustment, returning to the starting value or closing the window releases the temporary brightness. Lifting a finger from an earlier gesture no longer overrides a newer adjustment on the same display.
- The mobile data toggle follows the current data SIM, and Dynamic Island uses the actual SIM slot. Stacked numeric and graphical signal indicators combine two visible, active SIMs and restore the system icons when the pair is no longer available.
- Returning network speed to its default restores system sampling and text. Font and display size changes preserve the clock style and system tint. Fixed the battery bar’s initial state and rainbow alignment, and stopped Wi-Fi icon updates from affecting other icons.
- Automatic brightness and rotation follow the current user. Rotation lock preserves the current angle, and display configuration changes retain the selected rotation setting. Do Not Disturb preserves visual notification preferences. Dark mode switches based on the theme currently on screen.
- Fixed duplicate requests and stale messages during rapid Wi-Fi and hotspot toggles. Ringer feedback reflects the mode that took effect. Notification menu titles adapt to the panel width and the number of menu items.
- The lock screen, Dynamic Island and audio visualizer refresh artwork or colors when a player reuses an image for a new track. Lock screen artwork follows sleep and wake transitions.
- Per-app volume remembers manual adjustments in the volume panel and Control Center. Pressing a volume key at the upper or lower limit also cancels a pending restore. Fixed stale key repeats interfering with the next long press.
- Opening link settings or launching an app from App info keeps the intended user profile. The share and Open with lists include handlers for multiple items and links. Fixed the classification of documents, archives and other files.
- Prevent Security from crashing during ADB installs is off by default. Restart Security after enabling it. If the guard component is missing, the system cancels the install. Normal installs still require system confirmation.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2701.1)

## r2612

Monthly release r2612.

- Select Default or Vintage under About → Theme → Interface style independently of light or dark mode. Improved back gestures, dialogs, slider previews and search groups. Updated the donation code. Arabic supports right-to-left transitions and localized numbers.
- Overwriting a backup with a shorter file no longer prevents immediate restore. Import accepts complete CUI2 files only. Local maintenance records survive import and settings resets. Authorize Tasker again on a new device.
- Floating windows no longer flatten the Deck. Cards align with the current window during rotation and launch, with fewer layout passes when settling. Only a landscape Deck in a portrait window temporarily hides the status bar. Leaving recents or returning to portrait restores it. Blur stays within the recents window.
- Fixed notification and tile shortcuts to floating windows and reloading the hidden apps list. Xiaomi and POCO launchers refresh split-screen and floating controls. Turning off orientation lock or removing its tile releases the restriction. Disabled launcher fixes return control to the system.
- Remove static home and lock wallpaper dimming under Launcher → Layout and animations → Animations and wallpaper. Dark mode dimming still applies. Enable the Xiaomi Wallpaper scope and reboot. Zoom settings support POCO Launcher and restore native animations at default.
- Single and dual rows save separate heights and offsets. Adjust spacing, lower-row width and item placement, then restart SystemUI after switching row count. Choose system, Duo, iOS or custom battery styles. Fixed missing left-side icons on the lock screen, network speed sampling and tinting. Weather can appear in the notification shade alone.
- The new Control Center can show the battery percentage independently after restarting SystemUI. Duo retains its own setting. Brightness limits load on first drag. Battery and temperature readings follow display and charging state and remain independent when one is unavailable.
- Call rules respect their switch and avoid reopening an existing call screen. Fixed stale custom tiles after recreation or failed initialization. Turning off lock-screen tile, permission prompt, settings entry and Wi-Fi password overrides restores native behavior.
- After upgrading and rebooting, turn off Disable Xiaomi system update services and open System Update. If restrictions remain, review and confirm Restore update service defaults. This also clears overrides by other tools on the listed services. Clearing the reminder removes only the version notice.
- Maintenance switches restore recorded states while preserving components enabled later. App identity is rechecked after upgrades. Missing Daemon or Security records allow a confirmed reset of disabled components in that group.
- Under Apps and tools → App management, optionally replace Manage space with Clear all data. Restart Security to apply. Enabling it deletes nothing and the system still asks for confirmation. Fixed battery optimization exceptions lost after sleep. Reboot after changing persistence or full restriction.
- Under Apps and tools, route web requests from selected apps to the default browser. Inline navigation is left alone. Xiaomi card use can turn on NFC and only turn it back off if it enabled it. The default wallet stays unchanged. Both features are off by default. Reboot after first enabling them.
- Share and Open with filters release the next menu when disabled. Canceling file type selection no longer hides an app. Dual app selection requires the Xiaomi Security Core scope and never auto-opens a clone when both choices are hidden.
- Return to a trigger app to retry after a VPN startup error, timeout or IKEv2 failure. A manual disconnect pauses automation even if the target changes. Remove all trigger apps from recents and reopen one to resume. Wi-Fi rules preserve connections taken over manually.
- Wi-Fi rules recheck permission on return. Changing location rules or switching automation off cancels obsolete actions. Delay edits count elapsed time.
- Manual volume changes, output switches and list removal cancel stale restores. Disabling visualization stops capture and idle spectra stop requesting frames. Fixed a window conflict between Dynamic Island and picture-in-picture. If the island or return action is missing, check the mode, app lists and return switch, then restart affected processes.
- Disabling screenshot customization restores the system format, quality and directory. Long-press Power again to turn off the quick flashlight. Raise to wake and camera shortcuts are preserved.
- System → Display provides minimum width and the contrast panel where supported. Per-app brightness and rotation rules refresh the current window and respect manual brightness and thermal limits. Default blur, screen-off and charging animations follow the system.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612)
