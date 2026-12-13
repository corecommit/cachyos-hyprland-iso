# Changelog

## [1.3.0] - 2026-12-13

### Added
- The CPU item in the bar now shows the CPU temperature when you hover it: the temperature **now**, the **lowest** and the **highest** it has been since boot, next to the usage, load and frequency that were already there. The temperature comes from the CPU's own sensor (AMD `k10temp`, Intel `coretemp`, ARM `cpu_thermal`) and falls back to the thermal zones; without any sensor (some virtual machines) the tooltip says "no sensor found". The CPU item is now a small script, `~/.config/hypr/cpu.sh`, like the memory item.
- The screen freezes while you drag an area for a screenshot (`Print` or `Super + Shift + S`, and the two area entries in the command palette), like the Snipping Tool on Windows: what you see is exactly what gets captured, even if a video or an animation is playing. Pressing `Esc` or clicking away unfreezes it. The full-screen screenshot (`Super + Print`) is unchanged. This adds `hyprpicker` to the package list; without it the screenshot still works, just without the freeze.

### Fixed
- Opening a terminal with `Super + Enter` (or any new window) while another window was fullscreen no longer leaves you looking at a fullscreen window. A new window now takes the other window out of fullscreen and tiles next to it (`new_window_takes_over_fullscreen = 2`).

### Changed
- `save-progress` no longer saves Brave's cache and regenerated data. These folders in `~/.config/BraveSoftware/Brave-Browser/` are skipped: `Default/Service Worker`, `Default/IndexedDB`, `Default/GPUCache`, `Default/adblock_cache`, `Default/blob_storage`, `Default/Download Service`, `Default/DawnWebGPUCache`, `Default/DawnGraphiteCache`, `screen_ai`, `component_crx_cache`, `extensions_crx_cache`, `GPUPersistentCache`, `DeferredBrowserMetrics`, `BrowserMetrics`, `CertificateRevocation`, `Safe Browsing`, `aoojcmojmmcbpfgoecoadbdpnagfchel`, `OnDeviceHeadSuggestModel`, `SSLErrorAssistant`, `PKIMetadata`, `hyphen-data`, `Dictionaries`, `segmentation_platform`, `Crash Reports`, `ZxcvbnData`, `SafetyTips`, `FileTypePolicies`, `MEIPreload`, `Crowd Deny` and `tor`. Brave recreates all of them on its own, and they used up save space for nothing. Your logins, cookies, bookmarks, history, extensions and settings are still saved.
- The `save-progress` help, the login message, the README and the release notes now mention that Brave's cache data is skipped.

### Notes
- Brave's open tabs are still saved (`Default/Sessions`, `Default/Sessions_Encrypted` and `Default/Session Storage` are not skipped), so your tabs reopen after the next boot as before.
- This only affects new saves. An older save that already holds the skipped folders is restored as it is until you run `save-progress` again.

## [1.2.4] - 2026-12-04

### Fixed
- **The clipboard is usable again.** `wl-clip-persist` was in the package list since 1.1.x but never actually started, so anything you copied vanished the moment you closed the app you copied it from — and on a live session where apps come and go, that felt like "the clipboard doesn't work at all". It now starts at login (`wl-clip-persist --clipboard regular`, the primary selection deliberately untouched as its README recommends) and `updateos` also starts it in a running session that was updated from an older ISO. The Verify step now fails the build if either the cliphist watcher or wl-clip-persist is missing from the autostart.
- Picking an entry in the clipboard popup (Super+C) could paste the previous clipboard contents on a slow machine. The popup now waits for `wl-copy` to exit before sending the synthetic Ctrl+V — wl-copy only exits after the compositor has confirmed the new selection, so the paste can never race ahead of the copy. The old fixed 0.25 s delay is gone (both flavours).
- The paste helper now retries `hyprctl dispatch sendshortcut` for up to ~0.5 s while the compositor is still handing keyboard focus back after the popup closes, instead of falling back to `wtype` at the first "window not found" (both flavours).
- `LD_PRELOAD=libgtk-layer-shell.so` leaked into child processes spawned by the popups: `cliphist` (list/decode/delete) and `hyprctl` from the Rust popups, and `nmcli`, `pactl`, `rfkill`, `notify-send` and the power-menu commands from the Python popups. This is the same failure class the 1.2.2 notes described as "could make them fail silently". All children now get a clean environment (both flavours).
- Clipboard history no longer stores mixed text+image selections twice. The two `wl-paste --type text/image --watch cliphist store` watchers are replaced by the cliphist-documented single `wl-paste --watch cliphist store`; cliphist reads the MIME type from the `CLIPBOARD_TYPE` variable wl-paste sets.

