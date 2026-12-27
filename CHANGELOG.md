# 米客 A14 — Changelog

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md) | English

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
