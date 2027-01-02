# wu - Windows Update, winget and Microsoft Store updates from the command line

```powershell
irm https://andrewpayne68.github.io/wu | iex
```

It elevates itself if needed (UAC prompt, then continues in an admin Windows Terminal tab) and shows a menu:

![The WINDOWS CLI MENU in Windows Terminal on Windows 11 Pro: 1 Windows Update CLI, 2 Winget Update CLI, 3 Store Update CLI, 4 OhMyPosh Terminal Setup and Theme, 5 Chris Titus Windows Utility, 6 Repair Windows, 7 Clean Up Disk Space, 8 Update History, 9 System Information, 10 Install Store and Winget (LTSC/Server), 11 Apply Windows Tweaks, 12 VMware Tools Installer & Updater, 13 Enable SSH to this Computer, 14 Enable RDP Connections to this Computer, 15 Debloat Microsoft Edge, 16 Terminal (Admin) Shortcut, 17 Install PDFcraft (all users / update check off), 18 Install Zed Editor with OLED Theme, 19 Install OLED Theme for Windows 11 (Windhawk), 20 Install DesktopInfo (all users / startup), 21 Install RustyRAR, r Reboot, q Quit](menu.png)

After each one finishes you're back at the menu.

**Restore points:** before Windows Update installs anything (1), before Repair Windows (6) and before the tweaks (11), wu makes a System Restore point ("wu: before ..."), so you can roll back from Settings > System > Recovery > System Restore. If System Restore is off it asks to turn it on. Windows normally allows only one restore point a day; wu lifts that limit for its own restore point and puts it back straight after. Windows Server has no System Restore, so there it just says none was made.