### Notes
- Everything above applies identically to both flavours: the Rust popups (`hypr-ui`) and the Python popups (`python-ui/`) got the same fixes.

## [1.2.3] - 2026-11-26

### Added
- `updateos --usb`: update from a USB. It waits for a plugged-in stick that has the new version (flashed with the new ISO, or with the `.iso` file on it) and lists what it finds, the same as `updateos` with no argument. It cannot be combined with an ISO file, folder or device, and works together with `--yes`. `updateos --help` now describes it and shows examples.

### Changed
- `save-progress` now skips files over 20 MB instead of 10 MB. The limit is one setting (`MAX_MB`) at the top of the script, and the help, the skipped-files message and the release notes follow it.
- `save-progress` no longer saves caches and downloaded dependencies at any depth in your home folder: `.cache`, `.caches`, `.npm`, `.pnpm`, `.pnpm-store`, `.yarn`, `.bun`, `node_modules`, `__pycache__`, `.gradle`, `.m2`, `.cargo/registry`, `.cargo/git`, `.local/share/pnpm` and the trash. They can be downloaded again and used up the save space. The existing browser cache and lock-file skips are unchanged.
- The login message now shows `updateos --usb`.

## [1.2.2] - 2026-11-12
 
### Added
- Detailed tooltips for the disk, CPU and memory items in the bar, in the same style as the Wi-Fi, volume and clock tooltips. Disk shows used, free and total space with percentages; CPU shows usage, load and frequency (average and maximum); memory shows used and total with percentage, available, cache, a usage bar and swap (or "none").

### Changed
- The disk usage item in the bar now sits after the memory and CPU items.

### Fixed
- The clipboard popup now pastes into the window you came from in both flavours. The window class is captured **before** the popup opens; previously it was read after the popup had taken keyboard focus, when Hyprland could report no active window. This made the popup send plain Ctrl+V instead of Ctrl+Shift+V in terminals, and skip pasting altogether when the class came back empty. It now always pastes, with Ctrl+Shift+V in terminals and Ctrl+V elsewhere.
- The delay before the synthetic paste is now 0.25 s instead of 0.2 s, giving the popup more time to close and hand focus back.
- Installing packages on the live ISO no longer fails with "signature is unknown trust" when the machine's hardware clock is wrong at boot (for example a clock that holds local time instead of UTC). The pacman keyring is created before the clock is synchronised, so its master key could be dated in the future, which made every signature check fail. The background pacman sync now waits for the clock to synchronise, rebuilds the keyring only if its key is dated in the future, then syncs the package databases. `systemd-timesyncd` is also enabled explicitly.
- Clicking an entry in the clipboard popup (or pressing Enter) now reliably pastes it. `wl-copy` and the paste helper no longer inherit `LD_PRELOAD=libgtk-layer-shell.so` from the popup (both flavours), which could make them fail silently. The paste is now sent with Hyprland's own `sendshortcut` to the exact window you came from (captured by address before the popup opened), with `wtype` only as a fallback.

## [1.2.1] - 2026-11-12

### Changed
- The Wi-Fi, volume, power and clipboard popups are rewritten in Rust (`hypr-ui`). They look and work the same as in 1.2.0: same layout, colours, keys and buttons.
- The wallpaper generator, the workspace-button daemon, the Brave new-tab wallpaper watcher and the two small helpers behind popup placement and the keyboard layout name are now one small Rust program, `hypr-helper`. The wallpaper generator makes exactly the same pictures as before: the same three looks and colour harmonies, so a given seed gives the same wallpaper.
- Nothing on the **rust** ISO needs Python any more. `python-gobject` is no longer added to the package list, and `python` itself stays only if another package pulls it in.

