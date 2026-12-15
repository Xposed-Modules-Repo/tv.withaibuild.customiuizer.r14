# 米客 A14 — Changelog

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md) | English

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