- **4** runs the [Windows Terminal + Oh My Posh installer](https://github.com/andrewpayne68/windows-terminal-ohmyposh): `irm https://raw.githubusercontent.com/andrewpayne68/windows-terminal-ohmyposh/main/install.ps1 | iex`. If winget isn't installed (or doesn't run), it first offers option 10 to install it. It then sets Windows Terminal's default color scheme to **CGA** (the same as Settings > Color schemes > CGA > Set as default)
- **5** runs [Chris Titus Tech's Windows Utility](https://github.com/ChrisTitusTech/winutil): `irm christitus.com/win | iex`. WinUtil opens its own window; close it to return to the menu.

Options 4, 5, 12 and 19 run their script inside wu's own PowerShell rather than a new process, because Microsoft Defender blocks a new `powershell.exe` whose command line downloads and runs a script.

Both run in their own Windows PowerShell 5.1 process in the same window, so they can't interfere with the menu.

## 1. Windows Update CLI

1. Checks Microsoft Update (or plain Windows Update if Microsoft Update isn't registered) with a live spinner.
2. Lists updates in three groups: **Recommended**, **Optional** (previews, feature packs) and **Drivers**, with KB, size and a restart flag.
3. You choose what to install:
   - `r` recommended, `o` optional, `d` drivers, `a` all
   - `1,3,5-7` specific numbers (mix freely: `r 9 12`)
   - `h 4,5` hides updates so they stop showing up
   - `l` lists again, `q` quits, Enter means recommended
4. Downloads each update with its own progress bar (percent, MB done / total, speed, elapsed), then installs each one with its own progress bar.
5. If Windows Update is already installing in the background, it waits for it, and it counts updates Windows installed meanwhile as done.
6. Prints a summary (with readable error codes) and offers a restart if one is needed.

## 2. Winget Update CLI

1. Runs `winget upgrade` and lists every app with an upgrade: name, ID, installed version -> new version.
   Pinned apps, and apps whose installer manages its own updates, are listed separately. Windows App Runtime is listed as left out: winget runs on it, so upgrading it through winget can hang, and Windows keeps it up to date anyway. You can still pick it by its number.
2. You choose: `u` (or Enter) all upgrades, `a` everything including the separate list, `1,3,5-7` numbers, `l` list again, `q` quit.
3. Upgrades each app one at a time, silently, with winget's own live download progress bar. ArtCraft Launcher is the exception: winget lists its updates but can't install them (`0x8A15002B`), so wu gets the installer from [its GitHub releases](https://github.com/storytold/craft-launcher/releases), checks its SHA256, asks before closing the launcher (with `-Install` it closes it without asking), installs it for your account and opens the launcher again. Other ArtCraft apps installed for all users (PhotoCraft, for example) are upgraded by winget with `ALLUSERS=1` added, because their installers refuse to update without it and stop with error 1603. winget refuses to update some apps installed for one account (portable ones such as uv and FFmpeg) from an administrator window (`0x8A15007D`), so wu runs those updates again without administrator rights, through a one-off scheduled task that it deletes afterwards. If winget reports a failure, wu checks which version is installed: some installers (Logi Options+, for example) finish the update and still return an error, and those count as upgraded. If an app's own installer really failed, wu shows its reason when the log has one.
4. Prints a summary with readable winget error codes (for example "the app is in use").

## 3. Store Update CLI

1. Asks the Microsoft Store which of your Store apps have updates, without installing anything yet.
2. Lists them with name, installed version and Store product ID.
3. You choose: `a` (or Enter) all, `1,3,5-7` numbers, `l` list again, `q` quit.
4. Updates each app one at a time with its own progress bar showing the stage (queued, downloading with MB done / total, installing) and the version change when done.
5. Prints a summary.

Windows Terminal can't be updated while it's open, and the menu runs inside it. So if Terminal has an update, wu leaves a hidden helper that waits until you close every Terminal window, then opens a small classic console window that updates Terminal with a progress bar and closes itself (it stays open if something fails). The helper gives up after 24 hours, and the last result is logged to `%TEMP%\wu-terminal-update.log`.

This uses the Store's own update API, which only Windows PowerShell 5.1 can call, so this part always runs in Windows PowerShell 5.1 (built into Windows) in the same window, even if you started from PowerShell 7.

## 6. Repair Windows

Asks first, then runs `DISM /Online /Cleanup-Image /RestoreHealth` followed by `sfc /scannow`, each showing its own live progress, and ends with a summary (DISM errors explained in plain words). Usually 10-30 minutes. Useful when updates keep failing.

## 7. Clean Up Disk Space

Measures, then lets you choose what to clean:

| # | Item | Notes |
|---|---|---|
| 1 | Your temporary files | Only items untouched for 1+ day; files in use are skipped |
| 2 | Windows temporary files | Same rules |
| 3 | Windows Update download cache | Skipped if Windows Update is installing; Windows re-downloads anything it still needs |
| 4 | Delivery Optimization cache | Update files shared with other PCs |
| 5 | Old update components | `DISM /StartComponentCleanup`: older updates can no longer be uninstalled afterwards; can take 10+ minutes |

`s` (or Enter) cleans the safe items 1-4, `a` everything, or pick numbers. It shows the space freed per item and in total. Links inside folders are never followed.

## 8. Update History

Read-only, no changes:
- **Windows updates:** the last 25, with failures in red and their error codes. Defender definition updates are folded into one line.
- **Apps installed or updated** in the last 30 days, from Windows' installed-apps list (this includes winget upgrades; winget keeps no history of its own).
- **Store apps installed or updated** in the last 30 days.

## 9. System Information

A one-screen summary of the PC, which is also copied to the clipboard so you can paste it into a ticket or a message:

```
Hostname:       PC-NAME
IP Address:     192.168.2.52
Edition:        Windows 11 Professional
Version:        25H2
Build:          26200
Locale:         en-GB
Installed:      21/11/2026
Last Boot:      05/12/2026 08:14:02
Uptime:         0d 10h 3m 12s
Last WU:        03/12/2026
CPU:            ...
CPU Cores:      8
RAM:            32 GB
GPU:            ...
GPU Memory:     8 GB
C Drive Size:   952.89 GB
C Drive Free:   412.33 GB
```

The edition name includes the Server year (2019, 2022 or 2025), and LTSC IoT is labelled as LTSC. GPU Memory comes from the graphics driver, because Windows' usual figure tops out at 4 GB. Integrated or virtual graphics show as "Shared Memory".

## 10. Install Store and Winget (LTSC/Server)

For Windows 10/11 LTSC, Windows Server 2022 and Windows Server 2025, which come without the Microsoft Store and winget. It shows what's installed, then asks before installing whatever is missing (it also updates an old winget):

- **winget:** downloads Microsoft's own release from [microsoft/winget-cli](https://github.com/microsoft/winget-cli/releases/latest): the App Installer bundle, its dependencies (VCLibs, Windows App Runtime) for your CPU (x64, ARM64 or x86) and its licence. Each download has a progress bar and is checked against the SHA256 hash Microsoft publishes with it. It's then installed for all users with `Add-AppxProvisionedPackage` (Microsoft's documented method for Server and LTSC), registered for you, and added to your PATH if needed.
- **Microsoft Store:** installed with winget from Microsoft's Store catalogue (`winget install 9WZDNCRFJBMP --source msstore`), which shows its own progress. If that fails, it falls back to Windows' own `wsreset -i`, which installs the Store in the background, and waits a few minutes for it to appear (3 on Server, 5 on LTSC). LTSC needs recent updates for this (option 1 first). Microsoft doesn't officially support the Store on Windows Server. On Server 2022 and earlier it isn't offered at all, so it's skipped there; winget and option 3 (Store app updates) work without it. On Server 2025 it's installed as above.

On other editions it just reports that both are already there.

## 11. Apply Windows Tweaks

Andy's recommended customisations, for your user account. It lists them and asks first:

- **Desktop:** show This PC
- **File Explorer:** show file extensions, open to This PC, status bar, thumbnails, hidden files stay hidden, folder windows in a separate process, no sharing wizard
- **Taskbar:** hide Task View, Cortana and People, no animations, main display only
- **Visual effects:** custom - smooth fonts, shadows under windows and the mouse pointer, window contents while dragging; no minimise/maximise animation, Aero Peek off

Before changing anything it saves an undo file to your Documents folder (`wu-tweaks-undo-<date>.reg`); double-click it to put every value back as it was. It also makes a restore point. It then offers to restart File Explorer so the changes show; sign out and back in for every visual effect to apply.

## 12. VMware Tools Installer & Updater

Runs [vmtools](https://github.com/andrewpayne68/vmtools) (the same as `irm https://andrewpayne68.github.io/vmtools | iex`) inside wu's own PowerShell. Like options 4 and 5 it doesn't start a new PowerShell process: Microsoft Defender blocks a new `powershell.exe` whose command line downloads and runs a script as a "Trojan", whatever the script is. In a Windows VM on VMware ESXi / vSphere, Workstation, Fusion or Player, it works out which VMware Tools suits that Windows and VMware product, then downloads it from packages.vmware.com and installs or updates it with a progress bar, a signature check and a restart prompt. Its own menu also offers a specific version, download only (installer or ISO), a prerequisites check and uninstall. Press `q` there to come back to this menu.

## 13. Enable SSH to this Computer

Turns on Windows' own OpenSSH Server so you can connect to this PC from another computer with `ssh user@pc`. It shows what's already set up, asks first, then:

1. Adds the **OpenSSH Server** optional feature if it's missing (`DISM /Add-Capability`, with DISM's own progress bar; it downloads from Windows Update).
2. Starts the `sshd` service and sets it to start with Windows. Its first start creates the PC's SSH host keys.
3. Lets SSH (TCP port 22) through the firewall on **Private and Domain networks only**, never Public ones such as cafe or hotel Wi-Fi. If the rule was already open to all networks, it narrows it.
4. Offers to give SSH sessions PowerShell (PowerShell 7 if installed) instead of Command Prompt.

It finishes with the exact `ssh` commands to use (by computer name and by IP address). Sign in with your Windows password, not your PIN. It warns if the network is set to Public, where the firewall blocks SSH. For key sign-in on an admin account, the public key goes in `C:\ProgramData\ssh\administrators_authorized_keys`.

## 14. Enable RDP Connections to this Computer

Turns on Remote Desktop, the same switch as Settings > System > Remote Desktop. It shows what's already set up, asks first, then:

1. Turns on Remote Desktop with **Network Level Authentication** on, which means you sign in before a session starts.
2. Makes sure the Remote Desktop Services service isn't disabled, and starts it.
3. Lets Remote Desktop (TCP and UDP port 3389, or the PC's own port if it was changed) through the firewall on **Private and Domain networks only**, the same as option 13. If the rules were open to all networks, it narrows them.

It finishes with the `mstsc /v:` commands to use, by computer name and by IP address. Sign in with your Windows password, not your PIN; for a Microsoft account, use its email and password. Administrators can connect; anyone else needs adding to the "Remote Desktop Users" group. Windows Home can't accept Remote Desktop connections, so there it says so and suggests option 13 instead. It also warns if a Group Policy turns Remote Desktop off, or if the network is set to Public.

## 15. Debloat Microsoft Edge

Makes Edge open to a plain new tab page with just the search box: no news feed, background image, quick links or Copilot. It also turns off:

- **Microsoft extras:** the sidebar, the Copilot button, shopping coupons, Microsoft Rewards, Collections, Follow, Drop, the text-selection mini menu and the Edge bar desktop widget.
- **Nagging and tracking:** promotions and recommendations, "make Edge your default browser" prompts, the first-run pages, feedback prompts and ads personalisation. Only required diagnostic data is sent.
- **Running when closed:** Startup Boost and running in the background after you close Edge.

It uses Edge's own policies (`HKLM\SOFTWARE\Policies\Microsoft\Edge`), which apply to every user on the PC, and Edge updates don't turn them back on. Edge then shows "Your browser is managed by your organization", which is normal whenever policies are set. `edge://policy` lists them.

It asks first and saves an undo file to your Documents folder before changing anything (`wu-edge-undo-<date>.reg`; double-click it, then restart Edge). If Edge is open it offers to close it so the changes apply when you reopen it.

## 16. Terminal (Admin) Shortcut

Puts a **Terminal (Admin)** shortcut on your desktop and in your Start menu. It opens Windows Terminal as administrator: double-click it and say Yes to the UAC prompt. It has Terminal's own icon. It runs plain `wt.exe` as administrator, and its icon is kept in `C:\ProgramData\wu\terminal.ico`, so the icon doesn't turn white when Terminal updates. If you have an older shortcut that turned white or doesn't open, run option 16 again to replace it. To pin it to the taskbar, search Start for "Terminal (Admin)", right-click it and choose Pin to taskbar. Running option 16 again just replaces the shortcuts.

## 17. Install PDFcraft (all users / update check off)

Installs the latest PDFcraft from its [GitHub releases](https://github.com/storytold/pdfcraft/releases/latest), because winget only offers an old version. It shows the installed and latest versions, then downloads the MSI for your PC (x64 or ARM64) with a progress bar, checks it against the release's `SHA256SUMS.txt`, and installs it with Windows Installer's own progress bar (`msiexec /passive`). It upgrades an older copy, including one installed by winget, and says so if you're already up to date. A copy installed only for your account is updated in place; anything else (a copy installed for everyone, as 0.22 and earlier were, or a new install) is installed for everyone on the PC (`ALLUSERS=1`). If the install fails, it shows the installer's reason and keeps its log in `%TEMP%\wu-pdfcraft-install.log`. It also turns off PDFcraft's update check at start (`update_check_at_start = false` in `%APPDATA%\PdfCraft\config.toml`, the same as the setting in Preferences), so the app doesn't ask about updates when it opens. Help ▸ Check for updates still works.

## 18. Install Zed Editor with OLED Theme

Installs the [Zed](https://zed.dev) code editor with winget (`ZedIndustries.Zed`), or offers to update it if it's already installed. If winget is missing, it offers option 10 first.

It then gives Zed the **OLED CGA** theme in dark mode and **One Light** in light mode, following Windows. OLED CGA is wu's own theme, in the [zed](zed) folder of this repo. It's pure black everywhere (editor, panels, tabs, status bar and Zed's terminal), so OLED pixels switch off, with the CGA colours of the Windows Terminal scheme that option 4 sets: bright white text, keywords in bright blue, strings in green, numbers in yellow, functions in cyan, types in magenta and comments in grey. Zed's terminal uses the exact CGA palette. The theme file is copied to `%APPDATA%\Zed\themes`, and `settings.json` gets `"theme": { "mode": "system", "light": "One Light", "dark": "OLED CGA" }`. Your other settings are kept, and the old file is saved as `settings.json.bak-<date>` first. Zed's settings are per account, so the theme is set for the account running wu. To change it later in Zed, press ctrl-k ctrl-t.

## 19. Install OLED Theme for Windows 11 (Windhawk)

Runs the [OLED Black Windows Theme](https://github.com/andrewpayne68/theme) installer (the same as `irm https://andrewpayne68.github.io/theme | iex`) inside wu's own PowerShell, like options 4, 5 and 12. It asks before changing anything, then turns on dark mode, turns off Windows transparency effects, removes TranslucentTB if it's installed, installs Windhawk (via winget) with six styling mods and their saved settings, and restarts Windows Explorer to apply the theme. The saved mods are for x64 Windows only. To remove the theme later, run `irm https://andrewpayne68.github.io/theme/uninstall | iex`.

## 20. Install DesktopInfo (all users / startup)

Installs [DesktopInfo](https://www.glenn.delahoy.com/desktopinfo/) 3.1.0 by Glenn Delahoy (freeware), with a ready-made `desktopinfo.ini`, into `C:\DesktopInfo`. It also puts a `DesktopInfo.lnk` shortcut in the all-users Startup folder (`shell:common startup`), so DesktopInfo starts for everyone who signs in.

- **Where the files come from:** the [desktopinfo](desktopinfo) folder of this repo. The exe and its two DLLs are checked against fixed SHA256 hashes, and the exe must also carry Glenn Delahoy's valid signature.
- **ARM64:** the x64 build also runs on ARM64 Windows.
- **Finding a copy you already have:** wu looks in `C:\DesktopInfo` and also at any DesktopInfo that's running, wherever it was started from (for example an older `C:\DesktopInfo3010`). If one is running from another folder, wu offers [y/N] to install into `C:\DesktopInfo` instead; that closes the old one and replaces its startup shortcut, but leaves its folder alone. If you say no, the Windows name and width steps below work on the ini that the running copy uses (its `/ini=` if it was given one).
- **If it's already installed:** wu offers to reinstall it. The existing `desktopinfo.ini` is saved first as `desktopinfo.ini.bak-<date>`, and any other startup shortcut to DesktopInfo is removed so it doesn't start twice.
- **Wrong Windows name on Windows 11:** Windows 11 still reports itself as "Windows 10 Pro" in the registry (`ProductName`), so DesktopInfo shows Windows 10. On Windows 11, wu offers to fix this in the ini. It comments out the registry line and sets the right name, for example `set productname = Windows 11 Pro`. It does this check even if you don't reinstall.
- **Width on 4K screens:** DesktopInfo 3.1 scales its fonts on high-DPI screens but not its width, so text can be cut off. wu shows the current `width=` from the ini and the display scaling (with a suggested width), and asks for a new width. Each width you type is saved straight away and shows on the desktop within a few seconds, because DesktopInfo reloads the ini by itself. Keep trying widths until it looks right, then press Enter.
- **See it while you set it up:** wu starts DesktopInfo on your desktop before asking about the Windows name and the width, so you can see each change as you make it.

## 21. Install RustyRAR

Installs [RustyRAR](https://github.com/Sujalx77/Rustyrar), a free archive manager (opens zip, rar, 7z, tar, gz and zst; creates all of those except rar), from its [GitHub releases](https://github.com/Sujalx77/Rustyrar/releases/latest), because it isn't in winget.

- **If it's already installed:** wu shows the installed and latest versions and offers to update it, or to reinstall it if it's already up to date.
- **Who it's for:** only the account running wu. RustyRAR's installer is per account and puts it in `%LOCALAPPDATA%\Programs\RustyRAR`, with Start menu and desktop shortcuts and right-click menu entries. An update doesn't bring back a desktop shortcut you've deleted.
- **Checks:** the download must match the release's `SHA256SUMS.txt`. RustyRAR isn't code-signed, so antivirus may block it; if so, wu says so and doesn't try to get round it.
- **If RustyRAR is open:** wu asks before closing it, because its installer would force it closed even in the middle of an archive. It's opened again afterwards.
- **Visual C++ runtime:** RustyRAR needs Microsoft's Visual C++ runtime, which a new Windows doesn't have. If it's missing, wu offers to install it from Microsoft (signature checked).
- **Graphics:** RustyRAR draws its window with OpenGL, so it may not open on a server or VM that has only a basic display driver.
- **ARM64:** there's only an x64 version, so it needs Windows 11 on ARM64.
## r. Reboot

`r` sits next to `q` (Quit) below the numbered options. It asks **Are you sure? (y/N)**, then restarts Windows straight away with `Restart-Computer -Force`. Anything except `y` cancels. `-Force` restarts even when someone else is signed in or an app won't close, so anyone signed in is signed out and unsaved work is lost.

## Options

These skip the menu:

```powershell
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -ListOnly
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -Install Recommended,Drivers -AutoReboot
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -Winget
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -Winget -Install All
& ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -Store -Install All
```

| Option | Meaning |
|---|---|
| `-WindowsUpdate` | Go straight to Windows Update |
| `-Winget` | Go straight to winget app upgrades |
| `-Store` | Go straight to Microsoft Store app updates |
| `-ListOnly` | List only (Windows Update, or with `-Winget` / `-Store`). Doesn't need admin. |
| `-Install <sets>` | Install without prompting. Windows Update: `Recommended`, `Optional`, `Drivers`, `All`. With `-Winget` or `-Store`, any value updates all apps. |
| `-AutoReboot` | Restart after 15 s if a Windows update needs it |
| `-NoMicrosoftUpdate` | Windows Update only (skip Office and other Microsoft products) |

## How it's hosted

GitHub Pages serves `index.html`, which is an exact copy of `wu.ps1` (Pages serves `.ps1` files as downloads, which `irm` handles badly). After editing `wu.ps1`, copy it over `index.html` before committing:

```powershell
Copy-Item wu.ps1 index.html
```

Uses the built-in Windows Update Agent COM API, winget and the Microsoft Store update API. Works in Windows PowerShell 5.1 and PowerShell 7+.

## wu in action

![Windows Update CLI installing all four updates: a Defender definition update, the Malicious Software Removal Tool and two drivers, each with its own download progress bar, then the first one installing](in-action.png)

![The same run finished: all four updates installed with their install times, a summary listing each as Installed, and Done. No restart needed.](in-action-done.png)