### Added
- **Two ISO flavours from one workflow run**: `cachyos-hyprland-<version>-rust-x86_64.iso` (the default, exactly this ISO) and `cachyos-hyprland-<version>-python-x86_64.iso`, the same ISO except the popups and helpers are the old Python programs, shipped in `/usr/share/cachyos-hyprland/py/` and reached through `/usr/bin/hypr-ui` and `/usr/bin/hypr-helper` shell wrappers. Both flavours are attached to the same release, with one set of notes. Everything outside the popups and helpers — bar, keybinds, themes, `save-progress`, `updateos` — comes from the same workflow, so a change made once reaches both.
- `updateos` works with both flavours, and can switch between them: each ISO now records its flavour in `/etc/cachyos-hyprland-release`, the version list shows it (for example `1.2.1 (python)`), and the same version in the other flavour is offered as an update instead of being skipped as "already running". When the flavour changes, the open popups and helpers of the old flavour are closed before the files are replaced, and the workspace buttons and the Brave wallpaper watcher are restarted afterwards. The Brave wallpaper watcher is now restarted on every update, not only on a flavour switch.
- `~/.config/hypr/popups.conf`: the size and position of the popups (distance from the top and right edge, widths, heights, the volume limit, the number of clipboard entries). Change a number, save, and open the popup again; there is nothing to restart. The Python flavour honours the same keys as the Rust one.
- `~/.config/hypr/popup-user.css`: your own styling for the popups, applied on top of the built-in look every time a popup opens.

### Notes
- There are now two flavours (see above). The Python one adds `python` and `python-gobject` to the ISO, so it is larger, and its popups are slower to open than the Rust ones because the interpreter starts first. No measured sizes or times yet: run the workflow and read the release table.
- The popups are programs now, so the `*-popup.py` files in `~/.config/hypr/` no longer exist on the rust ISO (and are not used if an old copy is still there; the python flavour keeps its copies under `/usr/share/cachyos-hyprland/py/`). To move the Wi-Fi or volume popup, change `right_margin` in `popups.conf` instead of editing a `.py` file as described for 1.2.0.
- Changing what a popup does (not how it looks or where it sits) now needs a new build of the ISO (rust flavour) or an edit to the Python files (python flavour).

## [1.2.0] - 2026-11-10

### Added
- New Wi-Fi popup. Click Wi-Fi in the bar to open a panel with an on/off switch, a refresh button and the list of nearby networks (signal bars, a lock on secured ones, "connected" on the current one). Saved networks connect with one click; new ones ask for the password right under the network. Click again, press Esc or click outside to close it. It replaces the old `nmtui` window.
- New volume popup, replacing pavucontrol. It has a slider and mute button for the output, one for the microphone, and one for every app that is playing. With more than one output device you can switch between them (playing apps move along). It follows changes made with the volume keys.
- New power menu popup: Lock, Log out, Suspend, Reboot and Shut down. Use the arrow keys and Enter, click, or press the letter shown next to each entry (L, O, S, R, P).
- Clipboard history popup. Press **Super+C** (or pick "Clipboard: History" in the command palette) to see what you copied, with text as a preview and images as thumbnails. Type to search, use the arrow keys and Enter (or click) to paste an entry into the window you were in. Delete or the ✕ removes one entry, and "Clear all" (click twice to confirm) empties the history. It opens next to the mouse pointer and stays on screen.
- Redesigned tooltips for the bar. Wi-Fi shows the network, signal in % and dBm, band, IP, gateway, interface and live speeds. Ethernet, "Not connected" and "Wi-Fi is off" got the same look. Volume shows the output device, volume and microphone level. The clock tooltip is a calendar with week numbers: scroll to change month, right-click to switch the view, middle-click to jump back to today.
- The bar now shows the Wi-Fi icon with "off" while Wi-Fi is switched off.
- "System: Change Keyboard Layout" in the command palette.
- `wtype` is now included (it lets the clipboard popup paste for you).

### Changed
- Double-clicking the clock now opens a searchable timezone list, sorted by UTC offset, with the current time in each place. "Custom offset…" at the top still lets you type `5:30`, `5`, `-8` or a name like `Asia/Tokyo`. If setting the timezone fails, the notification now shows the reason.
- The keyboard layout menu is simpler and opens as a normal window.
- The app launcher, command palette and other menus are wider (650 px) and have rounder corners.
- The Keyboard Shortcuts window (Super+F1) now lists Super+C and the new Wi-Fi and volume popups.

### Removed
- pavucontrol and the window rule that placed it under the volume button.

### Fixed
- The Wi-Fi icon disappeared from the bar when Wi-Fi was turned off, so there was no way to turn it back on. It stays visible now and the popup has the switch.
- The power menu did not show up.
- The keyboard layout menu did not work.

