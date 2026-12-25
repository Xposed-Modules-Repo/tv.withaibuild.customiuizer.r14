# 米客 A14 — Changelog

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md) | English

## r2612.10

Changes since r2612.9:

- Fixed iOS Deck losing its stacked layout when a floating window was open.
- Fixed an issue where rotating the screen while entering iOS Deck could interrupt the gesture or reuse card positions from the previous orientation.
- Reduced repeated scroll calculations and header layout work as Deck cards settle.
- Simplified app selection for the clock and calendar. The hidden apps page requests the list again if the view is recreated before the launcher replies.
- Turning off screenshot customization restores the system format, quality and folder for subsequent saves. The quality slider now works with the default JPEG selection. Changing formats preserves extension-like text inside file names.
- The music visualizer stops requesting frames once the bars reach their targets. Reapplying the same color interval preserves the current timer.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.10)

## r2612.9

Changes since r2612.8:

- Under Apps & tools, enable opening external links in the default browser and select the source apps. Filter by system or third-party apps. Existing selections are preserved. Standard web requests and some in-app web screens are supported. Pages loaded directly within the current screen stay in the app.
- Xiaomi quick cards can now turn NFC on temporarily. The module only turns off NFC it enabled and leaves your default wallet unchanged. Both features are off by default and require a device restart after first enabling.
- “Restore update service defaults” lets you review services even when the switch is off or the original record is missing. Confirming the reset also removes changes other tools made to the listed services. Clearing the reminder removes only the version shown in Settings. The option to erase Updater data has been removed.
- When turning off restrictions on Daemon cloud sync and uploads, Security marketing or virus scans, you can confirm a reset of disabled components in that group if the original record is unavailable. Valid records still restore the saved states.
- Fixed notification swipe-down rules on devices with fixed-size app lists. Turning the switch off restores the system’s own rules.
- Multi-window now updates the split-screen and floating window buttons as the Recents menu opens on Xiaomi and POCO launchers. App sharing lists no longer override long-press tile settings. Turning off the tile option discards pending requests.
- Disabling orientation lock stops the tile’s saved choice from affecting rotation. Removing the tile clears that choice. Apps that request a specific orientation keep it.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.9)

## r2612.8

Changes since r2612.7:

- The new Control Center can display the battery percentage beside the icon independently. Restart System UI after changing this option. Duo uses its own battery settings.
- Restoring Updater services and other components preserves later manual changes. If services are already restored, the module verifies them and clears the local records. Failed saves can be retried. “Open system update” warns if the daily job service is unavailable.
- After System apps updater, Daemon or Security is upgraded, confirm a restore once the system, user, signer and original targets have been verified. If only the System apps updater entry was hidden, it can be unhidden even if the app is gone.
- Changing VPN targets after a manual disconnect no longer reconnects immediately. Wi-Fi rules release the old connection when switching targets and preserve a manually reconnected system VPN when turned off.
- Returning to Wi-Fi automatic settings rechecks newly granted permissions on the same network. Ringer and rotation notifications no longer trigger VPN connections. Changes to the location list, mode or switches invalidate pending actions.
- Fixed battery optimization exemptions being lost after sleep. Combining restriction controls with “Clear all data” preserves system app identity. Security keeps Wi-Fi rules on reload and PowerKeeper retains its original app groups. Restart the device after changing restriction or battery exemption persistence settings.
- Turning off the visualizer stops audio capture. The spectrum uses the actual sample rate. Silence no longer restarts rendering and hidden views skip artwork and wallpaper reads.
- Updated the WeChat donation code in About and the project documentation.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.8)

## r2612.7

Changes since r2612.6:

- Added an optional switch under App management to replace “Manage space” with “Clear all data”. Restart Security after changing the switch. App info and Storage then use the system confirmation for eligible apps. Turning the switch on does not delete data. Clearing the cache remains a separate action. See [#169](https://github.com/thetvplus/customiuizer-a14/issues/169).
- Fixed a case where “Disable Xiaomi updater services” stayed on after the original states were lost. Reboot after upgrading the module, then turn off the switch or tap “Open system update”. A valid record restores each service to its previous state. If the record is unavailable, you can review the disabled services and reset them to system defaults. This can undo restrictions set by other tools. Updater data is preserved.
- A warning now explains that Updater may crash while its services are disabled. After restoring them, check for updates in Updater. There is no need to clear the reminder or reset the app.
- Hold Power again to turn off Quick flashlight. Waking the screen or disabling the feature only turns off a light started this way. Your raise-to-wake setting stays intact. Double-pressing Volume Down for the flashlight leaves the camera key unchanged.
- Status bar sensors now follow the attached icons, settings and screen state. Re-enabling a reading restores updates, and turning it off preserves the second-row network speed tint. When you only display battery temperature, voltage or both, polling stops if system broadcasts supply the requested values.
- Fixed icons moved to the left disappearing from the lock screen when the status bar was rebuilt.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.7)

## r2612.6

Changes since r2612.5:

- iOS Deck temporarily hides the status bar only when landscape cards appear inside a portrait window. A bar that was already hidden stays hidden. Card layout and gestures are unchanged.
- Saving a shorter backup over an existing file now removes leftover bytes. Complete CUI2 backups still work. Imports of upstream Java serialization files have been removed. A separate warning now identifies launcher icon failures after a successful restore.
- Fixed wallpaper zoom staying disabled on unlock after turning off the launcher option. POCO Launcher now supports wallpaper zoom controls too. Restart your phone after first enabling the launcher option. For the Recents option alone, restart the launcher.
- Added “Remove extra wallpaper dimming” in Launcher settings. Enable it and restart your phone to preserve highlights in still wallpapers on the Home and Lock screens. The system’s dark mode dimming setting still applies.
- Fixed “Disable window-level blur” sometimes failing to apply at startup or staying active after a change in Developer options. Turning the switch off lets the system recalculate blur using its current settings and device state.
- Fixed background blur reverting to the system level when switching between the notification shade and Control center. Choose 0% to remove blur or Default to restore the system level on the next draw. Notification pop-ups keep their own blur.
- Resetting wallpaper zoom restores the system scale on the next zoom. Reopening Dark mode after toggling the user app controls refreshes the list and preserves your per-app choices.
- Fixed screen-off animation timing and the percentage of the timeout spent dimmed. Selecting the default restores system timing on the next animation or timeout calculation.
- Brightness limits now apply only to automatic suggestions. Manual brightness, doze and thermal limits stay under system control. Turning the feature off also restores native response times. The separate reset option waits for the screen to turn off.
- Hiding the charging animation preserves unplug and sleep cleanup. Choosing the default duration restores the timeout the system selects for each charging session.
- Turning off either menu filter restores the system results the next time you open that menu. Explicit app targets and work profile queries are left alone.
- The Dual Apps chooser now supports the main Xiaomi Security Core process (`com.miui.securitycore`). Enable this scope in your framework to use it. The chooser keeps the remaining option available for confirmation and never automatically opens the clone if both copies are hidden.
- Cancelling the file type dialog in Open with no longer adds the app to the hidden list.
- After the initial restart, editing per-app rotation or brightness lists or disabling a rule refreshes the current window. Turning off the rotation allowlist lets Android read the foreground app’s requested orientation again.
- When an app requests its own brightness, a per-app level or cap now respects manual brightness adjustments that HyperOS remembers for the task.
- The brightness editor and Android now use the same list of up to 256 apps. When all slots are full, saving a new level replaces one entry for an app outside the current list.
- Switching audio outputs during a player handoff preserves the new output’s volume. Disabling volume memory or removing the app from its list cancels pending restores.
- If Auto VPN cannot read the connection state, the client rejects a start, or the request times out, switching back to the same trigger app retries the connection. A manual disconnect still pauses automation until you remove all trigger apps from Recents and reopen one.
- A temporary failure to read VPN state preserves the existing connection and disconnection deadlines. Client mode keeps working if the system VPN profile store is unavailable.
- When Android reports an IKEv2 failure, Auto VPN releases its own failed session. Return to a trigger app to retry. Changing targets after a manual disconnect keeps automation paused.
- After you disable Auto VPN, a different session, a protected VPN or turning off automatic disconnection cancels pending cleanup. Wi-Fi rules leave pre-existing failed sessions alone on both entry and exit.
- Wi-Fi rules recognize manual VPN disconnections and switches on the same network. If the first state check fails, a VPN notification alone cannot trigger a reconnect.
- Auto Location counts time already elapsed when you change a pending delay. Leaving a blocklisted app or disabling automation cancels a pending location shutdown.
- The Launcher page now groups Compatibility & fixes under a heading with consistent spacing. Turning off the animation or app info fix restores normal launcher handling. The launcher also handles the click if both app info screens fail to open.
- Disable analytics now follows its displayed default on Xiaomi Launcher. Restart the launcher after changing it. POCO Launcher users can opt into the animation and app info fixes independently.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.6)