### Notes
- Apps can't see where the text cursor is on Wayland, so the clipboard popup opens at the mouse pointer instead.
- Clipboard history is kept in RAM and is gone after a reboot. `save-progress` does not save it. It stores everything you copy, passwords included, so use "Clear all" when needed.
- Pasting uses Ctrl+V, or Ctrl+Shift+V in terminals.
- The Wi-Fi and volume popups sit at the top right under the bar. If one looks misplaced on your screen, change `RIGHT_MARGIN` at the top of `~/.config/hypr/wifi-popup.py` or `volume-popup.py`.

## [1.1.4] - 2026-11-08

### Added
- `updateos` command: update the running system from a USB without rebooting. Run it in a terminal, then plug in a USB flashed with the new ISO, or one that has the `.iso` file on it. Your files, saved Wi-Fi networks, timezone, wallpaper and colours stay. The bar, keybinds, launcher and notification config are refreshed from the new version (your old copies are backed up in `~/.local/share/update-backup/`), and the bar restarts by itself.
- `--help` (or `-h`) for `save-progress` and `updateos`. It shows what the command does and its options, and works without a password. An unknown option now prints the help instead of being ignored.
- Brave gets a new random wallpaper on every new tab. It is made by the same generator as the desktop wallpaper and placed in `~/.config/BraveSoftware/Brave-Browser/Default/sanitized_background_images/`. The old picture is deleted each time, so only one ever exists. A new one is also made at login, on Super+Shift+W and when Brave starts.
- After a toram boot restores your saved files, it now tells you when the USB is free to unplug.
- `rsync` is now included (needed by `updateos`).

### Changed
- New top bar, made to match the reference screenshot: a flat dark bar (`#282828`) with a steel-blue frame, a small gap to the top, left and right and slightly rounded corners. Every item is a small rounded pill (`#413d3a`) with gold text and icons. Left side: disk usage, memory (percent, hover for used / total), CPU and battery. Middle: all 4 workspace buttons (the active one is filled gold). Right side: tray, keyboard layout and brightness (only when relevant), volume, Wi-Fi with live network speed, and the clock with the date. The window title is no longer in the bar.
- 4 workspaces instead of 3. Super+1 to 4, Super+Shift+1 to 4, Super+, / Super+. and Super+scroll cycle through all of them. All four are always shown in the bar.
- New colours for the whole system: primary is now gold `#c7ab7a` (was lavender `#b4befe`) and secondary is steel blue `#819299` (was pink `#f5a6d7`). They are used for the bar, window borders (active = steel blue), lock screen, notifications, the app launcher and terminal cursor/selection. Backgrounds are now `#1d1d1d` (base), `#282828` (bar) and `#413d3a` (pills). Super+P (wallpaper colours) still replaces them with colours from the picture.
- The volume, language and timezone popups now open right under the floating bar.
- Better wallpaper generator: three looks (soft glows, flowing aurora ribbons, smooth mesh gradient) in matching colour harmonies, with a light vignette and fine grain so there is no colour banding. Used for the desktop and for Brave.
- Brave: the search widget on the new tab page is now off too (top sites, clock, news, cards and sponsored images were already off).
- README, welcome message and the Keyboard Shortcuts window (Super+F1) updated.

### Removed
- The launcher, power and idle buttons from the top bar. Super+Space, Super+X and the command palette (Super+Shift+Space) still work.

### Fixed
- `updateos` stopped with `rsync: --numeric-owner: unknown option` and copied no system files. It now uses the correct `--numeric-ids`.

### Notes
- Open programs keep running the old version after `updateos` until you restart them, and a new kernel only starts after a reboot.
- Your current ISO does not have `updateos`, so boot this version normally once. Later updates can use it.
- Brave only shows the generated picture once "Use your own" is picked for the background in Brave's new tab settings (Customize). Pick it once and it stays.

## [1.1.3] - 2026-11-08

### Added
- Brave gets a new random wallpaper on its new tab page every time it is opened.
- `save-progress` now also saves your saved Wi-Fi networks and your timezone, and restores them at boot.

### Changed
- `save-progress` now lists every file it skips for being over 10 MB, with its full path and size, instead of only a count.
- When `save-progress` overwrites a save, it deletes all the old saved data and writes the new one in its place. The old save is kept until the new one is complete, and if there isn't room for both you're asked whether to delete it first.
- Corners are less rounded across the desktop: windows, the bar, the app launcher and notifications.
- README updated: Brave, the current shortcuts, and a new "Saving your progress" section.