## r2612.5

Changes since r2612.4:

- “Clear HyperOS update reminder” now clears only the version shown in Settings by default. “Reset Updater” requires separate confirmation. Previously erased data cannot be recovered.
- Turning off “Disable Xiaomi updater services” restores each service to its original state. Tap “Open system update” to check for updates in the system app.
- Component recovery records stay on the device through settings imports and resets. You can retry a failed restore.
- Once the host receives the change, disabling lock screen tile protection stops interception and cancels pending panel reopens. Permission prompt suppression, Settings entry hiding and Wi-Fi password display also stop handling new requests when disabled.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.5)

## r2612.4

Changes since r2612.3:

- The language picker displays Arabic in its native script. Regional Arabic system locales also match the Arabic resources.
- Arabic page transitions follow the right-to-left layout. Exact-value settings accept Arabic-Indic digits and the Arabic decimal separator.
- If the left-side icon group fails to register, the module removes its view to avoid leaving an empty container.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.4)

## r2612.3

Changes since r2612.2:

- Control Center reads the brightness range on the first slider drag and continues to show the percentage as you drag.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.3)

## r2612.2

Changes since r2612.1:

- Single and dual rows save their heights and vertical offsets separately. Single-row mode defaults to the ROM height. Dual-row size controls preview changes to the total height, rows and gap together. Apps and the launcher use the same top boundary.
- The upper row retains the native cutout space, and the lower row has an independent left/right width split. Battery and temperature readings use one line in dual-row mode and return to their regular text size when the reading gets shorter.
- The iOS battery style aligns the actual digit shapes and follows the native light and dark tint and battery display mode. The five-dot signal style supports scaling and vertical adjustment.
- Battery and CPU temperatures can display independently when one source is unavailable. With charging-only battery readings and no other temperature display, polling stops when charging ends and resumes when charging starts.
- Clock appearance changes keep the system time format. Seconds and leading-zero options follow the current system hour format. Weather can refresh when enabled only in the notification shade.
- Detailed network speed uses separate default text sizes for single-line and stacked layouts. Turning off the system indicator preserves its formatting for the next time you enable it.
- Adjust or reset Smallest width from the Display settings. The same page can open the native contrast panel on ROMs that provide it.
- Regrouped settings cards and search entries for the screen, status bar, share menu, Open with, location automation and Dynamic Island feedback. Existing settings still apply.
- DECK aligns surrounding cards to the opening window and reuses that alignment within the same frame.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.2)

## r2612.1

- Adjusting volume manually cancels a pending per-app volume restore. Switching audio outputs discards stale readings.
- Fixed the Dynamic Island window handoff when returning Home during picture-in-picture entry. The music spectrum follows its current capture settings, and Wi-Fi and Bluetooth lists group aliases by address.
- Fixed status bar network sampling at zero counters and display rebinding during cleanup.

[Release](https://github.com/thetvplus/customiuizer-a14/releases/tag/r2612.1)