## [1.1.2] - 2026-11-07

### Added
- `save-progress` command: run it in a terminal to save your home folder (files up to 10 MB each) to the USB you booted from. Next boot the ISO finds the saved data and restores it automatically ("FOUND DATA! TRANSFERRING OVER..."), so browser logins and files survive reboots. Works with USBs written by balenaEtcher / Rufus DD mode (creates a small save partition) and with Ventoy / Rufus ISO mode (saves a folder on the USB).
- Inter is now the UI font (bar, launcher, notifications, lock screen, GTK apps).
- Chinese text now displays correctly (WenQuanYi Micro Hei is included as the fallback font).
- The welcome box and `README.txt` now explain how to keep your files.

### Changed
- Brave now uses `--password-store=basic` so logins saved with `save-progress` open again after a reboot.

### Removed
- Brave's custom random-wallpaper new tab page and homepage override. Brave starts as normal, with its sponsored images, widgets and news still turned off.

### Notes
- The ISO is about 20 MB larger because of the new fonts.
- The save is not encrypted. Keep the USB safe. Installed programs and system settings are not saved.

## [1.1.1] - 2026-11-07

### Added
- Workspace buttons 1 2 3 in the top bar; the active workspace is highlighted and workspaces with windows are brighter.
- A new random wallpaper at every login, so it is different each time. Press Super+Shift+W for another one.
- Brave opens a plain new tab page showing a freshly generated random wallpaper on every start (the old one is deleted). Sponsored images, top sites, Brave News, the clock and cards are turned off.
- Thunar file manager, with gvfs (trash and mounts) and tumbler (thumbnails).

### Changed
- Super+Space now opens the same app launcher as the square button in the bar. Super+D does the same, and pressing it again closes it.
- Thunar replaces Nautilus as the file manager (Super+E, the command palette).
- The Keyboard Shortcuts window (Super+F1) is now a floating, colour-coded, searchable terminal window.
- Only workspaces 1 to 3 exist. Super+, / Super+. and Super+scroll cycle between them.

### Removed
- anyrun and its AUR build step, which makes builds faster.
- Nautilus.

### Fixed
- The file picker for Super+P could open tiled instead of floating on newer zenity.

## [1.1.0] - 2026-11-07

#### New
- **Wallpaper colours.** Press **Super+P**, pick any image, and it becomes your wallpaper. The top bar and the terminal are recoloured to match it. You can also run it from the command palette ("System: Wallpaper theme").
- **anyrun launcher.** **Super+Space** now opens anyrun, a fast app launcher. If anyrun can't be included in a build, Super+Space opens the command palette instead.
- **Set your timezone from the clock.** Double-click the clock in the top bar and type a UTC offset (`5:30`, `5`, `-8`) or a zone name such as `Asia/Tokyo`. Hovering over the clock shows the full date and a calendar.
- **Keyboard layout menu.** Click the layout indicator in the top bar to pick US, German, French or Spanish from a dropdown. **Super+Alt+Space** still cycles through them.
- **Your btop settings.** btop starts with the horizon colour theme and a ready-made layout.

#### Changed
- **Nautilus replaces Thunar** as the file manager (**Super+E**). Nautilus can extract and compress archives by itself, and File Roller is still included.
- **Command palette moved to Super+Shift+Space**, since Super+Space is now the launcher.
- **Top bar menus open under their button.** The power menu, Wi-Fi list, volume mixer and layout menu all appear right below the button you clicked.
- **Simpler power menu.** It now uses the same look as the app launcher and command palette.
- **Wi-Fi click** now opens a compact floating Wi-Fi list that is ready to connect. Click again to close it.
- **Workspace buttons removed** from the top bar to give it more room. Workspaces still work with the usual shortcuts.
- **The clock** no longer switches to the date when clicked, because the date is in its tooltip.
- The shortcuts cheatsheet, welcome message and terminal greeting list the new shortcuts.

#### Removed
- Thunar and its archive plugin.
- The separate power menu stylesheet.

## [1.0.5] - 2026-11-07

#### New
- **Shortcuts cheatsheet.** A window with every keyboard shortcut pops up the first time you log in. Press **Super+F1** any time to open it again.
- **Switch keyboard layouts.** US, German, French and Spanish layouts are ready to use. Press **Super+Alt+Space**, or click the layout indicator in the top bar, to cycle through them.
- **Automatic timezone.** On first boot (with internet) the clock sets itself to your timezone instead of staying on UTC. If it can't tell, you get a notification with the command to set it yourself.
- **New lock screen look.** **Super+L** now shows a blurred wallpaper with a big clock and the date. There is no password on the live session, so just press Enter to unlock.
- **Nicer notifications.** Pop-ups match the dark theme and appear in the bottom-right corner.
- **Welcome message and README.** The login message explains how to try and install the system (`sudo calamares`), and a short README is included with the ISO.

#### Improved top bar
- **All 9 workspaces are shown.** Before, only the first five appeared, so workspaces 6 to 9 were invisible. The buttons are clickable.
- **More at a glance.** The bar now shows brightness, CPU usage, memory usage and your keyboard layout, plus a button that keeps the screen awake.
- **Scroll over the brightness indicator** to change brightness.
- **Click Wi-Fi** to open a proper network window instead of a text menu.
- **Click the volume** to open a full audio mixer where you can pick speakers and test your microphone. Right-click the volume to mute.

#### New apps included
- Mousepad (text editor), imv (image viewer) and btop (system monitor)
- Pavucontrol (audio mixer) and the Network Connections editor
- Swappy, to draw on and annotate screenshots
- File Roller, so you can open and extract archives straight from the file manager
- Emoji support everywhere
- Your Documents, Downloads and other standard folders are created for you
- Copied text stays available after you close the app you copied it from

#### Other changes
- Removed zram swap. The live system already runs from RAM, so extra compressed swap wasn't helping. Logs, the package cache and background timers are still kept small.
- The ISO is slightly larger because of the new apps and fonts.

## [1.0.4] - 2026-11-06

#### New
- **Brave browser** replaces Firefox. Open it with **Super+B** or from the app launcher. It starts in dark mode, runs natively on Wayland, and uses a small cache and fewer processes to go easy on RAM.
- **Power menu.** Press **Super+X**, click the power button in the top bar, or pick "Power menu" in the command palette to lock, log out, reboot or shut down from a clean icon menu.

#### Improved
- **Redesigned top bar.** Rounded panels with a launcher button, the current window title, workspace buttons, memory usage, a clock with the date, and the power button.
- **Dark everywhere.** GTK apps such as the file manager now use the dark theme, and the app launcher has a new dark, rounded look.
- **Command palette** (**Super+Space**) now has an icon in front of every entry and a clearer search prompt.
- **Terminal** uses a plain black background with a lighter, cleaner prompt.

#### Removed
- Firefox.

## [1.0.3]

#### New
- **Hyprland is the default desktop again**, with a polished look: a top bar with clock, system stats, workspaces and tray, a blurred dark-blue wallpaper, and the kitty terminal, fish shell and fastfetch ready to go.
- **Screenshot shortcuts.** **Super+Shift+S** or **Print** selects an area, and **Super+Print** captures the whole screen. Screenshots are copied to the clipboard and saved in `~/screenshots/`.

#### Improved
- Installing software works right away once you're online. No more running `sudo pacman -Sy` first.
- Smoother on low-memory machines: compressed swap in RAM (zram) is enabled, logs and crash dumps no longer eat memory, and downloaded packages are cleaned up after each install.
- Fewer background tasks running in the live session.

#### Fixed
- The touchpad error "unknown config key input.touchpad.tap-to-click". Tap to click works.

## [1.0.2]

#### Changed
- Tried KDE Plasma alongside Hyprland. It made the ISO about 2.16 GB, so Hyprland is the only desktop again.

#### Tested
- Real hardware, including the "copy to RAM" boot option.

## [1.0.1]

#### Improved
- Works better in virtual machines, including slow ones and common graphics setups (virtio, VMware, Hyper-V).
- Networking is on by default, so Wi-Fi and `nmtui` work out of the box.

#### Fixed
- The boot getting stuck in an emergency shell with "Failed to load your GPU driver(s)".
- A startup error about ModemManager.

## [1.0.0]

#### First release
- An unofficial CachyOS live ISO that boots into a Hyprland desktop instead of KDE Plasma.
- Comes with Waybar, Wofi, Mako, kitty, fish, fastfetch, Firefox and the Thunar file manager.
- Graphical login screen.
- The CachyOS installer is included.

#### Fixed
- ISOs that failed to boot with a missing kernel error.
