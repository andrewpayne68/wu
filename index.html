<#
    wu.ps1 - a no-nonsense update CLI for Windows Update, winget and the Microsoft Store

    Quick start (paste into an admin or normal PowerShell / Terminal):
        irm https://andrewpayne68.github.io/wu | iex
    The WINDOWS CLI MENU then offers:
        1) Windows Update CLI   2) Winget Update CLI   3) Store Update CLI
        4) OhMyPosh Terminal Setup and Theme   5) Chris Titus Windows Utility
        6) Repair Windows   7) Clean Up Disk Space   8) Update History
        9) System Information   10) Install Store and Winget (LTSC/Server)   11) Apply Windows Tweaks
        12) VMware Tools Installer & Updater   13) Enable SSH to this Computer
        14) Enable RDP Connections to this Computer   15) Debloat Microsoft Edge
        16) Terminal (Admin) Shortcut   17) Install PDFcraft (all users / update check off)
        18) Install Zed Editor with OLED Theme   19) Install OLED Theme for Windows 11 (Windhawk)
        20) Install DesktopInfo (all users / startup)   21) Install RustyRAR
        r) Reboot   q) Quit

    With options (skip the menu):
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -ListOnly
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -Install Recommended -AutoReboot
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -Winget
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -Winget -Install All
        & ([scriptblock]::Create((irm https://andrewpayne68.github.io/wu))) -Store -Install All

    Options:
        -WindowsUpdate            Go straight to Windows Update.
        -Winget                   Go straight to winget app upgrades.
        -Store                    Go straight to Microsoft Store app updates.
        -ListOnly                 Just list available updates, install nothing.
        -Install <set[,set]>      Non-interactive. Windows Update: Recommended, Optional, Drivers or All.
                                  With -Winget or -Store, any value updates all apps.
        -AutoReboot               Reboot automatically if an update needs it.
        -NoMicrosoftUpdate        Only use Windows Update (skip Office / other MS products).

    Works with Windows PowerShell 5.1 and PowerShell 7+. Uses the built-in
    Windows Update Agent COM API and winget - nothing extra is installed.
#>

function Invoke-WUCli {
    [CmdletBinding()]
    param(
        [switch]$ListOnly,
        # Recommended, Optional, Drivers or All. Checked below rather than with ValidateSet,
        # because the elevated relaunch passes "Recommended,Drivers" as a single string.
        [string[]]$Install,
        [switch]$AutoReboot,
        [switch]$NoMicrosoftUpdate,
        [switch]$WindowsUpdate,
        [switch]$Winget,
        [switch]$Store
    )

    $ErrorActionPreference = 'Stop'
    if ($Install -and -not $Winget -and -not $Store) {
        $Install = @($Install -split ',' | ForEach-Object { $_.Trim() } | Where-Object { $_ })
        $validSets = 'Recommended', 'Optional', 'Drivers', 'All'
        foreach ($set in $Install) {
            if ($set -notin $validSets) {
                Write-Host "Unknown -Install value '$set'. Use: $($validSets -join ', ')" -ForegroundColor Red
                return
            }
        }
    }
    $FULL  = [string][char]0x2588
    $LIGHT = [string][char]0x2591
    $spin  = '|', '/', '-', '\'

    # ------------------------------------------------------------ helpers
    function Write-Line([string]$Text = '', [ConsoleColor]$Color = 'Gray', [switch]$NoNewline) {
        Write-Host $Text -ForegroundColor $Color -NoNewline:$NoNewline
    }

    function Get-ConsoleWidth {
        try { [Math]::Max(60, $Host.UI.RawUI.WindowSize.Width) } catch { 100 }
    }

    function Format-Size([double]$Bytes) {
        if ($Bytes -le 0) { return '-' }
        $units = 'B', 'KB', 'MB', 'GB'
        $i = 0
        while ($Bytes -ge 1024 -and $i -lt $units.Count - 1) { $Bytes /= 1024; $i++ }
        if ($i -eq 0) { return '{0:N0} {1}' -f $Bytes, $units[$i] }
        '{0:N1} {1}' -f $Bytes, $units[$i]
    }

    function Format-Elapsed([TimeSpan]$t) {
        if ($t.TotalHours -ge 1) { return $t.ToString('h\:mm\:ss') }
        $t.ToString('mm\:ss')
    }

    function Limit-Text([string]$s, [int]$max) {
        if ($s.Length -le $max) { return $s }
        $s.Substring(0, [Math]::Max(1, $max - 3)) + '...'
    }

    function Write-Status([string]$Text, [ConsoleColor]$Color = 'Cyan') {
        # Rewrites the current console line in place.
        $w = (Get-ConsoleWidth) - 1
        $Text = Limit-Text $Text $w
        Write-Host ("`r" + $Text.PadRight($w)) -NoNewline -ForegroundColor $Color
    }

    function Get-Bar([double]$Pct, [int]$Width = 28) {
        $Pct = [Math]::Min([double]100, [Math]::Max([double]0, $Pct))
        $n = [int][Math]::Round($Pct / 100 * $Width)
        ($FULL * $n) + ($LIGHT * ($Width - $n))
    }

    $hrText = @{
        '80240022' = 'all updates in the operation failed'
        '8024200D' = 'update needs more data - retry'
        '80070005' = 'access denied - run as administrator'
        '80240016' = 'another install is already in progress'
        '8024402C' = 'cannot reach the update server'
        '80244022' = 'update server is busy (HTTP 503)'
        '800F0922' = 'servicing failed (often low System Reserved space or VPN)'
        '80073712' = 'component store is damaged - try DISM /RestoreHealth'
        '80070643' = 'installation failed (fatal MSI/installer error)'
        '8024A105' = 'Windows Update needs a restart first'
        '80240438' = 'no route to the update service'
        '80240034' = 'download failed'
    }
    function Format-HResult([int]$hr) {
        $hex = '{0:X8}' -f $hr
        if ($hrText.ContainsKey($hex)) { "0x$hex ($($hrText[$hex]))" } else { "0x$hex" }
    }

    # ------------------------------------------------------------ elevation
    $isAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
        [Security.Principal.WindowsBuiltInRole]::Administrator)

    if (-not $isAdmin -and -not $ListOnly) {
        Write-Line 'Administrator rights are needed to install updates - relaunching elevated...' Yellow
        $tmp = Join-Path $env:TEMP 'wu-cli.ps1'
        $self = "function Invoke-WUCli {`n$(${function:Invoke-WUCli})`n}`nInvoke-WUCli @args`n"
        Set-Content -Path $tmp -Value $self -Encoding UTF8
        # No -NoProfile: the tab stays open afterwards (-NoExit), so load your profile
        # (Oh My Posh prompt, aliases) like any other Terminal tab.
        $argList = @('-ExecutionPolicy', 'Bypass', '-NoExit', '-File', "`"$tmp`"")
        if ($Install)           { $argList += '-Install'; $argList += ($Install -join ',') }
        if ($AutoReboot)        { $argList += '-AutoReboot' }
        if ($NoMicrosoftUpdate) { $argList += '-NoMicrosoftUpdate' }
        if ($WindowsUpdate)     { $argList += '-WindowsUpdate' }
        if ($Winget)            { $argList += '-Winget' }
        if ($Store)             { $argList += '-Store' }
        # Relaunch with the same PowerShell that's running now (pwsh 7 or Windows PowerShell 5.1).
        $exe = (Get-Process -Id $PID).Path
        if ($exe -like '*\Program Files\WindowsApps\*') {
            # Store-installed PowerShell: launch through its app alias rather than the package folder.
            $alias = Get-Command (Split-Path $exe -Leaf) -ErrorAction SilentlyContinue
            if ($alias) { $exe = $alias.Source }
        }
        $wt  =Get-Command wt.exe -ErrorAction SilentlyContinue
        $cancelled = $false
        $launched  = $false
        if ($wt) {
            # Open an elevated Windows Terminal tab running this script. No -p profile is given,
            # so it uses your default profile's look; the command line below sets the shell.
            $wtArgs = @('new-tab', '--title', '"Windows CLI"', "`"$exe`"") + $argList
            try {
                Start-Process -FilePath $wt.Source -Verb RunAs -ArgumentList $wtArgs | Out-Null
                $launched = $true
            } catch {
                # 1223 = the user said No at the UAC prompt; don't ask a second time.
                if ($_.Exception.InnerException.NativeErrorCode -eq 1223 -or $_.Exception.NativeErrorCode -eq 1223) { $cancelled = $true }
            }
        }
        if (-not $launched -and -not $cancelled) {
            # No Windows Terminal (or it failed to start): fall back to a plain console window.
            try {
                Start-Process -FilePath $exe -Verb RunAs -ArgumentList $argList | Out-Null
                $launched = $true
            } catch { $cancelled = $true }
        }
        if ($launched) {
            Write-Line 'Continuing in the new administrator window.' Green
        } else {
            Write-Line 'Elevation was cancelled. Run PowerShell as administrator, or use -ListOnly.' Red
        }
        return
    }

    # ================================================================ WINDOWS UPDATE
    # (body not re-indented: the C# here-string below must stay at column 0)
    function Invoke-WindowsUpdatePart {

    # ------------------------------------------------------------ COM callbacks
    # WUA's async Begin* methods require callback objects; these do nothing
    # because progress is polled from the job objects instead.
    if (-not ('WuCli.NoopCallback' -as [type])) {
        Add-Type -TypeDefinition @'
using System;
using System.Runtime.InteropServices;
namespace WuCli {
    [ComImport, Guid("88AEE058-D4B0-4725-A2F1-814A67AE964C"), InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    public interface ISearchCompletedCallback { void Invoke([MarshalAs(UnmanagedType.IDispatch)] object job, [MarshalAs(UnmanagedType.IDispatch)] object args); }
    [ComImport, Guid("8C3F1CDD-6173-4591-AEBD-A56A53CA77C1"), InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    public interface IDownloadProgressChangedCallback { void Invoke([MarshalAs(UnmanagedType.IDispatch)] object job, [MarshalAs(UnmanagedType.IDispatch)] object args); }
    [ComImport, Guid("77254866-9F5B-4C8E-B9E2-C77A8530D64B"), InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    public interface IDownloadCompletedCallback { void Invoke([MarshalAs(UnmanagedType.IDispatch)] object job, [MarshalAs(UnmanagedType.IDispatch)] object args); }
    [ComImport, Guid("E01402D5-F8DA-43BA-A012-38894BD048F1"), InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    public interface IInstallationProgressChangedCallback { void Invoke([MarshalAs(UnmanagedType.IDispatch)] object job, [MarshalAs(UnmanagedType.IDispatch)] object args); }
    [ComImport, Guid("45F4F6F3-D602-4F98-9A8A-3EFA152AD2D3"), InterfaceType(ComInterfaceType.InterfaceIsIUnknown)]
    public interface IInstallationCompletedCallback { void Invoke([MarshalAs(UnmanagedType.IDispatch)] object job, [MarshalAs(UnmanagedType.IDispatch)] object args); }

    [ComVisible(true), ClassInterface(ClassInterfaceType.None)]
    public class NoopCallback : ISearchCompletedCallback, IDownloadProgressChangedCallback, IDownloadCompletedCallback,
                                IInstallationProgressChangedCallback, IInstallationCompletedCallback {
        public void Invoke(object job, object args) { }
    }
}
'@
    }
    $cb = New-Object WuCli.NoopCallback

    Write-Line '  WINDOWS UPDATE' White
    Write-Line

    # ------------------------------------------------------------ search
    $session  = New-Object -ComObject Microsoft.Update.Session
    $session.ClientApplicationID = 'wu-cli'
    $searcher = $session.CreateUpdateSearcher()

    $source = 'Windows Update'
    if (-not $NoMicrosoftUpdate) {
        $muId = '7971f918-a847-4430-9279-4a52d1efe18d'
        $sm = New-Object -ComObject Microsoft.Update.ServiceManager
        $mu = $sm.Services | Where-Object { $_.ServiceID -eq $muId }
        if ($mu) {
            $searcher.ServerSelection = 3   # ssOthers
            $searcher.ServiceID = $muId
            $source = 'Microsoft Update'
        }
    }

    $criteria = 'IsInstalled=0 and IsHidden=0'
    $sw = [Diagnostics.Stopwatch]::StartNew()
    $result = $null
    try {
        $job = $searcher.BeginSearch($criteria, $cb, $null)
        $i = 0
        try {
            while (-not $job.IsCompleted) {
                Write-Status ("  {0} Checking {1} for updates...  {2}" -f $spin[$i++ % 4], $source, (Format-Elapsed $sw.Elapsed))
                Start-Sleep -Milliseconds 150
            }
            $result = $searcher.EndSearch($job)
        } finally {
            if (-not $job.IsCompleted) { $job.RequestAbort() }
        }
    } catch [System.Management.Automation.PipelineStoppedException] {
        throw
    } catch {
        if ($null -eq $result) {
            # Fallback: synchronous search (no spinner) if async is unavailable.
            Write-Status ("  Checking {0} for updates..." -f $source)
            try { $result = $searcher.Search($criteria) }
            catch { Write-Line; Write-Line ("  Search failed: {0}" -f $_.Exception.Message) Red; return }
        }
    }
    Write-Status ("  Checked {0} in {1}" -f $source, (Format-Elapsed $sw.Elapsed)) DarkGray
    Write-Line

    # ------------------------------------------------------------ classify
    $list = New-Object System.Collections.Generic.List[object]
    foreach ($u in $result.Updates) {
        $class = ($u.Categories | Where-Object { $_.Type -eq 'UpdateClassification' } | Select-Object -First 1).Name
        if ($u.Type -eq 2) {
            $group = 'Drivers'; $label = 'Driver'
        } elseif ($u.BrowseOnly) {
            $group = 'Optional'; $label = if ($class) { $class } else { 'Optional' }
        } else {
            $group = 'Recommended'; $label = if ($class) { $class } else { 'Update' }
        }
        if ($u.MsrcSeverity) { $label = "$label ($($u.MsrcSeverity))" }
        $kb = if ($u.KBArticleIDs.Count -gt 0) { 'KB' + $u.KBArticleIDs.Item(0) } else { '' }
        $list.Add([pscustomobject]@{
            Group  = $group
            Label  = $label
            KB     = $kb
            Title  = $u.Title
            # Defender definitions report the full engine package as max size; the real delta is tiny.
            Size   = if ($class -eq 'Definition Updates') { [double]$u.MinDownloadSize } else { [double]$u.MaxDownloadSize }
            Reboot = ($u.InstallationBehavior.RebootBehavior -ne 0)
            Update = $u
        })
    }
    $order = @{ Recommended = 0; Optional = 1; Drivers = 2 }
    $items = @($list | Sort-Object { $order[$_.Group] }, Title)
    for ($n = 0; $n -lt $items.Count; $n++) { $items[$n] | Add-Member -NotePropertyName Index -NotePropertyValue ($n + 1) }

    if ($items.Count -eq 0) {
        Write-Line
        Write-Line '  You''re up to date. No updates available.' Green
        Write-Line
        return
    }

    # ------------------------------------------------------------ list
    function Show-List {
        $w = Get-ConsoleWidth
        $titleW = [Math]::Max(20, $w - 56)
        foreach ($g in 'Recommended', 'Optional', 'Drivers') {
            $rows = @($items | Where-Object Group -eq $g)
            if (-not $rows) { continue }
            $total = ($rows | Measure-Object Size -Sum).Sum
            $color = @{ Recommended = 'Green'; Optional = 'Yellow'; Drivers = 'Magenta' }[$g]
            Write-Line
            Write-Line ("  {0} ({1})  {2}" -f $g.ToUpper(), $rows.Count, (Format-Size $total)) $color
            Write-Line ('  ' + ('-' * ($w - 4))) DarkGray
            foreach ($r in $rows) {
                Write-Line ('  {0,3}  ' -f $r.Index) White -NoNewline
                Write-Line ('{0,-26}' -f (Limit-Text $r.Label 26)) DarkCyan -NoNewline
                Write-Line ('{0,-10}' -f $r.KB) Gray -NoNewline
                $sz = if ($r.Size -gt 0) { Format-Size $r.Size } else { 'small' }
                Write-Line ('{0,9}  ' -f $sz) DarkGray -NoNewline
                $t = Limit-Text $r.Title $titleW
                if ($r.Reboot) { $t = Limit-Text $r.Title ($titleW - 3); Write-Line $t -NoNewline; Write-Line ' *R' DarkYellow }
                else { Write-Line $t }
            }
        }
        Write-Line
        Write-Line '  *R = may require a restart' DarkGray
    }
    Show-List

    if ($ListOnly) { Write-Line; return }

    # ------------------------------------------------------------ selection
    function Resolve-Selection([string]$text) {
        $sel = New-Object System.Collections.Generic.HashSet[int]
        foreach ($tok in ($text -split '[,\s]+' | Where-Object { $_ })) {
            switch -Regex ($tok.ToLower()) {
                '^(a|all)$'     { $items | ForEach-Object { [void]$sel.Add($_.Index) }; continue }
                '^(r|rec)$'     { $items | Where-Object Group -eq 'Recommended' | ForEach-Object { [void]$sel.Add($_.Index) }; continue }
                '^(o|opt)$'     { $items | Where-Object Group -eq 'Optional'    | ForEach-Object { [void]$sel.Add($_.Index) }; continue }
                '^(d|drv)$'     { $items | Where-Object Group -eq 'Drivers'     | ForEach-Object { [void]$sel.Add($_.Index) }; continue }
                '^(\d+)-(\d+)$' { [int]$matches[1]..[int]$matches[2] | ForEach-Object { [void]$sel.Add($_) }; continue }
                '^\d+$'         { [void]$sel.Add([int]$tok); continue }
                default         { throw "Didn't understand '$tok'" }
            }
        }
        @($sel | Where-Object { $_ -ge 1 -and $_ -le $items.Count } | Sort-Object | ForEach-Object { $items[$_ - 1] })
    }

    $selected = @()
    if ($Install) {
        $map = @{ Recommended = 'r'; Optional = 'o'; Drivers = 'd'; All = 'a' }
        $selected = @(Resolve-Selection (($Install | ForEach-Object { $map[$_] }) -join ' '))
    } else {
        $hasRec = [bool]($items | Where-Object Group -eq 'Recommended')
        while ($true) {
            Write-Line
            Write-Line '  Choose updates:  ' White -NoNewline
            Write-Line 'r' Green -NoNewline; Write-Line '=recommended  ' -NoNewline
            Write-Line 'o' Yellow -NoNewline; Write-Line '=optional  ' -NoNewline
            Write-Line 'd' Magenta -NoNewline; Write-Line '=drivers  ' -NoNewline
            Write-Line 'a' White -NoNewline; Write-Line '=all  ' -NoNewline
            Write-Line '1,3,5-7' White -NoNewline; Write-Line '=numbers'
            Write-Line '                   h 1,3=hide   l=list again   q=quit' DarkGray
            $default = if ($hasRec) { 'r' } else { 'q' }
            $answer = Read-Host "  Selection [$default]"
            if ([string]::IsNullOrWhiteSpace($answer)) { $answer = $default }
            $answer = $answer.Trim()
            if ($answer -match '^(q|quit|exit)$') { Write-Line '  Nothing installed.' DarkGray; return }
            if ($answer -match '^(l|list)$') { Show-List; continue }
            if ($answer -match '^h(ide)?\s+(.+)$') {
                try {
                    foreach ($h in (Resolve-Selection $matches[2])) {
                        $h.Update.IsHidden = $true
                        Write-Line ("  Hidden: {0}" -f $h.Title) DarkGray
                    }
                } catch { Write-Line "  $($_.Exception.Message)" Red }
                continue
            }
            try { $selected = @(Resolve-Selection $answer) } catch { Write-Line "  $($_.Exception.Message)" Red; continue }
            if ($selected.Count -eq 0) { Write-Line '  Nothing selected.' Yellow; continue }
            $hidden = @($selected | Where-Object { $_.Update.IsHidden })
            $selected = @($selected | Where-Object { -not $_.Update.IsHidden })
            if ($hidden) { Write-Line ("  Skipping {0} hidden update(s)." -f $hidden.Count) DarkGray }
            break
        }
    }
    if ($selected.Count -eq 0) { Write-Line '  Nothing to install.' Yellow; return }

    $totalSize = ($selected | Measure-Object Size -Sum).Sum
    Write-Line
    if ($totalSize -gt 0) {
        Write-Line ("  Installing {0} update(s), up to {1} to download." -f $selected.Count, (Format-Size $totalSize)) White
    } else {
        Write-Line ("  Installing {0} update(s)." -f $selected.Count) White
    }
    Write-Line '  Ctrl+C aborts the current step.' DarkGray
    Write-Line
    New-WuRestorePoint 'wu: before Windows Update' 0 -NoPrompt:([bool]$Install)

    foreach ($s in $selected) {
        if (-not $s.Update.EulaAccepted) { $s.Update.AcceptEula() }
    }

    # ------------------------------------------------------------ download
    $count = $selected.Count
    $results = @{}
    Write-Line
    Write-Line '  DOWNLOAD' Cyan
    $k = 0
    foreach ($s in $selected) {
        $k++
        $head = "  [{0}/{1}] {2}" -f $k, $count, $s.Title
        Write-Line (Limit-Text $head ((Get-ConsoleWidth) - 1)) White
        if ($s.Update.IsDownloaded) {
            Write-Status ("        {0} 100%  already downloaded" -f (Get-Bar 100)) DarkGray; Write-Line
            continue
        }
        $coll = New-Object -ComObject Microsoft.Update.UpdateColl
        [void]$coll.Add($s.Update)
        $dl = $session.CreateUpdateDownloader()
        $dl.Updates = $coll
        try { $dl.Priority = 3 } catch {}
        $sw = [Diagnostics.Stopwatch]::StartNew()
        $lastBytes = 0; $lastT = 0.0; $rate = 0.0
        try {
            $job = $dl.BeginDownload($cb, $cb, $null)
            try {
                $i = 0
                while (-not $job.IsCompleted) {
                    $p = $job.GetProgress()
                    $done = [double]$p.TotalBytesDownloaded
                    $tot  = [double]$p.TotalBytesToDownload
                    $t = $sw.Elapsed.TotalSeconds
                    if ($t - $lastT -ge 1) {
                        $inst = ($done - $lastBytes) / ($t - $lastT)
                        $rate = if ($rate -eq 0) { $inst } else { 0.6 * $rate + 0.4 * $inst }
                        $lastBytes = $done; $lastT = $t
                    }
                    $phase = switch ($p.CurrentUpdateDownloadPhase) { 1 { 'starting' } 3 { 'verifying' } default { '' } }
                    $detail = if ($tot -gt 0) { '{0} / {1}' -f (Format-Size $done), (Format-Size $tot) } else { 'waiting for server' }
                    if ($rate -gt 0 -and $phase -eq '') { $detail += '  {0}/s' -f (Format-Size $rate) }
                    if ($phase) { $detail += "  $phase" }
                    Write-Status ("      {0} {1} {2,3}%  {3}  {4}" -f $spin[$i++ % 4], (Get-Bar $p.PercentComplete), $p.PercentComplete, $detail, (Format-Elapsed $sw.Elapsed))
                    Start-Sleep -Milliseconds 250
                }
                $r = $dl.EndDownload($job)
            } finally {
                if (-not $job.IsCompleted) { $job.RequestAbort(); Write-Line; Write-Line '  Download aborted.' Yellow }
            }
            $ur = $r.GetUpdateResult(0)
            if ($ur.ResultCode -in 2, 3) {
                $sizeNote = if ($s.Size -gt 0) { (Format-Size $s.Size) + '  ' } else { '' }
                Write-Status ("        {0} 100%  {1}downloaded in {2}" -f (Get-Bar 100), $sizeNote, (Format-Elapsed $sw.Elapsed)) Green
            } else {
                Write-Status ("        download FAILED  {0}" -f (Format-HResult $ur.HResult)) Red
                $results[$s.Index] = 'Download failed: ' + (Format-HResult $ur.HResult)
            }
        } catch [System.Management.Automation.PipelineStoppedException] {
            throw
        } catch {
            Write-Status ("        download FAILED  {0}" -f $_.Exception.Message) Red
            $results[$s.Index] = 'Download failed: ' + $_.Exception.Message
        }
        Write-Line
    }

    # ------------------------------------------------------------ install
    $toInstall = @($selected | Where-Object { -not $results.ContainsKey($_.Index) })
    $rebootNeeded = $false

    # Quick local (offline) lookups, used to see whether Windows Update's own background
    # service has installed - or superseded - an update while we were working.
    $checker = $session.CreateUpdateSearcher()
    $checker.Online = $false
    function Get-UpdateState($u) {
        try {
            $id = $u.Identity.UpdateID
            if ($checker.Search("UpdateID='$id' and IsInstalled=1").Updates.Count -gt 0) { return 'Installed' }
            if ($checker.Search("UpdateID='$id' and IsInstalled=0").Updates.Count -gt 0) { return 'Pending' }
            return 'Gone'
        } catch { return 'Unknown' }
    }

    # Waits while Windows Update is installing in the background.
    #  - Installer.IsBusy: a Windows Update install is running. Always wait for this.
    #  - TiWorker busy on the CPU: Windows is servicing components (often a background
    #    update finishing). TiWorker also lingers idle for a while, so only CPU use counts.
    #    Waited on for up to $SoftLimit seconds; Enter skips the wait.
    function Get-TiWorkerCpu {
        $t = 0.0
        foreach ($p in @(Get-Process TiWorker -ErrorAction SilentlyContinue)) { try { $t += $p.TotalProcessorTime.TotalSeconds } catch {} }
        $t
    }
    function Wait-WUIdle([int]$SoftLimit = 120) {
        $probe = New-Object -ComObject Microsoft.Update.Installer
        $sw = [Diagnostics.Stopwatch]::StartNew()
        $i = 0; $waited = $false
        $cpu0 = Get-TiWorkerCpu; Start-Sleep -Milliseconds 1000
        while ($true) {
            $busy = $false; try { $busy = $probe.IsBusy } catch {}
            $cpu1 = Get-TiWorkerCpu
            $servicing = ($cpu1 - $cpu0) -gt 0.05   # more than ~5% of a core over the last second or so
            $cpu0 = $cpu1
            if (-not $busy -and -not $servicing) { break }
            if (-not $busy -and $sw.Elapsed.TotalSeconds -ge $SoftLimit) { break }
            try {
                if ([Console]::KeyAvailable -and [Console]::ReadKey($true).Key -eq 'Enter' -and -not $busy) { break }
            } catch {}
            $waited = $true
            $why = if ($busy) { 'Windows Update is installing updates in the background' } else { 'Windows is finishing background servicing - Enter skips' }
            Write-Status ("      {0} waiting: {1}  {2}" -f $spin[$i++ % 4], $why, (Format-Elapsed $sw.Elapsed)) Yellow
            Start-Sleep -Milliseconds 1000
        }
        if ($waited) { Write-Status '' }
    }

    function Invoke-OneInstall($s) {
        $coll = New-Object -ComObject Microsoft.Update.UpdateColl
        [void]$coll.Add($s.Update)
        $inst = $session.CreateUpdateInstaller()
        $inst.Updates = $coll
        $sw = [Diagnostics.Stopwatch]::StartNew()
        $job = $inst.BeginInstall($cb, $cb, $null)
        try {
            $i = 0
            while (-not $job.IsCompleted) {
                $pct = $job.GetProgress().CurrentUpdatePercentComplete
                Write-Status ("      {0} {1} {2,3}%  installing  {3}" -f $spin[$i++ % 4], (Get-Bar $pct), $pct, (Format-Elapsed $sw.Elapsed))
                Start-Sleep -Milliseconds 250
            }
            $r = $inst.EndInstall($job)
        } finally {
            if (-not $job.IsCompleted) { $job.RequestAbort(); Write-Line; Write-Line '  Install abort requested.' Yellow }
        }
        $ur = $r.GetUpdateResult(0)
        # The per-update code is often 0 when the whole request was refused; fall back to the overall one.
        $hr = if ($ur.HResult -ne 0) { $ur.HResult } else { $r.HResult }
        [pscustomobject]@{ Code = $ur.ResultCode; HResult = $hr; Reboot = $ur.RebootRequired; Elapsed = $sw.Elapsed }
    }

    $codeName = @{ 0 = 'not started'; 1 = 'still in progress'; 4 = 'failed'; 5 = 'aborted' }

    if ($toInstall.Count -gt 0) {
        Write-Line
        Write-Line '  INSTALL' Cyan

        $probe = $session.CreateUpdateInstaller()
        if ($probe.RebootRequiredBeforeInstallation) {
            Write-Line '  Windows needs a restart before it can install more updates.' Yellow
            Write-Line '  Restart, then run wu again (downloads are kept).' Yellow
            foreach ($s in $toInstall) { $results[$s.Index] = 'Not installed: restart Windows first' }
            $toInstall = @()
            $rebootNeeded = $true
        }

        $k = 0
        foreach ($s in $toInstall) {
            $k++
            $head = "  [{0}/{1}] {2}" -f $k, $toInstall.Count, $s.Title
            Write-Line (Limit-Text $head ((Get-ConsoleWidth) - 1)) White
            try {
                $attempt = 0
                while ($true) {
                    $attempt++
                    # Windows Update may have installed it in the background while we downloaded.
                    $state = Get-UpdateState $s.Update
                    if ($state -eq 'Installed') {
                        Write-Status ("        {0} 100%  already installed by Windows Update" -f (Get-Bar 100)) Green
                        $results[$s.Index] = 'Installed (by Windows Update)'
                        break
                    }
                    if ($state -eq 'Gone') {
                        Write-Status '        no longer needed (replaced by a newer update)' DarkGray
                        $results[$s.Index] = 'Skipped: replaced by newer update'
                        break
                    }

                    Wait-WUIdle
                    $res = Invoke-OneInstall $s

                    if ($res.Code -eq 2) {
                        if ($res.Reboot) { $rebootNeeded = $true }
                        $msg = if ($res.Reboot) { 'installed - restart required' } else { 'installed' }
                        Write-Status ("        {0} 100%  {1}  ({2})" -f (Get-Bar 100), $msg, (Format-Elapsed $res.Elapsed)) Green
                        $results[$s.Index] = if ($res.Reboot) { 'Installed (restart required)' } else { 'Installed' }
                        break
                    }
                    if ($res.Code -eq 3) {
                        if ($res.Reboot) { $rebootNeeded = $true }
                        Write-Status ("        installed with errors  {0}" -f (Format-HResult $res.HResult)) Yellow
                        $results[$s.Index] = 'Installed with errors: ' + (Format-HResult $res.HResult)
                        break
                    }

                    # Failed / aborted / not started. If Windows Update was busy with this same
                    # update in the background, it is either done now or will be shortly.
                    $state = Get-UpdateState $s.Update
                    if ($state -eq 'Installed') {
                        Write-Status ("        {0} 100%  installed by Windows Update in the background" -f (Get-Bar 100)) Green
                        $results[$s.Index] = 'Installed (by Windows Update)'
                        break
                    }
                    if ($attempt -lt 2) {
                        Write-Status ("        Windows refused the install ({0}) - waiting for background updates, then retrying..." -f $codeName[[int]$res.Code]) Yellow
                        Write-Line
                        Start-Sleep 5
                        continue
                    }
                    $why = Format-HResult $res.HResult
                    if ($res.HResult -eq 0) { $why = "no error code given - Windows Update may still be busy; try again in a few minutes" }
                    Write-Status ("        install {0}  {1}" -f $codeName[[int]$res.Code].ToUpper(), $why) Red
                    $results[$s.Index] = 'Install failed: ' + (Format-HResult $res.HResult)
                    break
                }
            } catch [System.Management.Automation.PipelineStoppedException] {
                throw
            } catch {
                Write-Status ("        install FAILED  {0}" -f $_.Exception.Message) Red
                $results[$s.Index] = 'Install failed: ' + $_.Exception.Message
            }
            Write-Line
        }
    }

    # ------------------------------------------------------------ summary
    Write-Line
    Write-Line '  SUMMARY' Cyan
    foreach ($s in $selected) {
        $st = $results[$s.Index]
        $c = if ($st -like 'Installed*errors*') { 'Yellow' } elseif ($st -like 'Installed*') { 'Green' } elseif ($st -like 'Skipped*') { 'DarkGray' } else { 'Red' }
        Write-Line ('  {0,-34}' -f (Limit-Text $st 34)) $c -NoNewline
        Write-Line (Limit-Text $s.Title ((Get-ConsoleWidth) - 38))
    }

    try { if ((New-Object -ComObject Microsoft.Update.SystemInfo).RebootRequired) { $rebootNeeded = $true } } catch {}
    Write-Line
    if ($rebootNeeded) {
        Write-Line '  A restart is required to finish installing updates.' Yellow
        if ($AutoReboot) {
            Write-Line '  Restarting in 15 seconds (Ctrl+C to cancel)...' Yellow
            Start-Sleep 15
            Restart-Computer -Force
        } elseif (-not $Install) {
            $a = Read-Host '  Restart now? [y/N]'
            if ($a -match '^(y|yes)$') { Restart-Computer -Force }
        }
    } else {
        Write-Line '  Done. No restart needed.' Green
    }
    Write-Line
    }   # end Invoke-WindowsUpdatePart

    # ================================================================ WINGET
    # winget exit codes, shared by option 2 (upgrades) and option 17 (install PDFcraft).
    $wgText = @{
        '8A15002B' = 'no applicable upgrade for this system'
        '8A150049' = 'the app''s own installer failed'
        '8A150006' = 'the app''s own installer reported an error'
        '8A15007D' = 'installed for one account only, so it can''t be updated as administrator'
        '8A150014' = 'package not found'
        '8A150101' = 'the app is in use - close it and retry'
        '8A150109' = 'restart needed to finish'
        '8A150010' = 'no installer for this PC''s architecture (e.g. ARM64) - update this app another way'
    }
    function Format-WingetCode([int]$code) {
        $hex = '{0:X8}' -f $code
        if ($wgText.ContainsKey($hex)) { "0x$hex ($($wgText[$hex]))" } else { "0x$hex" }
    }

    # ArtCraft Launcher can't be upgraded by winget: its MSI is per-user but registers under HKLM, so
    # winget takes it for an all-users install, and its only package is "scope: user" (0x8A15002B, no
    # applicable upgrade). This does what the launcher's own updater does: runs the MSI from its GitHub
    # releases for this account, checked against SHA256SUMS.txt. Returns the text for option 2's summary.
    function Update-ArtCraftLauncher {
        $repo = 'https://api.github.com/repos/storytold/craft-launcher/releases/latest'
        Write-Line '        From its GitHub releases, because winget can''t match this app''s installer' DarkGray
        $getVersion = {
            $sid = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
            Get-ChildItem -LiteralPath "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Installer\UserData\$sid\Products" -ErrorAction SilentlyContinue |
                ForEach-Object { Get-ItemProperty -LiteralPath "$($_.PSPath)\InstallProperties" -ErrorAction SilentlyContinue } |
                Where-Object { $_.DisplayName -eq 'ArtCraft Launcher' } |
                ForEach-Object { try { [version]$_.DisplayVersion } catch { } } | Sort-Object -Descending | Select-Object -First 1
        }
        $fail = { param($why) Write-Line ("        upgrade FAILED  {0}" -f $why) Red; "Failed: $why" }
        $have = & $getVersion
        # A per-user MSI would go to whichever account wu was elevated with, so only update that account's copy.
        if (-not $have) { return (& $fail 'not installed for the account running wu') }
        # Known fault in its MSI (craft-launcher issue 584): upgrading deletes this folder if it's a link.
        $programs = Get-Item -LiteralPath (Join-Path $env:LOCALAPPDATA 'Programs') -Force -ErrorAction SilentlyContinue
        if ($programs -and ($programs.Attributes -band [IO.FileAttributes]::ReparsePoint)) {
            return (& $fail 'AppData\Local\Programs is a link, which its installer would delete')
        }
        $msi = $null
        try {
            $rel = Invoke-RestMethod -UseBasicParsing $repo -ErrorAction Stop
            $latestText = ([string]$rel.tag_name).TrimStart('v')
            if ($have -ge [version]$latestText) { Write-Line "        already up to date ($have)" Green; return 'Upgraded (already up to date)' }
            $cpu = if ($env:PROCESSOR_ARCHITEW6432) { $env:PROCESSOR_ARCHITEW6432 } else { $env:PROCESSOR_ARCHITECTURE }
            $msiName = 'artcraft-launcher-{0}-windows-{1}.msi' -f $latestText, $(if ($cpu -eq 'ARM64') { 'arm64' } else { 'x64' })
            $msiAsset = $rel.assets | Where-Object name -eq $msiName
            $sumAsset = $rel.assets | Where-Object name -eq 'SHA256SUMS.txt'
            if (-not $msiAsset -or -not $sumAsset) { throw "the release has no $msiName or no SHA256SUMS.txt" }

            # It sits in the system tray, so it's usually running. Ask before closing it.
            $me = [Diagnostics.Process]::GetCurrentProcess().SessionId
            $open = @(Get-Process -Name 'artcraft-launcher' -ErrorAction SilentlyContinue | Where-Object SessionId -eq $me)
            $exe = $open | ForEach-Object { $_.Path } | Where-Object { $_ } | Select-Object -First 1
            if ($open.Count) {
                # No questions in an unattended run: it's nearly always in the tray, and it's reopened below.
                $a = if ($Install) { Write-Line '        It''s open, so it''ll be closed for the update, then opened again' DarkGray; 'y' }
                     else { Read-Host '        ArtCraft Launcher is open (it may be in the system tray). Close it and update? [Y/n]' }
                if ("$a".Trim() -match '^n') { Write-Line '        skipped' Yellow; return 'Skipped: the launcher is open' }
            }

            $msi = Join-Path $env:TEMP $msiName
            Save-DownloadFile $msiAsset.browser_download_url $msi
            $wc = New-Object Net.WebClient; $wc.Headers['User-Agent'] = 'wu'
            try { $sums = $wc.DownloadString($sumAsset.browser_download_url) } finally { $wc.Dispose() }
            $want = $sums -split "`r?`n" | Where-Object { $_ -match "^\s*([0-9a-fA-F]{64})\s+\*?(\S*/)?$([regex]::Escape($msiName))\s*$" } | ForEach-Object { $Matches[1] } | Select-Object -First 1
            if (-not $want) { throw "SHA256SUMS.txt has no entry for $msiName" }
            if ((Get-FileHash -LiteralPath $msi -Algorithm SHA256).Hash -ne $want) { throw 'the download didn''t match its published SHA256' }
            Write-Line '        SHA256 matches the published hash' DarkGray

            if ($open.Count) {
                $open | Stop-Process -Force -ErrorAction SilentlyContinue
                $open | Wait-Process -Timeout 15 -ErrorAction SilentlyContinue
            }
            $log = Join-Path $env:TEMP 'wu-artcraft-launcher-install.log'
            $sw = [Diagnostics.Stopwatch]::StartNew()
            $p = Start-Process -FilePath (Join-Path $env:SystemRoot 'System32\msiexec.exe') -PassThru `
                    -ArgumentList @('/i', "`"$msi`"", '/passive', '/norestart', '/l*v', "`"$log`"")
            $null = $p.Handle
            $p.WaitForExit()
            $code = [int]$p.ExitCode
            $now = & $getVersion
            # Reopen it if it was open; through Explorer, so it doesn't run as administrator.
            if ($exe -and (Test-Path -LiteralPath $exe) -and -not (Get-Process -Name 'artcraft-launcher' -ErrorAction SilentlyContinue)) {
                Start-Process -FilePath (Join-Path $env:SystemRoot 'explorer.exe') -ArgumentList "`"$exe`""
            }
            if ($code -in 0, 3010 -and $now -and $now -ge [version]$latestText) {
                Remove-Item -LiteralPath $log -Force -ErrorAction SilentlyContinue
                if ($code -eq 3010) { Write-Line '        upgraded - restart needed to finish' Green; return 'Upgraded (restart required)' }
                Write-Line ("        upgraded to {0}  ({1})" -f $now, (Format-Elapsed $sw.Elapsed)) Green
                return 'Upgraded'
            }
            if ($code -eq 1602) { Write-Line '        cancelled' Yellow; return 'Skipped: cancelled' }
            $why = Select-String -LiteralPath $log -Pattern 'Error \d{4}\.[^\r\n]*' -Encoding Unicode -ErrorAction SilentlyContinue |
                   Select-Object -First 1 | ForEach-Object { $_.Matches[0].Value.Trim() }
            if ($why) { Write-Line "        Reason: $why" Yellow }
            Write-Line "        Installer log: $log" DarkGray
            return (& $fail $(if ($code -in 0, 3010) { "the installer finished but the version is still $now" }
                              elseif ($code -eq 1618) { 'another installation is running' }
                              else { "installer error $code" }))
        } catch {
            Write-Line
            return (& $fail $_.Exception.Message)
        } finally {
            if ($msi) { Remove-Item -LiteralPath $msi -Force -ErrorAction SilentlyContinue }
        }
    }
    # The ArtCraft apps' MSIs refuse (1603) to update a copy installed for everyone unless told
    # ALLUSERS=1. Some of their winget packages leave that out, and winget never adds it itself.
    # True if Windows Installer has this app (e.g. ArtCraft.PhotoCraft) installed for everyone.
    function Test-CraftAllUsers([string]$Id) {
        if ($Id -notlike 'ArtCraft.*' -or $Id -in 'ArtCraft.ArtCraft', 'ArtCraft.CraftLauncher') { return $false }
        $app = $Id.Split('.')[-1]
        [bool](Get-ChildItem -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Installer\UserData\S-1-5-18\Products' -ErrorAction SilentlyContinue |
            ForEach-Object { Get-ItemProperty -LiteralPath "$($_.PSPath)\InstallProperties" -ErrorAction SilentlyContinue } |
            Where-Object { ("$($_.DisplayName)" -replace '\s', '') -eq $app } | Select-Object -First 1)
    }
    # The installer's own reason for a failed upgrade, from the MSI log winget keeps; nothing if there's none.
    function Get-WingetInstallerReason([string]$Id, [datetime]$Since) {
        $dir = Join-Path $env:LOCALAPPDATA 'Packages\Microsoft.DesktopAppInstaller_8wekyb3d8bbwe\LocalState\DiagOutputDir'
        $log = Get-ChildItem -LiteralPath $dir -Filter "$Id*.log" -File -ErrorAction SilentlyContinue |
            Where-Object LastWriteTime -ge $Since | Sort-Object LastWriteTime -Descending | Select-Object -First 1
        if (-not $log) { return }
        Select-String -LiteralPath $log.FullName -Pattern 'This app is already installed for .*', 'Error \d{4}\..*' -Encoding Unicode -ErrorAction SilentlyContinue |
            Select-Object -First 1 | ForEach-Object { $_.Matches[0].Value.Trim() }
    }
    function Invoke-WingetPart {
        Write-Line '  WINGET APP UPGRADES' White
        Write-Line
        $wg = Get-Command winget.exe -ErrorAction SilentlyContinue
        if (-not $wg) {
            Write-Line '  winget was not found. Install "App Installer" from the Microsoft Store, then try again.' Red
            Write-Line
            return
        }

        # Runs winget with its output captured to a file, showing a spinner meanwhile.
        function Invoke-WingetCapture([string[]]$WgArgs, [string]$Message) {
            $out = Join-Path $env:TEMP ('wu-winget-{0}.txt' -f [guid]::NewGuid().ToString('N'))
            $err = "$out.err"
            $p = Start-Process -FilePath $wg.Source -ArgumentList $WgArgs -NoNewWindow -PassThru `
                    -RedirectStandardOutput $out -RedirectStandardError $err
            $null = $p.Handle   # makes ExitCode available afterwards in Windows PowerShell
            $sw = [Diagnostics.Stopwatch]::StartNew(); $i = 0
            while (-not $p.HasExited) {
                Write-Status ("  {0} {1}  {2}" -f $spin[$i++ % 4], $Message, (Format-Elapsed $sw.Elapsed))
                Start-Sleep -Milliseconds 150
            }
            $p.WaitForExit()
            $text = if (Test-Path $out) { [string](Get-Content -Raw -Encoding UTF8 $out) } else { '' }
            Remove-Item $out, $err -ErrorAction SilentlyContinue
            # winget redraws its spinner with carriage returns; keep what each line ends with.
            $lines = @($text -split "`r?`n" | ForEach-Object { ($_ -split "`r")[-1] -replace "$([char]27)\[[0-9;?]*[A-Za-z]", '' })
            [pscustomobject]@{ ExitCode = $p.ExitCode; Elapsed = $sw.Elapsed; Lines = $lines }
        }

        # Some installers finish the upgrade and still return an error (Logi Options+ 3.10 returned 1008),
        # which winget reports as a failure. True if the new version is the one installed now.
        function Test-WingetUpgraded($App) {
            if (-not $App.Available -or $App.Available -eq $App.Version) { return $false }
            $r = Invoke-WingetCapture @('list', '--id', $App.Id, '--exact', '--accept-source-agreements', '--disable-interactivity') 'Checking the installed version...'
            Write-Status ''
            Write-Host "`r" -NoNewline
            [bool]($r.Lines -match ('\s{0}\s+{1}(\s|$)' -f [regex]::Escape($App.Id), [regex]::Escape($App.Available)))
        }

        # winget won't update "portable" apps installed for one account (uv, FFmpeg) from an admin window
        # (0x8A15007D), and wu always runs as admin. This runs winget as the same account without admin
        # rights, through a one-off scheduled task that's always deleted. Returns its exit code and output.
        function Invoke-WingetNotAdmin([string[]]$WgArgs, [string]$Message) {
            $id = [guid]::NewGuid().ToString('N').Substring(0, 12)
            $base = Join-Path $env:TEMP "wu-winget-user-$id"
            $taskName = "wu-winget-$id"
            $q = { param($s) "'" + "$s".Replace("'", "''") + "'" }
            $inner = "Set-Content -LiteralPath $(& $q "$base.started") -Value 1`n" +
                     "[Console]::OutputEncoding = [Text.Encoding]::UTF8`n" +
                     "`$o = & $(& $q $wg.Source) $(($WgArgs | ForEach-Object { & $q $_ }) -join ' ') 2>&1 | Out-String`n" +
                     "`$c = `$LASTEXITCODE`n" +
                     "Set-Content -LiteralPath $(& $q "$base.txt") -Value `$o -Encoding UTF8`n" +
                     "Set-Content -LiteralPath $(& $q "$base.tmp") -Value `$c`n" +
                     "Rename-Item -LiteralPath $(& $q "$base.tmp") -NewName $(& $q "wu-winget-user-$id.code")"
            $result = @{ Code = $null; Lines = @(); Error = $null }
            try {
                [IO.File]::WriteAllText("$base.ps1", $inner, (New-Object Text.UTF8Encoding $true))
                $ps = Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe'
                # conhost --headless: no window appears.
                $action = New-ScheduledTaskAction -Execute (Join-Path $env:SystemRoot 'System32\conhost.exe') `
                            -Argument "--headless `"$ps`" -NoProfile -NonInteractive -ExecutionPolicy Bypass -File `"$base.ps1`""
                $principal = New-ScheduledTaskPrincipal -UserId ([Security.Principal.WindowsIdentity]::GetCurrent().Name) -LogonType Interactive -RunLevel Limited
                # Without these two, Windows won't start a task on a laptop that's running on battery.
                $settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
                $null = Register-ScheduledTask -TaskName $taskName -Action $action -Principal $principal -Settings $settings -Force -ErrorAction Stop
                Start-ScheduledTask -TaskName $taskName -ErrorAction Stop
                $sw = [Diagnostics.Stopwatch]::StartNew(); $i = 0
                while (-not (Test-Path -LiteralPath "$base.code")) {
                    if ($sw.Elapsed.TotalSeconds -gt 30 -and -not (Test-Path -LiteralPath "$base.started")) { throw 'Windows didn''t start it (this account may not be the one signed in)' }
                    if ($sw.Elapsed.TotalMinutes -gt 20) { throw 'it didn''t finish within 20 minutes' }
                    Write-Status ("        {0} {1}  {2}" -f $spin[$i++ % 4], $Message, (Format-Elapsed $sw.Elapsed))
                    Start-Sleep -Milliseconds 200
                }
                $result.Code = [int]"$(Get-Content -LiteralPath "$base.code" -Raw)".Trim()
                $result.Lines = @([string](Get-Content -LiteralPath "$base.txt" -Raw -Encoding UTF8) -split "`r?`n" | ForEach-Object { ($_ -split "`r")[-1].Trim() } | Where-Object { $_ })
            } catch {
                $result.Error = $_.Exception.Message
            } finally {
                Write-Status ''
                Write-Host "`r" -NoNewline
                try { Unregister-ScheduledTask -TaskName $taskName -Confirm:$false -ErrorAction Stop } catch { }
                foreach ($x in 'ps1', 'started', 'txt', 'tmp', 'code') { Remove-Item -LiteralPath "$base.$x" -Force -ErrorAction SilentlyContinue }
            }
            $result
        }

        # Parses winget's fixed-width tables (header line, then a line of dashes, then rows).
        # The first table is normal upgrades; later ones are packages that need explicit targeting.
        function ConvertFrom-WingetTables([string[]]$Lines) {
            $found = New-Object System.Collections.Generic.List[object]
            $tableNo = 0
            for ($i = 0; $i -lt $Lines.Count - 1; $i++) {
                if ($Lines[$i + 1] -notmatch '^-{10,}\s*$') { continue }
                $starts = @([regex]::Matches($Lines[$i], '\S+') | ForEach-Object { $_.Index })
                if ($starts.Count -lt 4) { continue }
                $j = $i + 2
                for (; $j -lt $Lines.Count; $j++) {
                    $line = $Lines[$j]
                    if ($line.Length -le $starts[3] -or $line -match '^\s') { break }
                    $cells = for ($c = 0; $c -lt $starts.Count; $c++) {
                        $a = $starts[$c]
                        $b = if ($c + 1 -lt $starts.Count) { $starts[$c + 1] } else { $line.Length }
                        $b = [Math]::Min($b, $line.Length)
                        if ($a -ge $b) { '' } else { $line.Substring($a, $b - $a).Trim() }
                    }
                    if (-not $cells[1] -or $cells[1] -match '\s') { break }   # Id never has spaces
                    $found.Add([pscustomobject]@{
                        Group     = if ($tableNo -eq 0) { 'Upgrades' } else { 'Explicit' }
                        Name      = $cells[0]
                        Id        = $cells[1]
                        Version   = $cells[2]
                        Available = $cells[3]
                        Source    = if ($cells.Count -gt 4) { $cells[4] } else { '' }
                    })
                }
                $tableNo++
                $i = $j
            }
            $found
        }

        $scan = Invoke-WingetCapture @('upgrade', '--accept-source-agreements') 'Checking winget for app upgrades...'
        Write-Status ("  Checked winget in {0}" -f (Format-Elapsed $scan.Elapsed)) DarkGray
        Write-Line

        $apps = @(ConvertFrom-WingetTables $scan.Lines)
        # Windows App Runtime is left out: winget (App Installer) runs on it, so upgrading it
        # from winget leaves its installer waiting forever (seen on Windows 10 LTSC), and winget
        # often can't read its version ("< 1.8.12 -> 1.8.12"), so it's listed again every time.
        # Windows and the Store keep it up to date. It can still be picked by its number.
        foreach ($a in $apps) { if ($a.Id -like 'Microsoft.WindowsAppRuntime*') { $a.Group = 'Framework' } }
        $apps = @(@($apps | Where-Object Group -ne 'Framework') + @($apps | Where-Object Group -eq 'Framework'))
        for ($n = 0; $n -lt $apps.Count; $n++) { $apps[$n] | Add-Member -NotePropertyName Index -NotePropertyValue ($n + 1) }

        if ($apps.Count -eq 0) {
            $msg = ($scan.Lines | Where-Object { $_.Trim() } | Select-Object -Last 1)
            Write-Line
            if ($scan.ExitCode -ne 0 -and $msg) { Write-Line "  winget: $msg" Yellow }
            else { Write-Line '  All apps are up to date.' Green }
            Write-Line
            return
        }

        function Show-AppList {
            $w = Get-ConsoleWidth
            $nameW = [Math]::Max(16, [Math]::Min(40, [int](($w - 40) * 0.5)))
            $idW   = [Math]::Max(14, [Math]::Min(32, $w - $nameW - 44))
            foreach ($g in 'Upgrades', 'Explicit', 'Framework') {
                $rows = @($apps | Where-Object Group -eq $g)
                if (-not $rows) { continue }
                Write-Line
                if ($g -eq 'Upgrades') { Write-Line ("  APP UPGRADES ({0})" -f $rows.Count) Green }
                elseif ($g -eq 'Explicit') { Write-Line ("  NEED EXPLICIT UPGRADE ({0})  pinned, or the installer manages its own updates" -f $rows.Count) Yellow }
                else { Write-Line ("  LEFT OUT ({0})  Windows keeps this up to date; upgrading it with winget can hang" -f $rows.Count) DarkGray }
                Write-Line ('  ' + ('-' * ($w - 4))) DarkGray
                foreach ($r in $rows) {
                    Write-Line ('  {0,3}  ' -f $r.Index) White -NoNewline
                    Write-Line (("{0,-$nameW}" -f (Limit-Text $r.Name $nameW)) + '  ') -NoNewline
                    Write-Line (("{0,-$idW}" -f (Limit-Text $r.Id $idW)) + '  ') DarkCyan -NoNewline
                    Write-Line (Limit-Text $r.Version 16) DarkGray -NoNewline
                    Write-Line ' -> ' DarkGray -NoNewline
                    Write-Line (Limit-Text $r.Available 16) Green
                }
            }
        }
        Show-AppList
        Write-Line

        if ($ListOnly) { return }

        function Resolve-AppSelection([string]$text) {
            $sel = New-Object System.Collections.Generic.HashSet[int]
            foreach ($tok in ($text -split '[,\s]+' | Where-Object { $_ })) {
                switch -Regex ($tok.ToLower()) {
                    '^(u|up)$'      { $apps | Where-Object Group -eq 'Upgrades' | ForEach-Object { [void]$sel.Add($_.Index) }; continue }
                    '^(a|all)$'     { $apps | Where-Object Group -ne 'Framework' | ForEach-Object { [void]$sel.Add($_.Index) }; continue }
                    '^(\d+)-(\d+)$' { [int]$matches[1]..[int]$matches[2] | ForEach-Object { [void]$sel.Add($_) }; continue }
                    '^\d+$'         { [void]$sel.Add([int]$tok); continue }
                    default         { throw "Didn't understand '$tok'" }
                }
            }
            @($sel | Where-Object { $_ -ge 1 -and $_ -le $apps.Count } | Sort-Object | ForEach-Object { $apps[$_ - 1] })
        }

        $chosen = @()
        if ($Install) {
            $chosen = @(Resolve-AppSelection 'u')
        } else {
            $hasUp = [bool]($apps | Where-Object Group -eq 'Upgrades')
            while ($true) {
                Write-Line '  Choose apps:  ' White -NoNewline
                Write-Line 'u' Green -NoNewline; Write-Line '=all upgrades  ' -NoNewline
                if ($apps | Where-Object Group -eq 'Explicit') { Write-Line 'a' Yellow -NoNewline; Write-Line '=everything  ' -NoNewline }
                Write-Line '1,3,5-7' White -NoNewline; Write-Line '=numbers  ' -NoNewline
                Write-Line 'l=list again  q=quit' DarkGray
                $default = if ($hasUp) { 'u' } else { 'q' }
                $answer = Read-Host "  Selection [$default]"
                if ([string]::IsNullOrWhiteSpace($answer)) { $answer = $default }
                $answer = $answer.Trim()
                if ($answer -match '^(q|quit|exit)$') { Write-Line '  Nothing upgraded.' DarkGray; Write-Line; return }
                if ($answer -match '^(l|list)$') { Show-AppList; Write-Line; continue }
                try { $chosen = @(Resolve-AppSelection $answer) } catch { Write-Line "  $($_.Exception.Message)" Red; continue }
                if ($chosen.Count -eq 0) { Write-Line '  Nothing selected.' Yellow; continue }
                break
            }
        }
        if ($chosen.Count -eq 0) {
            if ($apps | Where-Object Group -eq 'Framework') { Write-Line '  Nothing to upgrade (Windows App Runtime is left out: Windows keeps it up to date).' Green }
            else { Write-Line '  Nothing to upgrade.' Yellow }
            Write-Line; return
        }

        Write-Line
        Write-Line ("  Upgrading {0} app(s). winget shows the download progress for each one." -f $chosen.Count) White
        Write-Line '  Close any app being upgraded if you can - installers fail on apps in use.' DarkGray

        $appResults = @{}
        $restart = $false
        $k = 0
        foreach ($s in $chosen) {
            $k++
            Write-Line
            Write-Line ("  [{0}/{1}] " -f $k, $chosen.Count) White -NoNewline
            Write-Line $s.Name White -NoNewline
            Write-Line ("  {0} -> {1}" -f $s.Version, $s.Available) DarkGray
            if ($s.Id -eq 'ArtCraft.CraftLauncher') {
                $appResults[$s.Index] = [string](Update-ArtCraftLauncher | Select-Object -Last 1)
                if ($appResults[$s.Index] -like '*restart required*') { $restart = $true }
                continue
            }
            $wgArgs = @('upgrade', '--id', $s.Id, '--exact', '--silent',
                        '--accept-package-agreements', '--accept-source-agreements')
            if ($s.Source) { $wgArgs += @('--source', $s.Source) }
            if (Test-CraftAllUsers $s.Id) { $wgArgs += @('--custom', 'ALLUSERS=1') }
            $sw = [Diagnostics.Stopwatch]::StartNew()
            $began = Get-Date
            try {
                # Runs in this console so winget's own progress bar shows live.
                $p = Start-Process -FilePath $wg.Source -ArgumentList $wgArgs -NoNewWindow -PassThru
                $null = $p.Handle
                $p.WaitForExit()
                $code = [int]$p.ExitCode
            } catch {
                $code = -1
            }
            $hex = '{0:X8}' -f $code
            $userWhy = $null
            if ($hex -eq '8A15007D') {
                Write-Line '        It''s installed for your account only, so trying again without administrator rights' DarkGray
                $u = Invoke-WingetNotAdmin ($wgArgs + '--disable-interactivity') "Upgrading $($s.Name)..."
                if ($null -ne $u.Code) { $code = $u.Code; $hex = '{0:X8}' -f $code; if ($code -ne 0) { $userWhy = $u.Lines | Select-Object -Last 1 } }
                else { $userWhy = $u.Error }
            }
            if ($code -eq 0) {
                Write-Line ("        upgraded  ({0})" -f (Format-Elapsed $sw.Elapsed)) Green
                $appResults[$s.Index] = 'Upgraded'
            } elseif ($hex -eq '8A150109') {
                Write-Line '        upgraded - restart needed to finish' Green
                $appResults[$s.Index] = 'Upgraded (restart required)'
                $restart = $true
            } elseif (Test-WingetUpgraded $s) {
                Write-Line ("        upgraded  ({0})" -f (Format-Elapsed $sw.Elapsed)) Green
                Write-Line ("        Its installer returned an error, but {0} is installed." -f $s.Available) DarkGray
                $appResults[$s.Index] = 'Upgraded (ignored an error code)'
            } else {
                Write-Line ("        upgrade FAILED  {0}" -f (Format-WingetCode $code)) Red
                $why = if ($userWhy) { $userWhy } else { Get-WingetInstallerReason $s.Id $began }
                if ($why) { Write-Line "        Reason: $why" Yellow }
                $appResults[$s.Index] = 'Failed: ' + (Format-WingetCode $code)
            }
        }

        Write-Line
        Write-Line '  SUMMARY' Cyan
        foreach ($s in $chosen) {
            $st = $appResults[$s.Index]
            $c = if ($st -like 'Upgraded*') { 'Green' } elseif ($st -like 'Skipped*') { 'Yellow' } else { 'Red' }
            Write-Line ('  {0,-34}' -f (Limit-Text $st 34)) $c -NoNewline
            Write-Line (Limit-Text ("{0}  {1}" -f $s.Name, $s.Available) ((Get-ConsoleWidth) - 38))
        }
        Write-Line
        if ($restart) { Write-Line '  Restart Windows to finish some upgrades.' Yellow }
        else { Write-Line '  Done.' Green }
        Write-Line
    }   # end Invoke-WingetPart

    # ================================================================ WINDOWS POWERSHELL 5.1
    # Starts Windows PowerShell 5.1 in this window and waits for it. PowerShell 7 puts its own
    # module folders in PSModulePath, and a 5.1 child inheriting that can't load its built-in
    # modules (e.g. "Get-FileHash is not recognized"). So the child gets the module path a
    # fresh Windows PowerShell would have.
    function Start-WindowsPowerShell([string[]]$ArgumentList) {
        $ps51 = Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe'
        $saved = $env:PSModulePath
        try {
            $env:PSModulePath = (@(
                [Environment]::GetEnvironmentVariable('PSModulePath', 'User'),
                [Environment]::GetEnvironmentVariable('PSModulePath', 'Machine')
            ) | Where-Object { $_ }) -join ';'
            $p = Start-Process -FilePath $ps51 -ArgumentList $ArgumentList -NoNewWindow -PassThru
            $null = $p.Handle   # makes ExitCode available afterwards in Windows PowerShell
        } finally {
            $env:PSModulePath = $saved
        }
        $p.WaitForExit()
        $p
    }

    # ================================================================ MICROSOFT STORE
    # Uses the Store's own update API (Windows.ApplicationModel.Store.Preview.InstallControl).
    # PowerShell 7 can't call Windows Runtime APIs, so this part always runs in Windows
    # PowerShell 5.1 (built into Windows) in this same console window.
    function Invoke-StorePart {
        $body = @'
$ErrorActionPreference = 'Stop'
Write-Line '  MICROSOFT STORE APP UPDATES' White
Write-Line
try {
    Add-Type -AssemblyName System.Runtime.WindowsRuntime
    $AIM  = [Windows.ApplicationModel.Store.Preview.InstallControl.AppInstallManager, Windows.ApplicationModel.Store.Preview, ContentType = WindowsRuntime]
    $Item = [Windows.ApplicationModel.Store.Preview.InstallControl.AppInstallItem, Windows.ApplicationModel.Store.Preview, ContentType = WindowsRuntime]
    $Opt  = [Windows.ApplicationModel.Store.Preview.InstallControl.AppUpdateOptions, Windows.ApplicationModel.Store.Preview, ContentType = WindowsRuntime]
    $PM   = [Windows.Management.Deployment.PackageManager, Windows.Management.Deployment, ContentType = WindowsRuntime]
    $aim  = $AIM::new()
    $pm   = $PM::new()
} catch {
    Write-Line '  The Microsoft Store update service is not available on this PC.' Red
    Write-Line
    exit 1
}

$asTask = ([System.WindowsRuntimeSystemExtensions].GetMethods() | Where-Object {
    $_.Name -eq 'AsTask' -and $_.GetParameters().Count -eq 1 -and $_.GetParameters()[0].ParameterType.Name -eq 'IAsyncOperation`1' })[0]
function Wait-Op($op, [Type]$type, [string]$msg) {
    $task = $asTask.MakeGenericMethod($type).Invoke($null, @($op))
    $sw = [Diagnostics.Stopwatch]::StartNew(); $i = 0
    while ($true) {
        # Wait() throws a generic "One or more errors occurred" when the Store reports an
        # error; the real error is unwrapped below.
        $finished = $false
        try { $finished = $task.Wait(150) } catch { $finished = $true }
        if ($finished) { break }
        if ($msg) { Write-Status ("  {0} {1}  {2}" -f $spin[$i++ % 4], $msg, (Format-Elapsed $sw.Elapsed)) }
    }
    if ($task.IsFaulted) {
        $ex = $task.Exception
        while ($ex -is [AggregateException] -and $ex.InnerException) { $ex = $ex.InnerException }
        throw $ex
    }
    if ($task.IsCanceled) { throw (New-Object OperationCanceledException 'The Store cancelled the request') }
    $task.Result
}

$storeText = @{
    '80073D02' = 'the app is open - close it and try again'
    '80073CF3' = 'a component it depends on could not be updated'
    '80073CF9' = 'the install failed'
    '80070005' = 'access denied'
    '803F8001' = 'not available for this Microsoft account'
    '80072EE7' = 'no internet connection'
    '80072EFD' = 'cannot reach the Microsoft Store'
}
function Format-StoreCode([int]$hr) {
    $hex = '{0:X8}' -f $hr
    if ($storeText.ContainsKey($hex)) { "0x$hex ($($storeText[$hex]))" } else { "0x$hex" }
}
function Format-StoreError($ex) {
    $hr = 0; try { $hr = [int]$ex.HResult } catch {}
    if ($hr -lt 0) {
        $hex = '{0:X8}' -f $hr
        if ($storeText.ContainsKey($hex)) { return Format-StoreCode $hr }
        $msg = ([string]$ex.Message -split "`r?`n")[0].Trim()
        if ($msg -and $msg -notmatch 'Exception from HRESULT') { return "0x$hex $msg" }
        return "0x$hex"
    }
    [string]$ex.Message
}
function Get-PackageInfo([string]$pfn) {
    $pkg = $null
    try { $pkg = @($pm.FindPackagesForUser('', $pfn)) | Select-Object -First 1 } catch {}
    $name = $null; try { $name = $pkg.DisplayName } catch {}
    if (-not $name) { $name = ($pfn -split '_')[0] }
    $ver = ''
    if ($pkg) { $v = $pkg.Id.Version; $ver = '{0}.{1}.{2}.{3}' -f $v.Major, $v.Minor, $v.Build, $v.Revision }
    [pscustomobject]@{ Name = $name; Version = $ver }
}

# --- search without installing anything
$opt = $Opt::new()
$opt.AutomaticallyDownloadAndInstallUpdateIfFound = $false
$listType = [System.Collections.Generic.IReadOnlyList``1].MakeGenericType($Item)
$sw = [Diagnostics.Stopwatch]::StartNew()
try {
    $found = Wait-Op ($aim.SearchForAllUpdatesAsync('', '', $opt)) $listType 'Checking the Microsoft Store for app updates...'
} catch {
    Write-Status ''
    Write-Line ("  Store check failed: {0}" -f $_.Exception.Message) Red
    Write-Line
    exit 1
}
Write-Status ("  Checked the Microsoft Store in {0}" -f (Format-Elapsed $sw.Elapsed)) DarkGray
Write-Line

$apps = New-Object System.Collections.Generic.List[object]
foreach ($it in @($found)) {
    if (-not $it) { continue }
    $info = Get-PackageInfo $it.PackageFamilyName
    $apps.Add([pscustomobject]@{
        Index = $apps.Count + 1; Name = $info.Name; Version = $info.Version
        Pfn = $it.PackageFamilyName; ProductId = $it.ProductId
    })
}
if ($apps.Count -eq 0) {
    Write-Line
    Write-Line '  All Microsoft Store apps are up to date.' Green
    Write-Line
    exit 0
}

function Show-StoreList {
    $w = Get-ConsoleWidth
    $nameW = [Math]::Max(20, [Math]::Min(48, $w - 44))
    Write-Line
    Write-Line ("  STORE UPDATES ({0})" -f $apps.Count) Green
    Write-Line ('  ' + ('-' * ($w - 4))) DarkGray
    foreach ($a in $apps) {
        Write-Line ('  {0,3}  ' -f $a.Index) White -NoNewline
        Write-Line (("{0,-$nameW}" -f (Limit-Text $a.Name $nameW)) + '  ') -NoNewline
        Write-Line ('{0,-18}' -f (Limit-Text $a.Version 18)) DarkGray -NoNewline
        Write-Line $a.ProductId DarkCyan
    }
}
Show-StoreList
Write-Line

if ($ListOnly) { exit 0 }

function Resolve-StoreSelection([string]$text) {
    $sel = New-Object System.Collections.Generic.HashSet[int]
    foreach ($tok in ($text -split '[,\s]+' | Where-Object { $_ })) {
        if ($tok -match '^(a|all)$') { $apps | ForEach-Object { [void]$sel.Add($_.Index) } }
        elseif ($tok -match '^(\d+)-(\d+)$') { [int]$matches[1]..[int]$matches[2] | ForEach-Object { [void]$sel.Add($_) } }
        elseif ($tok -match '^\d+$') { [void]$sel.Add([int]$tok) }
        else { throw "Didn't understand '$tok'" }
    }
    @($sel | Where-Object { $_ -ge 1 -and $_ -le $apps.Count } | Sort-Object | ForEach-Object { $apps[$_ - 1] })
}

$chosen = @()
if ($All) {
    # Same route as typing "a": @($apps) on this List[object] fails in Windows PowerShell 5.1
    # with "Argument types do not match" (seen on Windows 10 LTSC through the hidden y key).
    $chosen = @(Resolve-StoreSelection 'a')
} else {
    while ($true) {
        Write-Line '  Choose apps:  ' White -NoNewline
        Write-Line 'a' Green -NoNewline; Write-Line '=all  ' -NoNewline
        Write-Line '1,3,5-7' White -NoNewline; Write-Line '=numbers  ' -NoNewline
        Write-Line 'l=list again  q=quit' DarkGray
        $answer = Read-Host '  Selection [a]'
        if ([string]::IsNullOrWhiteSpace($answer)) { $answer = 'a' }
        $answer = $answer.Trim()
        if ($answer -match '^(q|quit|exit)$') { Write-Line '  Nothing updated.' DarkGray; Write-Line; exit 0 }
        if ($answer -match '^(l|list)$') { Show-StoreList; Write-Line; continue }
        try { $chosen = @(Resolve-StoreSelection $answer) } catch { Write-Line "  $($_.Exception.Message)" Red; continue }
        if ($chosen.Count -eq 0) { Write-Line '  Nothing selected.' Yellow; continue }
        break
    }
}

Write-Line
Write-Line ("  Updating {0} Store app(s)." -f $chosen.Count) White
Write-Line '  Ctrl+C stops waiting (the Store may carry on in the background).' DarkGray

$stateText = @{
    Pending = 'queued'; ReadyToDownload = 'queued'; Starting = 'starting'; AcquiringLicense = 'getting licence'
    Downloading = 'downloading'; RestoringData = 'restoring data'; Installing = 'installing'
    Paused = 'paused'; PausedLowBattery = 'paused - low battery'
    PausedWiFiRecommended = 'paused - waiting for Wi-Fi'; PausedWiFiRequired = 'paused - needs Wi-Fi'
}
$results = @{}
$terminalSkipped = $false
# Used when the first kind of update request fails: asks the Store by product ID instead.
$optAuto = $Opt::new()
$optAuto.AutomaticallyDownloadAndInstallUpdateIfFound = $true
$k = 0
foreach ($s in $chosen) {
    $k++
    Write-Line
    Write-Line ("  [{0}/{1}] " -f $k, $chosen.Count) White -NoNewline
    Write-Line $s.Name White -NoNewline
    if ($s.Version) { Write-Line ("  {0}" -f $s.Version) DarkGray } else { Write-Line }
    $sw = [Diagnostics.Stopwatch]::StartNew()

    # Windows Terminal can't be replaced while it's running - and this menu runs inside it.
    if ($s.Pfn -like 'Microsoft.WindowsTerminal*' -and (Get-Process WindowsTerminal -ErrorAction SilentlyContinue)) {
        Write-Status '        skipped for now - Windows Terminal is open (this menu is running in it)' Yellow; Write-Line
        $results[$s.Index] = 'Later: when Terminal closes'
        $terminalSkipped = $true
        $terminalPfn = $s.Pfn
        continue
    }

    try {
        $it = $null; $firstError = $null
        try {
            $it = Wait-Op ($aim.UpdateAppByPackageFamilyNameAsync($s.Pfn)) $Item 'contacting the Store...'
        } catch { $firstError = $_.Exception }
        if ($firstError) {
            try {
                $it = Wait-Op ($aim.SearchForUpdatesAsync($s.ProductId, '', '', '', $optAuto)) $Item 'asking the Store again...'
            } catch {}
            if (-not $it) { throw $firstError }
        }
        if (-not $it) {
            Write-Status '        no update offered any more - already up to date' DarkGray; Write-Line
            $results[$s.Index] = 'Skipped: already up to date'
            continue
        }
        $i = 0; $final = $null; $queuedSince = $null; $nudged = $false
        while ($true) {
            $st = $it.GetCurrentStatus()
            $state = [string]$st.InstallState
            if ($state -in 'Completed', 'Canceled', 'Error') { $final = $st; break }
            # Nudge an item that sits in the queue for a long time.
            if ($state -in 'Pending', 'ReadyToDownload') {
                if (-not $queuedSince) { $queuedSince = $sw.Elapsed.TotalSeconds }
                if (-not $nudged -and ($sw.Elapsed.TotalSeconds - $queuedSince) -gt 30) {
                    try { $aim.MoveToFrontOfDownloadQueue($s.ProductId, '') } catch {}
                    $nudged = $true
                }
            } else { $queuedSince = $null }
            $pct = [double]$st.PercentComplete
            $label = if ($stateText.ContainsKey($state)) { $stateText[$state] } else { $state }
            $detail = ''
            if ($state -eq 'Downloading' -and $st.DownloadSizeInBytes -gt 0) {
                $detail = '  {0} / {1}' -f (Format-Size $st.BytesDownloaded), (Format-Size $st.DownloadSizeInBytes)
            }
            Write-Status ("      {0} {1} {2,3:N0}%  {3}{4}  {5}" -f $spin[$i++ % 4], (Get-Bar $pct), $pct, $label, $detail, (Format-Elapsed $sw.Elapsed))
            Start-Sleep -Milliseconds 300
        }
        if ([string]$final.InstallState -eq 'Completed') {
            $after = (Get-PackageInfo $s.Pfn).Version
            $verNote = if ($after -and $after -ne $s.Version) { "$($s.Version) -> $after" } else { '' }
            Write-Status ("        {0} 100%  updated  {1}  ({2})" -f (Get-Bar 100), $verNote, (Format-Elapsed $sw.Elapsed)) Green
            $results[$s.Index] = 'Updated'
        } else {
            $hr = 0; try { if ($final.ErrorCode) { $hr = $final.ErrorCode.HResult } } catch {}
            $why = if ($hr -ne 0) { Format-StoreCode $hr } else { [string]$final.InstallState }
            Write-Status ("        update FAILED  {0}" -f $why) Red
            $results[$s.Index] = "Failed: $why"
        }
    } catch [System.Management.Automation.PipelineStoppedException] {
        throw
    } catch {
        $why = Format-StoreError $_.Exception
        Write-Status ("        update FAILED  {0}" -f $why) Red
        $results[$s.Index] = 'Failed: ' + $why
    }
    Write-Line
}

Write-Line
Write-Line '  SUMMARY' Cyan
foreach ($s in $chosen) {
    $st = $results[$s.Index]
    $c = if ($st -like 'Updated*') { 'Green' } elseif ($st -like 'Later*') { 'Yellow' } elseif ($st -like 'Skipped*') { 'DarkGray' } else { 'Red' }
    Write-Line ('  {0,-34}' -f (Limit-Text $st 34)) $c -NoNewline
    Write-Line (Limit-Text $s.Name ((Get-ConsoleWidth) - 38))
}
$inUse = @($chosen | Where-Object { $results[$_.Index] -like '*80073D02*' })
Write-Line

# --- Windows Terminal: update it after the last Terminal window closes.
# A hidden waiter watches for Terminal to exit, then opens a classic console window
# (conhost, so it isn't handed to Terminal) that runs the update with a progress bar.
if ($terminalSkipped) {
    $waiterBody = {
        $deadline = (Get-Date).AddHours(24)
        while ((Get-Process WindowsTerminal -ErrorAction SilentlyContinue) -and (Get-Date) -lt $deadline) { Start-Sleep -Seconds 5 }
        if ((Get-Date) -lt $deadline) {
            Start-Sleep -Seconds 3   # let Terminal finish closing
            $ps = Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe'
            Start-Process -FilePath (Join-Path $env:SystemRoot 'System32\conhost.exe') `
                -ArgumentList ('"{0}" -NoProfile -ExecutionPolicy Bypass -File "{1}" -Pfn {2}' -f $ps, $Updater, $Pfn)
        } else {
            Remove-Item $Updater -ErrorAction SilentlyContinue
        }
        Remove-Item $PSCommandPath -ErrorAction SilentlyContinue
    }
    $updaterBody = {
        $ErrorActionPreference = 'Stop'
        try { $Host.UI.RawUI.WindowTitle = 'Updating Windows Terminal' } catch {}
        Add-Type -AssemblyName System.Runtime.WindowsRuntime
        $AIM  = [Windows.ApplicationModel.Store.Preview.InstallControl.AppInstallManager, Windows.ApplicationModel.Store.Preview, ContentType = WindowsRuntime]
        $Item = [Windows.ApplicationModel.Store.Preview.InstallControl.AppInstallItem, Windows.ApplicationModel.Store.Preview, ContentType = WindowsRuntime]
        $PM   = [Windows.Management.Deployment.PackageManager, Windows.Management.Deployment, ContentType = WindowsRuntime]
        $aim = $AIM::new(); $pm = $PM::new()
        $asTask = ([System.WindowsRuntimeSystemExtensions].GetMethods() | Where-Object {
            $_.Name -eq 'AsTask' -and $_.GetParameters().Count -eq 1 -and $_.GetParameters()[0].ParameterType.Name -eq 'IAsyncOperation`1' })[0]
        $log = Join-Path $env:TEMP 'wu-terminal-update.log'

        Write-Line
        Write-Line '  UPDATING WINDOWS TERMINAL' Green
        Write-Line ('  ' + ('-' * ((Get-ConsoleWidth) - 4))) DarkGray
        Write-Line '  Started by wu because the last Terminal window closed.' DarkGray
        Write-Line
        $before = (Get-PackageInfo $Pfn).Version
        $ok = $false; $result = ''
        try {
            $it = Wait-Op ($aim.UpdateAppByPackageFamilyNameAsync($Pfn)) $Item 'contacting the Store...'
            if (-not $it) {
                Write-Status '  Windows Terminal is already up to date.' Green; Write-Line
                $ok = $true; $result = 'already up to date'
            } else {
                $sw = [Diagnostics.Stopwatch]::StartNew(); $i = 0
                while ($true) {
                    $st = $it.GetCurrentStatus()
                    $state = [string]$st.InstallState
                    if ($state -in 'Completed', 'Canceled', 'Error') { break }
                    $pct = [double]$st.PercentComplete
                    Write-Status ("  {0} {1} {2,3:N0}%  {3}  {4}" -f $spin[$i++ % 4], (Get-Bar $pct), $pct, $state.ToLower(), (Format-Elapsed $sw.Elapsed))
                    Start-Sleep -Milliseconds 300
                }
                if ($state -eq 'Completed') {
                    $after = (Get-PackageInfo $Pfn).Version
                    Write-Status ("  {0} 100%  updated  {1} -> {2}" -f (Get-Bar 100), $before, $after) Green; Write-Line
                    $ok = $true; $result = "updated $before -> $after"
                } else {
                    $hr = 0; try { if ($st.ErrorCode) { $hr = $st.ErrorCode.HResult } } catch {}
                    $why = if ($hr -ne 0) { Format-StoreCode $hr } else { $state }
                    Write-Status ("  update FAILED  {0}" -f $why) Red; Write-Line
                    $result = "failed: $why"
                }
            }
        } catch {
            $why = Format-StoreError $_.Exception
            Write-Status ("  update FAILED  {0}" -f $why) Red; Write-Line
            $result = "failed: $why"
        }
        try { Add-Content -Path $log -Value ('{0:yyyy-MM-dd HH:mm}  {1}' -f (Get-Date), $result) } catch {}
        Write-Line
        if ($ok) {
            Write-Line '  You can open Windows Terminal again. This window closes in 10 seconds.' DarkGray
            Start-Sleep -Seconds 10
        } else {
            Write-Line '  You can also update it from the Microsoft Store: Downloads > Get updates.' Yellow
            Read-Host '  Press Enter to close' | Out-Null
        }
        Remove-Item $PSCommandPath -ErrorAction SilentlyContinue
    }

    try {
        $waiterFile  = Join-Path $env:TEMP 'wu-terminal-waiter.ps1'
        $updaterFile = Join-Path $env:TEMP 'wu-terminal-updater.ps1'
        $utf8 = New-Object System.Text.UTF8Encoding $true
        $fnText = foreach ($fn in 'Write-Line', 'Get-ConsoleWidth', 'Format-Size', 'Format-Elapsed', 'Limit-Text', 'Write-Status',
                                  'Get-Bar', 'Wait-Op', 'Format-StoreCode', 'Format-StoreError', 'Get-PackageInfo') {
            "function $fn {`n$((Get-Item "function:$fn").Definition)`n}"
        }
        $tableText = '$storeText = @{' + (($storeText.GetEnumerator() | ForEach-Object { "'{0}' = '{1}'" -f $_.Key, ($_.Value -replace "'", "''") }) -join '; ') + '}'
        [IO.File]::WriteAllText($updaterFile, ("param([string]`$Pfn)`n" +
            "`$FULL = [string][char]0x2588; `$LIGHT = [string][char]0x2591; `$spin = '|', '/', '-', '\'`n" +
            $tableText + "`n" + ($fnText -join "`n") + "`n" + $updaterBody.ToString()), $utf8)
        [IO.File]::WriteAllText($waiterFile, ("param([string]`$Updater, [string]`$Pfn)`n" + $waiterBody.ToString()), $utf8)

        # Only one waiter at a time.
        $running = @(Get-CimInstance Win32_Process -Filter "Name = 'powershell.exe'" -ErrorAction SilentlyContinue |
                     Where-Object { $_.CommandLine -like '*wu-terminal-waiter.ps1*' })
        if ($running.Count -eq 0) {
            $ps = Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe'
            Start-Process -FilePath (Join-Path $env:SystemRoot 'System32\conhost.exe') -WindowStyle Hidden `
                -ArgumentList ('"{0}" -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File "{1}" -Updater "{2}" -Pfn {3}' -f $ps, $waiterFile, $updaterFile, $terminalPfn)
        }
        Write-Line '  Windows Terminal will update itself after you close every Terminal window:' Yellow
        Write-Line '  a small window opens, shows the update progress, then closes on its own.' Yellow
    } catch {
        Write-Line '  To update Windows Terminal: close every Terminal window, then open the Microsoft Store,' Yellow
        Write-Line '  go to Downloads (or Library) and choose Get updates.' Yellow
    }
}
if ($inUse.Count -gt 0) {
    Write-Line ("  Close {0}, then run this option again." -f (($inUse | ForEach-Object { $_.Name }) -join ', ')) Yellow
}
Write-Line '  Done.' Green
Write-Line
'@
        # Give the child script the same display helpers this script uses.
        $helpers = foreach ($f in 'Write-Line', 'Get-ConsoleWidth', 'Format-Size', 'Format-Elapsed', 'Limit-Text', 'Write-Status', 'Get-Bar') {
            "function $f {`n$((Get-Item "function:$f").Definition)`n}"
        }
        $text = "param([switch]`$ListOnly, [switch]`$All)`n" +
                "`$FULL = [string][char]0x2588; `$LIGHT = [string][char]0x2591; `$spin = '|', '/', '-', '\'`n" +
                ($helpers -join "`n") + "`n" + $body
        $tmp = Join-Path $env:TEMP 'wu-store.ps1'
        [IO.File]::WriteAllText($tmp, $text, (New-Object System.Text.UTF8Encoding $true))

        $psArgs = @('-NoProfile', '-ExecutionPolicy', 'Bypass', '-File', "`"$tmp`"")
        if ($ListOnly) { $psArgs += '-ListOnly' }
        if ($Install)  { $psArgs += '-All' }
        $null = Start-WindowsPowerShell $psArgs
        Remove-Item $tmp -ErrorAction SilentlyContinue
    }   # end Invoke-StorePart

    # ================================================================ STORE + WINGET FOR LTSC / SERVER
    # LTSC and Windows Server come without the Microsoft Store and winget.
    # winget: Microsoft's release files from github.com/microsoft/winget-cli (App Installer bundle,
    #   its dependencies and licence, checked against the SHA256 hashes published with them),
    #   provisioned for all users with Add-AppxProvisionedPackage, then registered for you.
    # Store: Windows' own "wsreset -i", which downloads and installs the Store in the background.
    # The Appx commands are most reliable in Windows PowerShell 5.1, so this runs there.
    function Invoke-AppInstallerPart {
        $body = @'
$ErrorActionPreference = 'Stop'
$ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12
Write-Line '  INSTALL MICROSOFT STORE AND WINGET' Green
Write-Line ('  ' + ('-' * ((Get-ConsoleWidth) - 4))) DarkGray

$os = Get-CimInstance Win32_OperatingSystem
$cv = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion'
$cpu = if ($env:PROCESSOR_ARCHITEW6432) { $env:PROCESSOR_ARCHITEW6432 } else { $env:PROCESSOR_ARCHITECTURE }
$arch = switch ($cpu) { 'ARM64' { 'arm64' } 'x86' { 'x86' } default { 'x64' } }
$isServer = $os.ProductType -ne 1
$isLtsc = [string]$cv.EditionID -match 'EnterpriseS|IoTEnterpriseS'
Write-Line ("  {0}  build {1}  {2}" -f $os.Caption, $cv.CurrentBuildNumber, $arch) DarkGray
if (-not $isServer -and -not $isLtsc) {
    Write-Line '  This is meant for Windows LTSC and Windows Server. This edition normally comes with' Yellow
    Write-Line '  the Store and winget, so it only installs whichever one is missing.' Yellow
}
Write-Line

$wgExe = Join-Path $env:LOCALAPPDATA 'Microsoft\WindowsApps\winget.exe'
function Get-WingetVersion {
    if (-not (Test-Path $wgExe)) { return $null }
    try { $v = [string](& $wgExe --version 2>$null | Select-Object -First 1) } catch { return $null }
    if ($v -match 'v?(\d+\.\d+(\.\d+)?)') { [version]$Matches[1] } else { $null }
}
function Get-StoreVersion {
    $p = Get-AppxPackage -Name Microsoft.WindowsStore -ErrorAction SilentlyContinue | Sort-Object Version -Descending | Select-Object -First 1
    if ($p) { [string]$p.Version } else { $null }
}

Write-Status '  Checking what is installed...'
$storeVer = Get-StoreVersion
$wgVer = Get-WingetVersion
$rel = $null
try { $rel = Invoke-RestMethod 'https://api.github.com/repos/microsoft/winget-cli/releases/latest' -UseBasicParsing -UserAgent 'wu' }
catch { }
$latest = $null
if ($rel -and $rel.tag_name -match '(\d+\.\d+(\.\d+)?)') { $latest = [version]$Matches[1] }
Write-Status ''
Write-Host "`r" -NoNewline

$needWinget = -not $wgVer -or ($latest -and $wgVer -lt $latest)
# Windows Server 2022 and earlier (before build 26100, Server 2025): Microsoft's Store package
# refuses them (winget 0x803FB104) and wsreset never installed it either, so don't try. Nothing
# needs it there: winget and option 3 (Store app updates) work without the Store app.
$storeNotOffered = $isServer -and ([int]$cv.CurrentBuildNumber -lt 26100)
$needStore  = -not $storeVer -and -not $storeNotOffered
Write-Line ('  {0,-17}' -f 'Microsoft Store') White -NoNewline
if ($storeVer) { Write-Line "installed ($storeVer)" Green }
elseif ($storeNotOffered) { Write-Line "not installed - not offered for this Windows Server, so it's skipped (winget works without it)" DarkGray }
else { Write-Line 'not installed' Yellow }
Write-Line ('  {0,-17}' -f 'winget') White -NoNewline
if (-not $wgVer) { Write-Line 'not installed' Yellow }
elseif ($needWinget) { Write-Line ("v{0}, v{1} is available" -f $wgVer, $latest) Yellow }
else { Write-Line ("v{0} (latest)" -f $wgVer) Green }
Write-Line
if (-not $needWinget -and -not $needStore) {
    Write-Line $(if ($storeNotOffered -and -not $storeVer) { '  Nothing to do: winget is up to date.' } else { '  Nothing to do: both are installed.' }) Green
    Write-Line; exit 0
}
if ($needWinget -and -not $rel) {
    Write-Line "  Couldn't reach GitHub to get winget. Check the internet connection and try again." Red
    if (-not $needStore) { Write-Line; exit 1 }
    $needWinget = $false
}

$todo = @(); if ($needWinget) { $todo += $(if ($wgVer) { 'update winget' } else { 'install winget' }) }; if ($needStore) { $todo += 'install the Microsoft Store' }
$q = $todo -join ' and '
$prompt = "  {0}{1}? [Y/n]" -f $q.Substring(0, 1).ToUpper(), $q.Substring(1)
$ans = Read-Host $prompt
$ans = if ($ans) { "$ans".Trim() } else { '' }
Write-Line
if ($ans -match '^n') { Write-Line '  Nothing changed.' Gray; Write-Line; exit 0 }

$results = @()

# Downloads a file with a live progress bar.
function Save-File([string]$Url, [string]$Path) {
    $req = [Net.HttpWebRequest]::Create($Url)
    $req.UserAgent = 'wu'
    $resp = $req.GetResponse()
    $total = [double]$resp.ContentLength
    $in = $resp.GetResponseStream()
    $out = [IO.File]::Create($Path)
    $buf = New-Object byte[] 262144
    $done = [double]0
    $sw = [Diagnostics.Stopwatch]::StartNew(); $last = -1000
    try {
        while (($n = $in.Read($buf, 0, $buf.Length)) -gt 0) {
            $out.Write($buf, 0, $n); $done += $n
            if ($sw.ElapsedMilliseconds - $last -ge 200) {
                $last = $sw.ElapsedMilliseconds
                $pct = if ($total -gt 0) { $done / $total * 100 } else { 0 }
                $speed = $done / [Math]::Max([double]0.5, $sw.Elapsed.TotalSeconds)
                Write-Status ("        {0} {1,3:N0}%  {2} / {3}  {4}/s" -f (Get-Bar $pct), $pct, (Format-Size $done), (Format-Size $total), (Format-Size $speed)) Green
            }
        }
    } finally { $out.Dispose(); $in.Dispose(); $resp.Close() }
    Write-Status ("        {0} 100%  {1}  downloaded in {2}" -f (Get-Bar 100), (Format-Size $done), (Format-Elapsed $sw.Elapsed)) Green
    Write-Line
}

# ---------------------------------------------------------------- winget
if ($needWinget) {
    Write-Line ("  WINGET {0}" -f $rel.tag_name) Cyan
    $work = Join-Path $env:TEMP 'wu-winget'
    try {
        if (Test-Path $work) { [IO.Directory]::Delete($work, $true) }
        New-Item -ItemType Directory $work | Out-Null
        $asset = @{}
        foreach ($a in $rel.assets) { $asset[$a.name] = $a.browser_download_url }
        $bundleName = 'Microsoft.DesktopAppInstaller_8wekyb3d8bbwe.msixbundle'
        $depsName = 'DesktopAppInstaller_Dependencies.zip'
        $licName = @($rel.assets | Where-Object { $_.name -like '*License1.xml' })[0].name
        foreach ($n in $bundleName, $depsName, $licName) { if (-not $n -or -not $asset[$n]) { throw "the winget release is missing a file ($n)" } }

        $files = @(
            @{ Name = $licName;    Label = 'Licence' }
            @{ Name = $depsName;   Label = 'Dependencies (VCLibs, Windows App Runtime)' }
            @{ Name = $bundleName; Label = 'App Installer (winget)' }
        )
        $i = 0
        foreach ($f in $files) {
            $i++
            Write-Line ("  [{0}/{1}] {2}" -f $i, $files.Count, $f.Label) White
            $f.Path = Join-Path $work $f.Name
            Save-File $asset[$f.Name] $f.Path
            # Check the download against the SHA256 hash Microsoft publishes next to it.
            $hashName = [IO.Path]::GetFileNameWithoutExtension($f.Name) + '.txt'
            if ($asset[$hashName]) {
                $wc = New-Object Net.WebClient; $wc.Headers['User-Agent'] = 'wu'
                try { $want = ([string]$wc.DownloadString($asset[$hashName])).Trim() } finally { $wc.Dispose() }
                $got = (Get-FileHash $f.Path -Algorithm SHA256).Hash
                if ($want -notmatch '^[0-9A-Fa-f]{64}$') { throw "couldn't read the published hash for $($f.Name)" }
                if ($got -ne $want) { throw "$($f.Name) failed its SHA256 check, so it wasn't installed" }
                Write-Line '        SHA256 matches the published hash' DarkGray
            }
        }

        Add-Type -AssemblyName System.IO.Compression.FileSystem
        [IO.Compression.ZipFile]::ExtractToDirectory((Join-Path $work $depsName), (Join-Path $work 'deps'))
        $deps = @(Get-ChildItem (Join-Path $work "deps\$arch") -Filter *.appx | ForEach-Object FullName)
        if (-not $deps) { throw "the dependencies download has nothing for $arch" }
        $bundle = Join-Path $work $bundleName
        $lic = Join-Path $work $licName

        Write-Line
        Write-Line '  Installing for all users (provisioning) - this can take a minute or two...' White
        $sw = [Diagnostics.Stopwatch]::StartNew()
        $null = Add-AppxProvisionedPackage -Online -PackagePath $bundle -DependencyPackagePath $deps -LicensePath $lic
        Write-Line ("        done ({0})" -f (Format-Elapsed $sw.Elapsed)) Green
        Write-Line '  Registering for you...' White
        $sw.Restart()
        try {
            Add-AppxPackage -Path $bundle -DependencyPath $deps -ForceApplicationShutdown
            Write-Line ("        done ({0})" -f (Format-Elapsed $sw.Elapsed)) Green
        } catch {
            # 0x80073D06: an equal or newer version is already registered, which is fine.
            if ($_.Exception.HResult -ne -2147009274 -and "$($_.Exception.Message)" -notmatch '0x80073D06') { throw }
            Write-Line '        already registered' Green
        }

        # winget runs from %LOCALAPPDATA%\Microsoft\WindowsApps; make sure that's on your PATH.
        $appsDir = Split-Path $wgExe
        $userPath = [Environment]::GetEnvironmentVariable('Path', 'User')
        if (-not (($userPath -split ';') -contains $appsDir) -and -not (($userPath -split ';') -contains '%USERPROFILE%\AppData\Local\Microsoft\WindowsApps')) {
            [Environment]::SetEnvironmentVariable('Path', (($userPath.TrimEnd(';'), $appsDir) -join ';').TrimStart(';'), 'User')
            Write-Line '        added winget to your PATH (new windows will find it)' DarkGray
        }

        $sw.Restart(); $nowVer = $null
        while (-not ($nowVer = Get-WingetVersion) -and $sw.Elapsed.TotalSeconds -lt 30) { Start-Sleep -Milliseconds 500 }
        if ($nowVer) { $results += [pscustomobject]@{ Ok = $true; Text = "winget v$nowVer is ready" } }
        else { $results += [pscustomobject]@{ Ok = $false; Text = 'winget was installed but does not run yet: sign out and back in, then try winget again' } }
    } catch {
        $msg = $_.Exception.Message
        if ($msg -match '0x80073CF3|0x80073D19') { $msg += ' (a newer version of one of its parts is already installed, or the package needs a newer Windows build)' }
        $results += [pscustomobject]@{ Ok = $false; Text = "winget: $msg" }
        Write-Line ("        FAILED  {0}" -f $msg) Red
    } finally {
        if (Test-Path $work) { try { [IO.Directory]::Delete($work, $true) } catch { } }
    }
    Write-Line
}

# ---------------------------------------------------------------- Microsoft Store
if ($needStore) {
    Write-Line '  MICROSOFT STORE' Cyan
    if ($isServer) {
        Write-Line '  Microsoft doesn''t officially support the Store on Windows Server, so this may not work.' Yellow
        Write-Line '  winget works without it.' DarkGray
    }
    $ver = $null
    $swAll = [Diagnostics.Stopwatch]::StartNew()

    # 1. winget, straight from the Store's catalogue (9WZDNCRFJBMP is the Microsoft Store app).
    #    It shows its own progress and fails with a real error instead of leaving us guessing.
    if (Get-WingetVersion) {
        Write-Line '  [1/2] Installing the Store with winget (from the msstore catalogue)' White
        $wgCode = $null
        try {
            & $wgExe install --id 9WZDNCRFJBMP --source msstore --exact --silent --accept-package-agreements --accept-source-agreements --disable-interactivity
            $wgCode = $LASTEXITCODE
        } catch { $wgCode = -1; Write-Line ("        winget couldn't run: {0}" -f $_.Exception.Message) Yellow }
        # The package can take a few seconds to register after winget finishes.
        $sw = [Diagnostics.Stopwatch]::StartNew()
        while (-not ($ver = Get-StoreVersion) -and $sw.Elapsed.TotalSeconds -lt 20) { Start-Sleep -Milliseconds 500 }
        if (-not $ver) { Write-Line ("        winget didn't install it (exit code 0x{0:X8})" -f [uint32]([int64]$wgCode -band 0xFFFFFFFFL)) Yellow }
    }
    # 0x803FB104: the msstore catalogue won't offer its Store build to this Windows (seen on
    # Server 2022). wsreset -i can still install the Store there, so carry on to step 2.
    if (-not $ver -and $null -ne $wgCode -and (([int64]$wgCode -band 0xFFFFFFFFL) -eq 0x803FB104L)) {
        Write-Line "        winget's Store catalogue doesn't offer it for this Windows - trying Windows' own installer instead" DarkGray
    }

    # 2. Windows' own "wsreset -i": hands the job to a background service, which gives no progress
    #    or error, so all we can do is watch for the Store to appear. Kept short: on Server it
    #    often accepts the request and never installs anything.
    if (-not $ver) {
        $wsreset = Join-Path $env:SystemRoot 'System32\WSReset.exe'
        $limit = if ($isServer) { 3 } else { 5 }
        if (-not (Test-Path $wsreset)) {
            Write-Line "  [2/2] This edition doesn't include WSReset, so there's no other way to try." Yellow
        } else {
            Write-Line ("  [2/2] Asking Windows to install the Store in the background (wsreset -i), up to {0} minutes" -f $limit) White
            Start-Process $wsreset -ArgumentList '-i' -WindowStyle Hidden
            $sw = [Diagnostics.Stopwatch]::StartNew(); $k = 0
            while (-not ($ver = Get-StoreVersion) -and $sw.Elapsed.TotalMinutes -lt $limit) {
                for ($t = 0; $t -lt 20; $t++) {
                    Write-Status ("  {0} Waiting for Windows to install the Store  {1}  (up to {2} minutes)" -f $spin[$k++ % 4], (Format-Elapsed $sw.Elapsed), $limit)
                    Start-Sleep -Milliseconds 250
                }
            }
            Write-Status ''
            Write-Host "`r" -NoNewline
            if (-not $ver) { Write-Line ("        Windows didn't install it within {0} minutes" -f $limit) Yellow }
        }
    }

    if ($ver) {
        Write-Line ("  Microsoft Store {0} installed ({1})" -f $ver, (Format-Elapsed $swAll.Elapsed)) Green
        $results += [pscustomobject]@{ Ok = $true; Text = "Microsoft Store $ver is installed" }
    } else {
        if ($isServer) {
            # Not a failure on Server: the Store app isn't offered there, and winget (msstore source
            # included) and option 3's Store app updates work without it.
            Write-Line "  The Store app wasn't installed - that's normal on Windows Server." Yellow
            $results += [pscustomobject]@{ Ok = $true; Note = $true; Text = "Microsoft Store app not installed - optional on Windows Server: winget and option 3 (Store app updates) work without it" }
        } else {
            Write-Line "  The Store wasn't installed." Red
            $results += [pscustomobject]@{ Ok = $false; Text = "Microsoft Store wasn't installed. Install the latest Windows updates (option 1), restart, and run this again" }
        }
    }
    Write-Line
}

Write-Line '  SUMMARY' Cyan
foreach ($r in $results) {
    if ($r.Note) { Write-Line ("  NOTE    {0}" -f $r.Text) Yellow }
    elseif ($r.Ok) { Write-Line ("  OK      {0}" -f $r.Text) Green } else { Write-Line ("  FAILED  {0}" -f $r.Text) Red }
}
Write-Line
if (@($results | Where-Object { -not $_.Ok }).Count) { exit 1 }
'@
        $helpers = foreach ($f in 'Write-Line', 'Get-ConsoleWidth', 'Format-Size', 'Format-Elapsed', 'Limit-Text', 'Write-Status', 'Get-Bar') {
            "function $f {`n$((Get-Item "function:$f").Definition)`n}"
        }
        $text = "`$FULL = [string][char]0x2588; `$LIGHT = [string][char]0x2591; `$spin = '|', '/', '-', '\'`n" +
                ($helpers -join "`n") + "`n" + $body
        $tmp = Join-Path $env:TEMP 'wu-appinstaller.ps1'
        [IO.File]::WriteAllText($tmp, $text, (New-Object System.Text.UTF8Encoding $true))
        $null = Start-WindowsPowerShell @('-NoProfile', '-ExecutionPolicy', 'Bypass', '-File', "`"$tmp`"")
        Remove-Item $tmp -ErrorAction SilentlyContinue
        # winget may be new: let this window find it straight away.
        $apps = Join-Path $env:LOCALAPPDATA 'Microsoft\WindowsApps'
        if ((Test-Path (Join-Path $apps 'winget.exe')) -and -not (($env:Path -split ';') -contains $apps)) { $env:Path = $env:Path.TrimEnd(';') + ';' + $apps }
    }   # end Invoke-AppInstallerPart

    # ================================================================ 15. DEBLOAT EDGE
    # Microsoft Edge's own policies (HKLM\SOFTWARE\Policies\Microsoft\Edge, for every user), the
    # documented way to switch features off: Edge enforces them and updates don't turn them back on.
    # Edge opens to a plain new tab page with just the search box: no news, background image or
    # quick links. Edge then says "Your browser is managed by your organization", which is
    # normal whenever policies are set. An undo .reg file is saved to Documents first.
    $edgePolicyKey = 'HKLM:\SOFTWARE\Policies\Microsoft\Edge'
    function Invoke-EdgeDebloat {
        $policies = @(
            # Start-up and new tab page: just the search box.
            ,@('RestoreOnStartup', 5, 'Open a new tab page at start-up')
            ,@('NewTabPageContentEnabled', 0, 'No Microsoft News or content feed on new tabs')
            ,@('NewTabPageAllowedBackgroundTypes', 3, 'No background image on new tabs')
            ,@('NewTabPageQuickLinksEnabled', 0, 'No quick links (sponsored sites) on new tabs')
            ,@('NewTabPageHideDefaultTopSites', 1, 'Hide the default top sites')
            ,@('NewTabPageAppLauncherEnabled', 0, 'No app launcher button on new tabs')
            ,@('NewTabPageBingChatEnabled', 0, 'No Copilot/Bing chat in the new tab search box')
            # Microsoft extras.
            ,@('HubsSidebarEnabled', 0, 'No sidebar (Copilot, Shopping, Tools)')
            ,@('Microsoft365CopilotChatIconEnabled', 0, 'No Copilot button in the toolbar')
            ,@('EdgeShoppingAssistantEnabled', 0, 'No shopping coupons and price comparisons')
            ,@('ShowMicrosoftRewards', 0, 'No Microsoft Rewards')
            ,@('EdgeCollectionsEnabled', 0, 'No Collections')
            ,@('EdgeFollowEnabled', 0, 'No "Follow creators"')
            ,@('EdgeEDropEnabled', 0, 'No Drop (file sharing between devices)')
            ,@('QuickSearchShowMiniMenu', 0, 'No mini menu when you select text')
            ,@('WebWidgetAllowed', 0, 'No Edge bar search widget on the desktop')
            # Nagging and tracking.
            ,@('HideFirstRunExperience', 1, 'Skip the first-run setup pages')
            ,@('ShowRecommendationsEnabled', 0, 'No feature recommendations or pop-ups')
            ,@('SpotlightExperiencesAndRecommendationsEnabled', 0, 'No Microsoft promotions')
            ,@('PromotionalTabsEnabled', 0, 'No promotional tabs')
            ,@('DefaultBrowserSettingsCampaignEnabled', 0, 'No "make Edge your default browser" prompts')
            ,@('PersonalizationReportingEnabled', 0, 'Don''t use browsing for ads and personalisation')
            ,@('UserFeedbackAllowed', 0, 'No feedback prompts')
            ,@('DiagnosticData', 0, 'Send only required diagnostic data')
            # Not running when closed.
            ,@('StartupBoostEnabled', 0, 'No Startup Boost (Edge preloading when Windows starts)')
            ,@('BackgroundModeEnabled', 0, 'Don''t keep running in the background after closing')
        )

        Write-Heading 'DEBLOAT MICROSOFT EDGE'
        Write-Line '  Edge will open to a plain new tab page with just the search box: no news, background' Gray
        Write-Line '  image, quick links or Copilot. It also turns off:' Gray
        Write-Line '  - the sidebar, Copilot button, shopping, Rewards, Collections, Follow, Drop and the Edge bar' Gray
        Write-Line '  - promotions, "make Edge your default" prompts, first-run pages and feedback prompts' Gray
        Write-Line '  - ads personalisation (only required diagnostic data is sent)' Gray
        Write-Line '  - Startup Boost and running in the background after you close Edge' Gray
        Write-Line
        Write-Line ("  {0} Edge policies for every user on this PC. An undo file is saved first." -f $policies.Count) DarkGray
        Write-Line '  Edge will then show "Your browser is managed by your organization". That''s normal with policies.' DarkGray
        Write-Line
        $ans = Read-Host '  Debloat Edge? [Y/n]'
        Write-Line
        if ($ans -match '^\s*(n|no|q)') { Write-Line '  Nothing changed.' Gray; Write-Line; return }

        # Undo file: puts each policy back as it was (or removes it if it wasn't set).
        $docs = [Environment]::GetFolderPath('MyDocuments')
        if (-not $docs -or -not (Test-Path $docs)) { $docs = $env:USERPROFILE }
        $undo = Join-Path $docs ('wu-edge-undo-{0}.reg' -f (Get-Date -Format 'yyyyMMdd-HHmmss'))
        $item = Get-Item -LiteralPath $edgePolicyKey -ErrorAction SilentlyContinue
        $lines = New-Object System.Collections.Generic.List[string]
        $lines.Add('Windows Registry Editor Version 5.00')
        $lines.Add('')
        $lines.Add("; Undo for wu option 15 (Debloat Microsoft Edge), made $(Get-Date -Format 'yyyy-MM-dd HH:mm'). Double-click to restore, then restart Edge.")
        $lines.Add('')
        $lines.Add('[' + ($edgePolicyKey -replace '^HKLM:', 'HKEY_LOCAL_MACHINE') + ']')
        foreach ($p in $policies) {
            $old = if ($item) { $item.GetValue($p[0], $null) } else { $null }
            if ($null -eq $old) { $lines.Add(('"{0}"=-' -f $p[0])) }
            elseif ($item.GetValueKind($p[0]) -eq 'DWord') { $lines.Add(('"{0}"=dword:{1:x8}' -f $p[0], [uint32]([int64]$old -band 0xFFFFFFFFL))) }
            else { $lines.Add(('; {0} had a value type this undo file can''t hold, so it''s not restored' -f $p[0])) }
        }
        try {
            [IO.File]::WriteAllText($undo, (($lines -join "`r`n") + "`r`n"), [Text.Encoding]::Unicode)
            Write-Line ("  Undo file: {0}" -f $undo) DarkGray
        } catch {
            Write-Line ("  Couldn't save the undo file ({0}), so nothing was changed." -f $_.Exception.Message) Red
            Write-Line; return
        }

        $ok = 0; $failed = @()
        try { if (-not (Test-Path $edgePolicyKey)) { $null = New-Item $edgePolicyKey -Force -ErrorAction Stop } }
        catch { Write-Line ("  Couldn't create the Edge policy key: {0}" -f $_.Exception.Message) Red; Write-Line; return }
        foreach ($p in $policies) {
            try {
                New-ItemProperty -LiteralPath $edgePolicyKey -Name $p[0] -Value $p[1] -PropertyType DWord -Force -ErrorAction Stop | Out-Null
                $ok++
                Write-Line ('  OK      {0}' -f $p[2]) Green
            } catch {
                $failed += $p[0]
                Write-Line ('  FAILED  {0}: {1}' -f $p[2], $_.Exception.Message) Red
            }
        }
        Write-Line
        Write-Line ("  {0} of {1} Edge settings applied." -f $ok, $policies.Count) $(if ($failed.Count) { 'Yellow' } else { 'Green' })

        # Edge reads policies when it starts, so offer to close it.
        $running = @(Get-Process msedge -ErrorAction SilentlyContinue)
        if ($running.Count) {
            $a = Read-Host '  Edge is open. Close it now so the changes apply when you reopen it? Unsaved form data is lost. [Y/n]'
            if ($a -notmatch '^\s*(n|no|q)') {
                $running | Stop-Process -Force -ErrorAction SilentlyContinue
                Write-Line '  Edge closed. Open it again to see the clean start page.' Green
            } else {
                Write-Line '  Close and reopen Edge to see the changes.' DarkGray
            }
        } else {
            Write-Line '  Open Edge to see the clean start page.' DarkGray
        }
        Write-Line '  To check: type  edge://policy  in Edge''s address bar. To undo: double-click the undo file, then restart Edge.' DarkGray
        Write-Line
    }

    # ================================================================ 16. ADMIN TERMINAL SHORTCUT
    # Puts a "Terminal (Admin)" shortcut on your desktop and in your Start menu. It runs
    # wt.exe with the shortcut's "Run as administrator" box ticked (a flag in the .lnk file),
    # so each launch asks UAC once and opens Terminal elevated.
    # The shortcut is plain wt.exe (the alias in %LOCALAPPDATA%\Microsoft\WindowsApps, which stays put when
    # Terminal updates) with "Run as administrator" ticked. Its icon is a copy kept in %ProgramData%\wu:
    # an icon path inside the Terminal package has the version in it, so every update turned it white.
    # (A shortcut to the app entry, shell:AppsFolder\<app ID>, was tried in a831bf4 and didn't open.)
    function Save-TerminalIcon([string]$Path) {
        # Terminal's package folder, from the AppModel registry, not Get-AppxPackage: in PowerShell 7 the
        # Appx module can fail to load at all (0x80131539), which no -ErrorAction can catch.
        $repo = 'HKCU:\Software\Classes\Local Settings\Software\Microsoft\Windows\CurrentVersion\AppModel\Repository\Packages'
        $root = Get-ChildItem -LiteralPath $repo -ErrorAction Stop |
            Where-Object { $_.PSChildName -like 'Microsoft.WindowsTerminal_*__8wekyb3d8bbwe' } |
            Sort-Object { try { [version]($_.PSChildName.Split('_')[1]) } catch { [version]'0.0' } } -Descending |
            ForEach-Object { $_.GetValue('PackageRootFolder') } |
            Where-Object { $_ -and (Test-Path -LiteralPath $_) } | Select-Object -First 1
        if (-not $root) { throw "Terminal's package folder wasn't found" }
        # An .ico is a small table followed by the pictures, which can be PNGs as they are.
        $pics = @(foreach ($size in 16, 24, 32, 48, 256) {
            $png = Join-Path $root "Images\Square44x44Logo.targetsize-${size}_altform-unplated.png"
            if (-not (Test-Path -LiteralPath $png)) { $png = Join-Path $root "Images\Square44x44Logo.targetsize-$size.png" }
            if (Test-Path -LiteralPath $png) { [pscustomobject]@{ Size = $size; Data = [IO.File]::ReadAllBytes($png) } }
        })
        if (-not $pics.Count) { throw "Terminal's icon pictures weren't found" }
        $null = New-Item -ItemType Directory -Path (Split-Path $Path) -Force
        $ms = New-Object IO.MemoryStream; $bw = New-Object IO.BinaryWriter $ms
        $bw.Write([uint16]0); $bw.Write([uint16]1); $bw.Write([uint16]$pics.Count)
        $offset = 6 + 16 * $pics.Count
        foreach ($pic in $pics) {
            $dim = [byte]($pic.Size % 256)   # 256 is written as 0
            $bw.Write($dim); $bw.Write($dim); $bw.Write([byte]0); $bw.Write([byte]0)
            $bw.Write([uint16]1); $bw.Write([uint16]32)
            $bw.Write([uint32]$pic.Data.Length); $bw.Write([uint32]$offset)
            $offset += $pic.Data.Length
        }
        foreach ($pic in $pics) { $bw.Write([byte[]]$pic.Data) }
        $bw.Flush(); [IO.File]::WriteAllBytes($Path, $ms.ToArray()); $bw.Dispose()
    }
    function Install-AdminTerminalShortcut {
        Write-Heading 'TERMINAL (ADMIN) SHORTCUT'
        # The alias first: inside a Terminal window, looking up wt.exe can find the versioned folder's copy.
        $wtPath = Join-Path $env:LOCALAPPDATA 'Microsoft\WindowsApps\wt.exe'
        if (-not (Test-Path -LiteralPath $wtPath)) {
            $wt = Get-Command wt.exe -ErrorAction SilentlyContinue | Select-Object -First 1
            $wtPath = if ($wt) { $wt.Source } else { $null }
        }
        if (-not $wtPath) {
            Write-Line '  Windows Terminal is not installed, so there is nothing to make a shortcut to.' Red
            Write-Line '  Option 4 installs it, or get it from the Microsoft Store.' DarkGray
            Write-Line; return
        }
        $icon = Join-Path $env:ProgramData 'wu\terminal.ico'
        try { Save-TerminalIcon $icon }
        catch {
            Write-Line ("  Icon: {0}" -f $_.Exception.Message) Yellow
            if (-not (Test-Path -LiteralPath $icon)) { $icon = Join-Path $env:SystemRoot 'System32\cmd.exe' }
        }

        $places = @(
            @{ Name = 'Desktop';    Dir = [Environment]::GetFolderPath('Desktop') }
            @{ Name = 'Start menu'; Dir = [Environment]::GetFolderPath('Programs') }
        )
        $shell = New-Object -ComObject WScript.Shell
        foreach ($p in $places) {
            try {
                if (-not $p.Dir) { throw 'folder not found' }
                $lnk = Join-Path $p.Dir 'Terminal (Admin).lnk'
                # Start afresh: opening an existing shortcut would keep parts of the old one.
                if (Test-Path -LiteralPath $lnk) { Remove-Item -LiteralPath $lnk -Force }
                $sc = $shell.CreateShortcut($lnk)
                $sc.TargetPath = $wtPath
                $sc.WorkingDirectory = $env:USERPROFILE
                $sc.IconLocation = "$icon,0"
                $sc.Description = 'Windows Terminal as administrator'
                $sc.Save()
                # Byte 0x15 holds link flags; 0x20 there is "Run as administrator".
                $bytes = [IO.File]::ReadAllBytes($lnk)
                $bytes[0x15] = $bytes[0x15] -bor 0x20
                [IO.File]::WriteAllBytes($lnk, $bytes)
                Write-Line ("  OK      {0,-11} {1}" -f $p.Name, $lnk) Green
            } catch {
                Write-Line ("  FAILED  {0,-11} {1}" -f $p.Name, $_.Exception.Message) Red
            }
        }
        [void][Runtime.InteropServices.Marshal]::ReleaseComObject($shell)
        Write-Line
        Write-Line '  Double-click "Terminal (Admin)" and say Yes to the UAC prompt to open Terminal as administrator.' White
        Write-Line '  To pin it: search Start for "Terminal (Admin)", right-click it and choose Pin to taskbar.' DarkGray
        Write-Line '  Running it again just replaces the shortcuts.' DarkGray
        Write-Line
    }

    # ================================================================ 9. SYSTEM INFORMATION
    # Andy's system information batch file, done natively: the same fields, labels, date
    # formats and edition naming, then copied to the clipboard. All in this process rather
    # than one powershell.exe per value, so it's quick.
    function Show-SystemInfo {
        Write-Heading 'SYSTEM INFORMATION'
        Write-Status '  Please wait.....'
        $na = 'Unknown'
        $cv = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -ErrorAction SilentlyContinue
        $build = "$($cv.CurrentBuild)"
        $displayVersion = if ($cv.DisplayVersion) { $cv.DisplayVersion } else { $cv.ReleaseId }
        $edition = "$($cv.EditionID)" -replace 'Server', ''
        if ($edition -eq 'IoTEnterpriseS') { $edition = 'LTSC IoTEnterpriseS' }
        elseif ($edition -eq 'ProfessionalWorkstation') { $edition = 'Pro Workstation' }
        $b = 0; [void][int]::TryParse($build, [ref]$b)
        $os = if ("$($cv.InstallationType)" -match 'Server') {
            if ($b -ge 26100) { "Windows Server 2025 $edition" } elseif ($b -ge 20348) { "Windows Server 2022 $edition" }
            elseif ($b -ge 17763) { "Windows Server 2019 $edition" } else { "Windows Server (Unknown Version) $edition" }
        } elseif ($b -ge 22000) { "Windows 11 $edition" } else { "Windows 10 $edition" }

        # IPv4 (fast .NET lookup), ranked so the LAN address wins: a gateway counts most, then a
        # private range (10.x, 172.16-31.x, 192.168.x). VPN adapters and Tailscale-style
        # addresses (100.64-100.127.x) come last, so they only show when there's nothing else.
        $ip = $na
        try {
            $cands = @()
            foreach ($nic in [Net.NetworkInformation.NetworkInterface]::GetAllNetworkInterfaces()) {
                if ($nic.OperationalStatus -ne 'Up' -or $nic.NetworkInterfaceType -eq 'Loopback') { continue }
                $props = $nic.GetIPProperties()
                $gw = @($props.GatewayAddresses | Where-Object { $_.Address.AddressFamily -eq 'InterNetwork' -and "$($_.Address)" -ne '0.0.0.0' }).Count
                $vpn = "$($nic.Name) $($nic.Description)" -match 'Tailscale|ZeroTier|WireGuard|OpenVPN|TAP-Windows|Wintun|VPN'
                foreach ($u in $props.UnicastAddresses) {
                    $a = "$($u.Address)"
                    if ($u.Address.AddressFamily -ne 'InterNetwork' -or $a -match '^(127\.|169\.254\.)') { continue }
                    $score = 0
                    if ($gw) { $score += 2 }
                    if ($a -match '^(10\.|192\.168\.|172\.(1[6-9]|2\d|3[01])\.)') { $score += 1 }
                    if ($a -match '^100\.(6[4-9]|[7-9]\d|1[01]\d|12[0-7])\.') { $score -= 4 }
                    if ($vpn) { $score -= 4 }
                    $cands += [pscustomobject]@{ Ip = $a; Score = $score; Order = $cands.Count }
                }
            }
            $best = $cands | Sort-Object @{ Expression = 'Score'; Descending = $true }, Order | Select-Object -First 1
            if ($best) { $ip = $best.Ip }
        } catch {}

        $osInfo = Get-CimInstance Win32_OperatingSystem -ErrorAction SilentlyContinue
        $installDate = if ($osInfo) { $osInfo.InstallDate.ToString('dd/MM/yyyy') } else { $na }
        $lastBoot = if ($osInfo) { $osInfo.LastBootUpTime.ToString('dd/MM/yyyy HH:mm:ss') } else { $na }
        $uptime = $na
        if ($osInfo) {
            $s = [math]::Floor((New-TimeSpan $osInfo.LastBootUpTime).TotalSeconds)
            $uptime = '{0}d {1}h {2}m {3}s' -f [math]::Floor($s / 86400), [math]::Floor(($s % 86400) / 3600), [math]::Floor(($s % 3600) / 60), ($s % 60)
        }
        $lastUpdate = $na
        try {
            $hf = Get-HotFix -ErrorAction Stop | Where-Object { $_.InstalledOn } | Sort-Object InstalledOn -Descending | Select-Object -First 1
            if ($hf) { $lastUpdate = $hf.InstalledOn.ToString('dd/MM/yyyy') }
        } catch {}

        $cpus = @(Get-CimInstance Win32_Processor -ErrorAction SilentlyContinue)
        $cpu = if ($cpus) { "$($cpus[0].Name)".Trim() } else { $na }
        $cpuCores = if ($cpus) { ($cpus | Measure-Object -Property NumberOfCores -Sum).Sum } else { $na }
        $cs = Get-CimInstance Win32_ComputerSystem -ErrorAction SilentlyContinue
        $ram = if ($cs) { [math]::Round($cs.TotalPhysicalMemory / 1GB) } else { $na }
        $disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'" -ErrorAction SilentlyContinue
        $cSize = if ($disk) { [math]::Round($disk.Size / 1GB, 2) } else { $na }
        $cFree = if ($disk) { [math]::Round($disk.FreeSpace / 1GB, 2) } else { $na }
        # A Remote Desktop session adds "Microsoft Remote Display Adapter", which can come first.
        # Real graphics win; Windows' stand-in adapters only show when there's nothing else.
        $vcs = @(Get-CimInstance Win32_VideoController -ErrorAction SilentlyContinue)
        $stand = 'Remote Display Adapter|Basic Display Adapter|Basic Render Driver|Indirect Display'
        $vc = @(@($vcs | Where-Object { "$($_.Name)" -notmatch $stand }) + $vcs) | Select-Object -First 1
        $gpu = if ($vc) { "$($vc.Name)".Trim() } else { $na }

        # VRAM from the display adapter's driver key (WMI caps it at 4 GB). Under 1 GB means
        # virtual or integrated graphics, so it's shown as Shared Memory.
        $gpuMem = $na
        try {
            $keys = @(Get-ChildItem 'HKLM:\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}' -ErrorAction SilentlyContinue |
                      Where-Object { $null -ne $_.GetValue('DriverDesc') })
            $key = @($keys | Where-Object { $_.GetValue('DriverDesc') -eq $gpu }) + $keys | Select-Object -First 1
            if ($key) {
                $mem = $key.GetValue('HardwareInformation.qwMemorySize')
                if (-not $mem) { $mem = $key.GetValue('HardwareInformation.MemorySize') }
                if ($mem -is [byte[]]) { $mem = if ($mem.Length -ge 8) { [BitConverter]::ToUInt64($mem, 0) } elseif ($mem.Length -ge 4) { [BitConverter]::ToUInt32($mem, 0) } else { $null } }
                if ($mem) {
                    $gb = [math]::Round([double]$mem / 1GB, 2)
                    $gpuMem = if ($gb -lt 1) { 'Shared Memory' } else { "$gb GB" }
                }
            }
        } catch {}

        Write-Status ''
        Write-Host "`r" -NoNewline
        $rows = [ordered]@{
            'Hostname'     = $env:COMPUTERNAME
            'IP Address'   = $ip
            'Edition'      = $os
            'Version'      = $displayVersion
            'Build'        = $build
            'Locale'       = [Globalization.CultureInfo]::CurrentCulture.Name
            'Installed'    = $installDate
            'Last Boot'    = $lastBoot
            'Uptime'       = $uptime
            'Last WU'      = $lastUpdate
            'CPU'          = $cpu
            'CPU Cores'    = $cpuCores
            'RAM'          = "$ram GB"
            'GPU'          = $gpu
            'GPU Memory'   = $gpuMem
            'C Drive Size' = "$cSize GB"
            'C Drive Free' = "$cFree GB"
        }
        $lines = foreach ($k in $rows.Keys) { '{0,-16}{1}' -f "$k`:", $rows[$k] }
        foreach ($k in $rows.Keys) {
            Write-Line ('  {0,-16}' -f "$k`:") White -NoNewline
            Write-Line "$($rows[$k])" Gray
        }
        Write-Line
        try {
            Set-Clipboard -Value ($lines -join "`r`n") -ErrorAction Stop
            Write-Line '  Results copied to clipboard.' Green
        } catch {
            Write-Line ("  Couldn't copy to the clipboard: {0}" -f $_.Exception.Message) Yellow
        }
        Write-Line
        # Hold the results on screen; the menu would otherwise scroll them away.
        Write-Line '  Press any key to return to the menu...' DarkGray
        try { $null = [Console]::ReadKey($true) } catch { $null = Read-Host }
        Write-Line
    }

    # ================================================================ WINDOWS TWEAKS
    # Andy's recommended customisations (from win10-viseffects2.reg), applied to the current user.
    # Left out of the original .reg: values that are Windows' own state rather than settings
    # (StartMenuInit, TaskbarStateLastRun, ReindexedProfile, ShellViewReentered,
    # TaskbarMigratedBrowserPin, Xaml\AllowFailFastOnAnyFailure) and Folder\Hidden\SHOWALL,
    # which only means something under HKLM. Where the .reg set a value twice, the last one is used.
    $tweakBase = 'HKCU:'
    function Invoke-TweaksPart {
        $adv = "$tweakBase\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced"
        $exp = "$tweakBase\Software\Microsoft\Windows\CurrentVersion\Explorer"
        $thisPc = '{20D04FE0-3AEA-1069-A2D8-08002B30309D}'
        $d = 'DWord'
        $tweaks = @(
            ,@("$exp\HideDesktopIcons\NewStartPanel", $thisPc, $d, 0)
            ,@("$exp\HideDesktopIcons\ClassicStartMenu", $thisPc, $d, 0)
            @($adv, 'Start_SearchFiles', $d, 2), @($adv, 'ServerAdminUI', $d, 0), @($adv, 'Hidden', $d, 2)
            @($adv, 'ShowCompColor', $d, 1), @($adv, 'HideFileExt', $d, 0), @($adv, 'DontPrettyPath', $d, 0)
            @($adv, 'ShowInfoTip', $d, 1), @($adv, 'HideIcons', $d, 0), @($adv, 'MapNetDrvBtn', $d, 0)
            @($adv, 'WebView', $d, 1), @($adv, 'Filter', $d, 0), @($adv, 'ShowSuperHidden', $d, 0)
            @($adv, 'SeparateProcess', $d, 1), @($adv, 'AutoCheckSelect', $d, 0), @($adv, 'IconsOnly', $d, 0)
            @($adv, 'ShowTypeOverlay', $d, 1), @($adv, 'ShowStatusBar', $d, 1), @($adv, 'StoreAppsOnTaskbar', $d, 1)
            @($adv, 'ListviewAlphaSelect', $d, 0), @($adv, 'ListviewShadow', $d, 1), @($adv, 'TaskbarAnimations', $d, 0)
            @($adv, 'MMTaskbarEnabled', $d, 0), @($adv, 'LaunchTo', $d, 1), @($adv, 'TaskbarSizeMove', $d, 1)
            @($adv, 'SharingWizardOn', $d, 0), @($adv, 'Start_TrackDocs', $d, 1), @($adv, 'ShowCortanaButton', $d, 0)
            @($adv, 'Start_TrackProgs', $d, 0), @($adv, 'ShowTaskViewButton', $d, 0)
            ,@("$adv\People", 'PeopleBand', $d, 0)
            ,@("$adv\People\ContactPanel", 'Microsoft.People_8wekyb3d8bbwe!x4c7a3b7dy2188y46d4ya362y19ac5a5805e5x', $d, 0)
            ,@("$adv\People\ContactPanel", 'Microsoft.SkypeApp_kzf8qxf38zg5c!App', $d, 0)
            ,@("$adv\People\ContactPanel", 'microsoft.windowscommunicationsapps_8wekyb3d8bbwe!microsoft.windowslive.mail', $d, 0)
            ,@("$exp\VisualEffects", 'VisualFXSetting', $d, 3)
            ,@("$tweakBase\Control Panel\Desktop", 'UserPreferencesMask', 'Binary', [byte[]](0x90, 0x32, 0x07, 0x80, 0x10, 0x02, 0x00, 0x00))
            ,@("$tweakBase\Control Panel\Desktop", 'DragFullWindows', 'String', '1')
            ,@("$tweakBase\Control Panel\Desktop\WindowMetrics", 'MinAnimate', 'String', '0')
            ,@($exp, 'ShellState', 'Binary', [byte[]](0x24, 0, 0, 0, 0x3E, 0x28, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0x01, 0, 0, 0, 0x13, 0, 0, 0, 0, 0, 0, 0, 0x72, 0, 0, 0))
            ,@("$tweakBase\Software\Microsoft\Windows\DWM", 'AlwaysHibernateThumbnails', $d, 0)
            ,@("$tweakBase\Software\Microsoft\Windows\DWM", 'EnableAeroPeek', $d, 0)
        )

        Write-Heading "APPLY WINDOWS TWEAKS"
        foreach ($l in @(
            'Show This PC on the desktop'
            'File Explorer: show file extensions, open to This PC, status bar, thumbnails,'
            '  hidden files stay hidden, separate process for folder windows, no sharing wizard'
            'Taskbar: hide Task View, Cortana and People, no animations, main display only'
            'Visual effects: custom - smooth fonts, shadows under windows and the mouse pointer,'
            '  window contents while dragging; no minimise/maximise animation, Aero Peek off')) {
            Write-Line "  $l" Gray
        }
        Write-Line
        Write-Line ("  {0} settings for your user account. An undo file is saved first." -f $tweaks.Count) DarkGray
        $ans = Read-Host '  Apply these tweaks? [Y/n]'
        $ans = if ($ans) { "$ans".Trim() } else { '' }
        Write-Line
        if ($ans -match '^n') { Write-Line '  Nothing changed.' Gray; Write-Line; return }

        # Undo file: puts back each value as it was (or removes it if it wasn't there).
        $docs = [Environment]::GetFolderPath('MyDocuments')
        if (-not $docs -or -not (Test-Path $docs)) { $docs = $env:USERPROFILE }
        $undo = Join-Path $docs ('wu-tweaks-undo-{0}.reg' -f (Get-Date -Format 'yyyyMMdd-HHmmss'))
        $lines = New-Object System.Collections.Generic.List[string]
        $lines.Add('Windows Registry Editor Version 5.00')
        $lines.Add('')
        $lines.Add("; Undo for wu option 11 (Apply Windows Tweaks), made $(Get-Date -Format 'yyyy-MM-dd HH:mm'). Double-click to restore.")
        $lastKey = $null
        foreach ($t in $tweaks) {
            $key, $name, $kind = $t[0], $t[1], $t[2]
            if ($key -ne $lastKey) {
                $regKey = $key -replace '^HKCU:', 'HKEY_CURRENT_USER'
                $lines.Add(''); $lines.Add("[$regKey]"); $lastKey = $key
            }
            $q = '"' + ($name -replace '\\', '\\' -replace '"', '\"') + '"'
            $item = Get-Item -LiteralPath $key -ErrorAction SilentlyContinue
            $old = if ($item) { $item.GetValue($name, $null, 'DoNotExpandEnvironmentNames') } else { $null }
            if ($null -eq $old) { $lines.Add("$q=-"); continue }
            switch ($item.GetValueKind($name)) {
                'DWord'  { $lines.Add(('{0}=dword:{1:x8}' -f $q, [uint32]([int64]$old -band 0xFFFFFFFFL))) }
                'String' { $lines.Add(('{0}="{1}"' -f $q, ($old -replace '\\', '\\' -replace '"', '\"'))) }
                'Binary' { $lines.Add(('{0}=hex:{1}' -f $q, (($old | ForEach-Object { '{0:x2}' -f $_ }) -join ','))) }
                default  { $lines.Add("; $name had a value type this undo file can't hold, so it's not restored") }
            }
        }
        [IO.File]::WriteAllText($undo, (($lines -join "`r`n") + "`r`n"), [Text.Encoding]::Unicode)
        Write-Line ("  Undo file: {0}" -f $undo) DarkGray
        New-WuRestorePoint 'wu: before Windows Tweaks' 12

        $ok = 0; $failed = @()
        foreach ($t in $tweaks) {
            $key, $name, $kind, $value = $t
            try {
                if (-not (Test-Path -LiteralPath $key)) { $null = New-Item -Path $key -Force }
                $null = New-ItemProperty -LiteralPath $key -Name $name -PropertyType $kind -Value $value -Force
                $ok++
            } catch { $failed += "$name ($($_.Exception.Message))" }
        }
        if ($failed) {
            Write-Line ("  Applied {0} of {1} settings. Failed:" -f $ok, $tweaks.Count) Yellow
            foreach ($f in $failed) { Write-Line "    $f" Red }
        } else {
            Write-Line ("  Applied all {0} settings." -f $ok) Green
        }
        Write-Line

        $ans = Read-Host '  Restart File Explorer now so the changes show (the taskbar blinks)? [Y/n]'
        $ans = if ($ans) { "$ans".Trim() } else { '' }
        if ($ans -notmatch '^n') {
            # Windows restarts Explorer by itself (as you, not as admin).
            Get-Process explorer -ErrorAction SilentlyContinue | Stop-Process -Force -ErrorAction SilentlyContinue
            $sw = [Diagnostics.Stopwatch]::StartNew()
            while (-not (Get-Process explorer -ErrorAction SilentlyContinue) -and $sw.Elapsed.TotalSeconds -lt 15) { Start-Sleep -Milliseconds 500 }
            if (Get-Process explorer -ErrorAction SilentlyContinue) { Write-Line '  File Explorer restarted.' Green }
            else { Write-Line "  File Explorer didn't come back: press Ctrl+Shift+Esc, choose Run new task, type explorer." Yellow }
        }
        Write-Line '  Sign out and back in for every visual effect to take effect.' Yellow
        Write-Line
    }

    # ================================================================ SHARED BITS FOR 6-8
    function Write-Heading([string]$Text) {
        Write-Line ("  {0}" -f $Text) Green
        Write-Line ('  ' + ('-' * ((Get-ConsoleWidth) - 4))) DarkGray
    }
    function Get-FreeSpace { try { [double]([IO.DriveInfo]::new($env:SystemDrive).AvailableFreeSpace) } catch { 0 } }

    # Runs a Windows tool (DISM, SFC) in this window so its own progress shows live.
    function Invoke-NativeTool([string]$Exe, [string[]]$ToolArgs) {
        $p = Start-Process -FilePath $Exe -ArgumentList $ToolArgs -NoNewWindow -PassThru
        $null = $p.Handle
        $p.WaitForExit()
        [int]$p.ExitCode
    }

    $dismText = @{
        '800F081F' = 'repair files not found - Windows Update could not supply them'
        '800F0906' = 'could not download repair files - check the internet connection'
        '800F0907' = 'a group policy blocks downloading repair files'
        '800F0950' = 'repair source not available'
        '80070005' = 'access denied - run as administrator'
        '80070057' = 'invalid parameter'
        '800F082F' = 'a restart is pending - restart Windows and try again'
    }
    function Format-DismCode([int]$code) {
        $hex = '{0:X8}' -f $code
        if ($dismText.ContainsKey($hex)) { "0x$hex ($($dismText[$hex]))" } else { "0x$hex" }
    }

    # ================================================================ 18. INSTALL ZED EDITOR
    # Installs (or updates) the Zed editor with winget, then gives it Andy's theme: OLED CGA when Windows
    # is in dark mode and One Light in light mode ("mode": "system"). OLED CGA is wu's own theme: pure
    # black everywhere with the CGA colours of Andy's Windows Terminal (option 4). It's kept in the zed
    # folder of the wu repo and copied to %APPDATA%\Zed\themes, where Zed loads user themes from. Zed's
    # settings are per account, so the theme goes to the account running wu. Zed applies it live.
    $zedThemeUrl  = 'https://andrewpayne68.github.io/wu/zed/oled-cga.json'
    $zedThemeFile = 'oled-cga.json'
    $zedThemeName = 'OLED CGA'
    $zedLightName = 'One Light'
    function Get-ZedInstall {
        $keys = 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
        $found = foreach ($k in $keys) {
            Get-ItemProperty $k -ErrorAction SilentlyContinue | Where-Object { "$($_.DisplayName)" -match '^Zed\b' -and $_.DisplayVersion }
        }
        $found | Sort-Object { try { [version]("$($_.DisplayVersion)" -replace '[^\d\.].*$', '') } catch { [version]'0.0' } } -Descending |
            Select-Object -First 1 | ForEach-Object { [pscustomobject]@{ Version = "$($_.DisplayVersion)"; Location = "$($_.InstallLocation)" } }
    }

    function Set-ZedTheme {
        $zdir = Join-Path $env:APPDATA 'Zed'
        $settings = Join-Path $zdir 'settings.json'
        try {
            # 1. The theme file (always the latest from the repo, so changes to the theme reach every PC).
            $themes = Join-Path $zdir 'themes'
            $null = New-Item -ItemType Directory -Path $themes -Force
            $tmp = Join-Path $env:TEMP 'wu-zed-theme.json'
            $wc = New-Object Net.WebClient; $wc.Headers['User-Agent'] = 'wu'
            try { $wc.DownloadFile($zedThemeUrl, $tmp) } finally { $wc.Dispose() }
            # Only put it in place if it really is the theme (not an error page).
            $json = Get-Content -LiteralPath $tmp -Raw -Encoding UTF8 | ConvertFrom-Json
            if (-not ($json.themes | Where-Object { $_.name -eq $zedThemeName })) { throw "the downloaded theme file has no '$zedThemeName' theme" }
            Move-Item -LiteralPath $tmp -Destination (Join-Path $themes $zedThemeFile) -Force
            Write-Line ("  Theme       {0} added to {1}" -f $zedThemeName, $themes) Green

            # 2. settings.json: "theme": { "mode": "system", "light": "One Light", "dark": "OLED CGA" }
            $want = [pscustomobject][ordered]@{ mode = 'system'; light = $zedLightName; dark = $zedThemeName }
            $raw = if (Test-Path -LiteralPath $settings) { [IO.File]::ReadAllText($settings) } else { '' }
            # Zed's settings allow // comments and trailing commas, which ConvertFrom-Json doesn't.
            $clean = (($raw -split "`r?`n") | Where-Object { $_ -notmatch '^\s*//' }) -join "`n"
            $clean = [regex]::Replace($clean, '(?s)/\*.*?\*/', '')
            $clean = [regex]::Replace($clean, ',(\s*[}\]])', '$1')
            if ($clean.Trim()) {
                try { $cfg = $clean | ConvertFrom-Json -ErrorAction Stop }
                catch {
                    Write-Line ("  Settings    couldn't read {0}, so it was left alone." -f $settings) Yellow
                    Write-Line ("              Set the theme in Zed: ctrl-k ctrl-t, then pick {0}." -f $zedThemeName) DarkGray
                    return
                }
            } else { $cfg = [pscustomobject]@{} }
            $now = if ($cfg.PSObject.Properties['theme']) { $cfg.theme } else { $null }
            if ($now -and $now.PSObject.Properties['mode'] -and $now.mode -eq 'system' -and $now.light -eq $zedLightName -and $now.dark -eq $zedThemeName) {
                Write-Line ("  Settings    already {0} (dark) / {1} (light)" -f $zedThemeName, $zedLightName) Green
                return
            }
            $null = New-Item -ItemType Directory -Path $zdir -Force
            if ($raw.Trim()) {
                $bak = $settings + '.bak-' + (Get-Date -Format 'yyyyMMdd-HHmmss')
                Copy-Item -LiteralPath $settings -Destination $bak -Force
            }
            $cfg | Add-Member -NotePropertyName theme -NotePropertyValue $want -Force
            [IO.File]::WriteAllText($settings, ($cfg | ConvertTo-Json -Depth 64), (New-Object Text.UTF8Encoding $false))
            Write-Line ("  Settings    theme set to {0} (dark) / {1} (light), following Windows" -f $zedThemeName, $zedLightName) Green
            if ($raw.Trim()) { Write-Line ("              old settings saved as {0}" -f (Split-Path $bak -Leaf)) DarkGray }
        } catch {
            Write-Line ("  Theme       couldn't be applied: {0}" -f $_.Exception.Message) Red
        } finally {
            Remove-Item -LiteralPath (Join-Path $env:TEMP 'wu-zed-theme.json') -Force -ErrorAction SilentlyContinue
        }
    }

    function Install-ZedEditor {
        Write-Heading 'INSTALL ZED EDITOR'
        $have = Get-ZedInstall
        Write-Line ('  {0,-11}' -f 'Installed') White -NoNewline
        Write-Line $(if ($have) { $have.Version } else { 'not installed' }) Gray
        Write-Line ('  {0,-11}' -f 'Theme') White -NoNewline
        Write-Line ("{0} (dark) / {1} (light)" -f $zedThemeName, $zedLightName) Gray
        Write-Line

        # winget: on the PATH, or the App Installer alias. None: offer option 10 first, as option 4 does.
        $wg = Get-Command winget.exe -ErrorAction SilentlyContinue | Select-Object -First 1 -ExpandProperty Source
        if (-not $wg) { $p = Join-Path $env:LOCALAPPDATA 'Microsoft\WindowsApps\winget.exe'; if (Test-Path $p) { $wg = $p } }
        if (-not $wg) {
            Write-Line "  winget isn't installed - option 10 can install it first:" Yellow
            Write-Line
            Invoke-AppInstallerPart
            $p = Join-Path $env:LOCALAPPDATA 'Microsoft\WindowsApps\winget.exe'
            if (Test-Path $p) { $wg = $p }
        }

        if ($have) {
            $a = Read-Host '  Zed is already installed. Check for an update with winget? [Y/n]'
            $go = "$a".Trim() -notmatch '^n'
        } else {
            $a = Read-Host '  Install Zed with winget? [Y/n]'
            $go = "$a".Trim() -notmatch '^n'
        }
        Write-Line
        if ($go -and -not $wg) {
            Write-Line '  winget still isn''t available, so Zed wasn''t installed.' Red
            if (-not $have) { Write-Line; return }
        } elseif ($go) {
            $verb = if ($have) { 'upgrade' } else { 'install' }
            $wgArgs = @($verb, '--id', 'ZedIndustries.Zed', '--exact', '--source', 'winget', '--accept-package-agreements', '--accept-source-agreements', '--disable-interactivity')
            Write-Line ("  winget {0} ZedIndustries.Zed" -f $verb) White
            # winget's own progress bar shows in this window.
            $p = Start-Process -FilePath $wg -ArgumentList $wgArgs -NoNewWindow -PassThru
            $null = $p.Handle
            $p.WaitForExit()
            $code = [int]$p.ExitCode
            $hex = '{0:X8}' -f $code
            if ($code -eq 0) {
                $now = Get-ZedInstall
                Write-Line ("  Zed {0} {1}" -f $(if ($now) { $now.Version } else { '' }), $(if ($have) { 'is up to date' } else { 'installed' })) Green
            } elseif ($have -and $hex -in '8A15002B', '8A150011') {
                Write-Line ("  Zed {0} is already the latest." -f $have.Version) Green
            } else {
                Write-Line ("  winget {0} FAILED: {1}" -f $verb, (Format-WingetCode $code)) Red
                if (-not $have -and -not (Get-ZedInstall)) { Write-Line; return }
            }
        } elseif (-not $have) {
            Write-Line '  Nothing installed.' DarkGray; Write-Line; return
        }
        Write-Line

        Set-ZedTheme
        Write-Line
        Write-Line '  Open Zed from the Start menu (or type  zed  in a new terminal).' White
        Write-Line '  To change the theme later in Zed: ctrl-k ctrl-t.' DarkGray
        Write-Line
    }

    # ================================================================ 13. ENABLE SSH
    # Turns on Windows' own OpenSSH Server so you can ssh into this PC: adds the optional feature
    # if it's missing (DISM, from Windows Update), starts sshd automatically with Windows, makes
    # sure the firewall lets port 22 in, and optionally makes PowerShell the shell you get.
    function Enable-SshServer {
        Write-Heading 'ENABLE SSH TO THIS COMPUTER'
        $sshDir = Join-Path $env:SystemRoot 'System32\OpenSSH'
        $sshd = Join-Path $sshDir 'sshd.exe'
        $ruleName = 'OpenSSH-Server-In-TCP'
        function Get-SshState {
            $svc = Get-Service sshd -ErrorAction SilentlyContinue
            $rule = Get-NetFirewallRule -Name $ruleName -ErrorAction SilentlyContinue
            $shell = (Get-ItemProperty 'HKLM:\SOFTWARE\OpenSSH' -Name DefaultShell -ErrorAction SilentlyContinue).DefaultShell
            [pscustomobject]@{
                Installed = [bool]$svc -and (Test-Path -LiteralPath $sshd)
                Service   = $svc
                Rule      = $rule
                Shell     = $shell
            }
        }
        # Firewall profiles are flags: Domain 1, Private 2, Public 4 (0 = Any). SSH is only let in on
        # Private and Domain networks, never Public ones such as cafe or hotel Wi-Fi.
        function Test-SshProfile($rule) { [int]$rule.Profile -eq 3 }
        function Format-SshProfile($rule) { if ([int]$rule.Profile -eq 0) { 'all' } else { "$($rule.Profile)".ToLower() -replace ',', ' and' } }
        function Show-SshState($s) {
            Write-Line ('  {0,-16}' -f 'OpenSSH Server') -NoNewline
            if ($s.Installed) { Write-Line 'installed' Green } else { Write-Line 'not installed' Yellow }
            if ($s.Service) {
                Write-Line ('  {0,-16}' -f 'sshd service') -NoNewline
                $ok = $s.Service.Status -eq 'Running' -and "$($s.Service.StartType)" -eq 'Automatic'
                Write-Line ('{0}, starts {1}' -f $s.Service.Status, "$($s.Service.StartType)".ToLower()) $(if ($ok) { 'Green' } else { 'Yellow' })
            }
            Write-Line ('  {0,-16}' -f 'Firewall') -NoNewline
            if (-not $s.Rule) { Write-Line 'no rule for port 22' Yellow }
            elseif ("$($s.Rule.Enabled)" -ne 'True') { Write-Line 'port 22 rule is turned off' Yellow }
            elseif (-not (Test-SshProfile $s.Rule)) { Write-Line ('port 22 allowed on {0} networks (should be private and domain only)' -f (Format-SshProfile $s.Rule)) Yellow }
            else { Write-Line 'port 22 allowed on private and domain networks' Green }
            Write-Line ('  {0,-16}' -f 'SSH shell') -NoNewline
            Write-Line $(if ($s.Shell) { $s.Shell } else { 'Command Prompt (Windows default)' }) Gray
        }

        $s = Get-SshState
        Show-SshState $s
        Write-Line
        $ready = $s.Installed -and $s.Service.Status -eq 'Running' -and "$($s.Service.StartType)" -eq 'Automatic' -and
                 $s.Rule -and "$($s.Rule.Enabled)" -eq 'True' -and (Test-SshProfile $s.Rule)
        if (-not $ready) {
            Write-Line '  This turns on Windows'' own OpenSSH Server, so other computers can connect with:  ssh user@thispc' White
            Write-Line '  It starts with Windows, and the firewall lets SSH (port 22) in. Sign in with your Windows password.' DarkGray
            Write-Line
            $a = Read-Host '  Enable SSH? [Y/n]'
            if ($a -match '^\s*(n|no|q)') { Write-Line '  SSH not changed.' DarkGray; Write-Line; return }
            Write-Line
        }

        # 1. The optional feature.
        if (-not $s.Installed) {
            Write-Line '  [1/3] Adding the OpenSSH Server feature (downloads from Windows Update, usually 1-5 minutes)' White
            $sw = [Diagnostics.Stopwatch]::StartNew()
            $rc = Invoke-NativeTool (Join-Path $env:SystemRoot 'System32\dism.exe') @('/Online', '/Add-Capability', '/CapabilityName:OpenSSH.Server~~~~0.0.1.0', '/NoRestart')
            Write-Line
            $s = Get-SshState
            if (-not $s.Installed) {
                Write-Line ("        Couldn't add OpenSSH Server  {0}" -f (Format-DismCode $rc)) Red
                Write-Line '        It comes from Windows Update. If this PC gets updates from WSUS, or is offline, Windows can''t download it.' Yellow
                Write-Line '        Settings > System > Optional features > View features > OpenSSH Server does the same thing.' Yellow
                Write-Line
                return
            }
            Write-Line ("        Added  ({0})" -f (Format-Elapsed $sw.Elapsed)) Green
        } elseif (-not $ready) {
            Write-Line '  [1/3] OpenSSH Server is already installed' Green
        }

        # 2. The service. Its first start also makes this PC's SSH host keys.
        if (-not $ready) {
            Write-Line '  [2/3] Starting the sshd service, and setting it to start with Windows' White
            try {
                Set-Service sshd -StartupType Automatic -ErrorAction Stop
                if ((Get-Service sshd).Status -ne 'Running') { Start-Service sshd -ErrorAction Stop }
                Write-Line '        Running' Green
            } catch {
                Write-Line ("        Couldn't start sshd: {0}" -f $_.Exception.Message) Red
                Write-Line '        Details: Event Viewer > Applications and Services Logs > OpenSSH > Operational' DarkGray
            }

            # 3. The firewall.
            Write-Line '  [3/3] Letting SSH (TCP port 22) through the firewall on private and domain networks' White
            try {
                $rule = Get-NetFirewallRule -Name $ruleName -ErrorAction SilentlyContinue
                if (-not $rule) {
                    $null = New-NetFirewallRule -Name $ruleName -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound `
                        -Protocol TCP -Action Allow -LocalPort 22 -Profile Domain, Private -Program (Join-Path $sshDir 'sshd.exe') -ErrorAction Stop
                    Write-Line '        Rule added for private and domain networks' Green
                } elseif ("$($rule.Enabled)" -eq 'True' -and (Test-SshProfile $rule)) {
                    Write-Line '        Already allowed on private and domain networks' Green
                } else {
                    $was = Format-SshProfile $rule
                    Set-NetFirewallRule -Name $ruleName -Enabled True -Profile Domain, Private -ErrorAction Stop
                    if ("$($rule.Enabled)" -ne 'True') { Write-Line '        Rule turned on for private and domain networks' Green }
                    else { Write-Line ("        Rule changed from {0} networks to private and domain only" -f $was) Green }
                }
            } catch {
                Write-Line ("        Couldn't change the firewall: {0}" -f $_.Exception.Message) Red
            }
            Write-Line
        } else {
            Write-Line '  SSH is already on.' Green
            Write-Line
        }

        # Optional: PowerShell instead of Command Prompt when you connect.
        $pwsh = Get-Command pwsh.exe -ErrorAction SilentlyContinue | Select-Object -First 1
        $want = if ($pwsh) { $pwsh.Source } else { Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe' }
        $s = Get-SshState
        if ($s.Shell -ne $want) {
            $name = if ($pwsh) { 'PowerShell 7' } else { 'Windows PowerShell' }
            $a = Read-Host ("  Give SSH sessions {0} instead of Command Prompt? [Y/n]" -f $name)
            if ($a -notmatch '^\s*(n|no|q)') {
                try {
                    if (-not (Test-Path 'HKLM:\SOFTWARE\OpenSSH')) { $null = New-Item 'HKLM:\SOFTWARE\OpenSSH' -Force }
                    New-ItemProperty 'HKLM:\SOFTWARE\OpenSSH' -Name DefaultShell -Value $want -PropertyType String -Force | Out-Null
                    Write-Line ("        New SSH sessions open in {0}" -f $name) Green
                } catch {
                    Write-Line ("        Couldn't set the shell: {0}" -f $_.Exception.Message) Red
                }
            }
            Write-Line
        }

        # How to connect.
        $s = Get-SshState
        Show-SshState $s
        Write-Line
        $ips = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction SilentlyContinue |
                 Where-Object { $_.IPAddress -notmatch '^(127\.|169\.254\.)' } |
                 Sort-Object InterfaceMetric | Select-Object -ExpandProperty IPAddress -Unique)
        $user = $env:USERNAME
        Write-Line '  Connect from another computer with:' White
        Write-Line ("      ssh {0}@{1}" -f $user, $env:COMPUTERNAME) Cyan
        foreach ($ip in $ips) { Write-Line ("      ssh {0}@{1}" -f $user, $ip) Cyan }
        Write-Line '  Use your Windows password (not your PIN). For a Microsoft account, that''s the account''s password.' DarkGray
        $public = @(Get-NetConnectionProfile -ErrorAction SilentlyContinue | Where-Object { "$($_.NetworkCategory)" -eq 'Public' })
        if ($public.Count -and $s.Rule -and [int]$s.Rule.Profile -ne 0 -and -not ([int]$s.Rule.Profile -band 4)) {
            Write-Line ("  Note: {0} is set as a Public network, where the firewall blocks SSH. Set it to Private in Settings > Network." -f $public[0].Name) Yellow
        }
        Write-Line '  Keys instead of a password: for admin accounts, put the public key in' DarkGray
        Write-Line ("  {0}\ssh\administrators_authorized_keys" -f $env:ProgramData) DarkGray
        Write-Line
    }

    # ================================================================ 14. ENABLE RDP
    # Turns on Remote Desktop (the same switch as Settings > System > Remote Desktop), keeps
    # Network Level Authentication on, and lets RDP through the firewall on Private and Domain
    # networks only, like option 13. Windows Home can't accept Remote Desktop connections.
    function Enable-RdpServer {
        Write-Heading 'ENABLE RDP CONNECTIONS TO THIS COMPUTER'
        $tsKey  = 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server'
        $tcpKey = "$tsKey\WinStations\RDP-Tcp"
        $polKey = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services'
        $ruleNames = 'RemoteDesktop-UserMode-In-TCP', 'RemoteDesktop-UserMode-In-UDP'

        $edition = (Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -ErrorAction SilentlyContinue).EditionID
        if ($edition -like 'Core*') {
            Write-Line ("  This PC runs Windows Home ({0}), which can't accept Remote Desktop connections." -f $edition) Yellow
            Write-Line '  It can still connect out to other PCs. Option 13 (SSH) works on Home, or upgrade to Pro' DarkGray
            Write-Line '  in Settings > System > Activation.' DarkGray
            Write-Line
            return
        }

        # Firewall profiles are flags: Domain 1, Private 2, Public 4 (0 = Any).
        function Format-RdpProfile($rule) { if ([int]$rule.Profile -eq 0) { 'all' } else { "$($rule.Profile)".ToLower() -replace ',', ' and' } }
        function Get-RdpState {
            $ts  = Get-ItemProperty $tsKey -ErrorAction SilentlyContinue
            $tcp = Get-ItemProperty $tcpKey -ErrorAction SilentlyContinue
            $pol = Get-ItemProperty $polKey -ErrorAction SilentlyContinue
            $rules = @(Get-NetFirewallRule -Name $ruleNames -ErrorAction SilentlyContinue)
            [pscustomobject]@{
                On       = $ts -and $ts.fDenyTSConnections -eq 0
                Nla      = $tcp -and $tcp.UserAuthentication -eq 1
                Port     = if ($tcp -and $tcp.PortNumber) { [int]$tcp.PortNumber } else { 3389 }
                PolicyOff = $pol -and $pol.fDenyTSConnections -eq 1
                Service  = Get-Service TermService -ErrorAction SilentlyContinue
                Rules    = $rules
                RulesOk  = $rules.Count -gt 0 -and -not @($rules | Where-Object { "$($_.Enabled)" -ne 'True' -or [int]$_.Profile -ne 3 }).Count
            }
        }
        function Show-RdpState($s) {
            Write-Line ('  {0,-16}' -f 'Remote Desktop') -NoNewline
            if ($s.On) { Write-Line 'on' Green } else { Write-Line 'off' Yellow }
            Write-Line ('  {0,-16}' -f 'Sign-in check') -NoNewline
            if ($s.Nla) { Write-Line 'Network Level Authentication on' Green } else { Write-Line 'Network Level Authentication off (less safe)' Yellow }
            if ($s.Service) {
                Write-Line ('  {0,-16}' -f 'Service') -NoNewline
                $bad = "$($s.Service.StartType)" -eq 'Disabled'
                Write-Line ('Remote Desktop Services {0}, starts {1}' -f $s.Service.Status, "$($s.Service.StartType)".ToLower()) $(if ($bad) { 'Yellow' } else { 'Green' })
            }
            Write-Line ('  {0,-16}' -f 'Firewall') -NoNewline
            if (-not $s.Rules.Count) { Write-Line ('no Remote Desktop rule for port {0}' -f $s.Port) Yellow }
            elseif ($s.RulesOk) { Write-Line ('port {0} allowed on private and domain networks' -f $s.Port) Green }
            elseif (@($s.Rules | Where-Object { "$($_.Enabled)" -ne 'True' }).Count) { Write-Line ('port {0} rules are turned off' -f $s.Port) Yellow }
            else { Write-Line ('port {0} allowed on {1} networks (should be private and domain only)' -f $s.Port, (Format-RdpProfile $s.Rules[0])) Yellow }
            if ($s.Port -ne 3389) { Write-Line ('  {0,-16}port {1} (not the usual 3389)' -f 'Port', $s.Port) Gray }
        }

        $s = Get-RdpState
        Show-RdpState $s
        Write-Line
        if ($s.PolicyOff) {
            Write-Line '  A Group Policy turns Remote Desktop off on this PC, and it overrides this setting.' Red
            Write-Line '  Computer Configuration > Administrative Templates > Windows Components > Remote Desktop Services >' DarkGray
            Write-Line '  Remote Desktop Session Host > Connections > "Allow users to connect remotely..." (or ask whoever manages this PC).' DarkGray
            Write-Line
        }
        $serviceOk = -not $s.Service -or "$($s.Service.StartType)" -ne 'Disabled'
        $ready = $s.On -and $s.Nla -and $s.RulesOk -and $serviceOk
        if ($ready) {
            Write-Line '  Remote Desktop is already on.' Green
            Write-Line
        } else {
            Write-Line '  This turns on Remote Desktop, so other computers can connect with Remote Desktop Connection (mstsc).' White
            Write-Line '  Network Level Authentication stays on, and the firewall lets it in on private and domain networks only.' DarkGray
            Write-Line
            $a = Read-Host '  Enable Remote Desktop? [Y/n]'
            if ($a -match '^\s*(n|no|q)') { Write-Line '  Remote Desktop not changed.' DarkGray; Write-Line; return }
            Write-Line

            Write-Line '  [1/3] Turning on Remote Desktop, with Network Level Authentication' White
            try {
                Set-ItemProperty $tsKey -Name fDenyTSConnections -Value 0 -Type DWord -ErrorAction Stop
                Set-ItemProperty $tcpKey -Name UserAuthentication -Value 1 -Type DWord -ErrorAction Stop
                Write-Line '        On' Green
            } catch {
                Write-Line ("        Couldn't turn it on: {0}" -f $_.Exception.Message) Red
            }

            Write-Line '  [2/3] Checking the Remote Desktop Services service' White
            try {
                if (-not $serviceOk) { Set-Service TermService -StartupType Manual -ErrorAction Stop }
                if ((Get-Service TermService).Status -ne 'Running') { Start-Service TermService -ErrorAction Stop }
                Write-Line $(if ($serviceOk) { '        Running' } else { '        Was disabled: set back to Manual (Windows'' default) and started' }) Green
            } catch {
                Write-Line ("        Couldn't start it: {0}" -f $_.Exception.Message) Red
            }

            Write-Line ('  [3/3] Letting Remote Desktop (port {0}) through the firewall on private and domain networks' -f $s.Port) White
            try {
                $rules = @(Get-NetFirewallRule -Name $ruleNames -ErrorAction SilentlyContinue)
                if ($rules.Count) {
                    $was = Format-RdpProfile $rules[0]
                    $wasOn = -not @($rules | Where-Object { "$($_.Enabled)" -ne 'True' }).Count
                    Set-NetFirewallRule -Name ($rules.Name) -Enabled True -Profile Domain, Private -ErrorAction Stop
                    if ($s.RulesOk) { Write-Line '        Already allowed on private and domain networks' Green }
                    elseif ($wasOn) { Write-Line ("        Rules changed from {0} networks to private and domain only" -f $was) Green }
                    else { Write-Line '        Rules turned on for private and domain networks' Green }
                } else {
                    foreach ($proto in 'TCP', 'UDP') {
                        $null = New-NetFirewallRule -Name "RemoteDesktop-UserMode-In-$proto" -DisplayName "Remote Desktop - User Mode ($proto-In)" `
                            -Enabled True -Direction Inbound -Protocol $proto -LocalPort $s.Port -Action Allow -Profile Domain, Private -ErrorAction Stop
                    }
                    Write-Line '        Rules added for private and domain networks' Green
                }
            } catch {
                Write-Line ("        Couldn't change the firewall: {0}" -f $_.Exception.Message) Red
            }
            Write-Line
            $s = Get-RdpState
            Show-RdpState $s
            Write-Line
        }

        # How to connect.
        $ips = @(Get-NetIPAddress -AddressFamily IPv4 -ErrorAction SilentlyContinue |
                 Where-Object { $_.IPAddress -notmatch '^(127\.|169\.254\.)' } |
                 Sort-Object InterfaceMetric | Select-Object -ExpandProperty IPAddress -Unique)
        $suffix = if ($s.Port -ne 3389) { ":$($s.Port)" } else { '' }
        Write-Line '  Connect from another Windows PC with Remote Desktop Connection, or run:' White
        Write-Line ("      mstsc /v:{0}{1}" -f $env:COMPUTERNAME, $suffix) Cyan
        foreach ($ip in $ips) { Write-Line ("      mstsc /v:{0}{1}" -f $ip, $suffix) Cyan }
        Write-Line '  From a Mac, iPhone or Android, use Microsoft''s Windows App with the same name or address.' DarkGray
        Write-Line ("  Sign in as {0} with your Windows password (not your PIN). For a Microsoft account, use its email and password." -f $env:USERNAME) DarkGray
        Write-Line '  Administrators can connect. Other people need adding to the "Remote Desktop Users" group.' DarkGray
        Write-Line '  A sleeping PC can''t be reached, so set sleep to Never in Settings > System > Power if needed.' DarkGray
        $public = @(Get-NetConnectionProfile -ErrorAction SilentlyContinue | Where-Object { "$($_.NetworkCategory)" -eq 'Public' })
        if ($public.Count -and $s.RulesOk) {
            Write-Line ("  Note: {0} is set as a Public network, where the firewall blocks Remote Desktop. Set it to Private in Settings > Network." -f $public[0].Name) Yellow
        }
        Write-Line
    }

    # ================================================================ RESTORE POINT
    # Makes a System Restore point before Windows Update, Repair and Tweaks.
    # It's made as the SYSTEM account through a one-off scheduled task (deleted afterwards):
    # on a new Windows 11 laptop both Windows' restore point API and WMI refused from wu's
    # elevated Terminal window (access denied / error 1058), while as SYSTEM it works.
    # Windows normally allows only one restore point a day, so that limit is lifted for this
    # one and put back straight after. Never stops the caller: on failure it just warns.
    function New-WuRestorePoint([string]$Description, [uint32]$Type = 12, [switch]$NoPrompt) {
        $ns = 'root/default'
        try { $null = Get-CimClass -Namespace $ns -ClassName SystemRestore -ErrorAction Stop }
        catch { Write-Line "  Restore point: System Restore isn't available on this edition of Windows, so none was made." DarkGray; return }

        # Runs as SYSTEM: Windows' own restore point API (SRSetRestorePointW in srclient.dll, the
        # same as System Properties > Create), with WMI as a fallback. Self-contained text,
        # because it's written to a script file for the task.
        $createRp = {
            param($d, $t)
            $out = @{ Code = $null; Error = $null; Via = 'api'; Wmi = $null }
            try {
                if (-not ('WuSrApi' -as [type])) {
                    Add-Type -TypeDefinition @'
using System;
using System.Runtime.InteropServices;
public static class WuSrApi {
    [StructLayout(LayoutKind.Sequential, Pack = 1, CharSet = CharSet.Unicode)]
    public struct RESTOREPOINTINFOW {
        public int dwEventType;
        public int dwRestorePtType;
        public long llSequenceNumber;
        [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 256)] public string szDescription;
    }
    [StructLayout(LayoutKind.Sequential, Pack = 1)]
    public struct STATEMGRSTATUS { public int nStatus; public long llSequenceNumber; }
    [DllImport("srclient.dll", CharSet = CharSet.Unicode, SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    static extern bool SRSetRestorePointW(ref RESTOREPOINTINFOW spec, out STATEMGRSTATUS status);
    // Returns 0 when the restore point was made, otherwise a Win32 error code.
    public static int Create(string description, int type) {
        RESTOREPOINTINFOW begin = new RESTOREPOINTINFOW();
        begin.dwEventType = 100;               // BEGIN_SYSTEM_CHANGE
        begin.dwRestorePtType = type;
        begin.szDescription = description;
        STATEMGRSTATUS st;
        if (!SRSetRestorePointW(ref begin, out st)) {
            int err = st.nStatus != 0 ? st.nStatus : Marshal.GetLastWin32Error();
            return err != 0 ? err : -1;
        }
        RESTOREPOINTINFOW end = new RESTOREPOINTINFOW();
        end.dwEventType = 101;                 // END_SYSTEM_CHANGE
        end.dwRestorePtType = 0;
        end.llSequenceNumber = st.llSequenceNumber;
        end.szDescription = description;
        STATEMGRSTATUS st2;
        SRSetRestorePointW(ref end, out st2);
        return 0;
    }
}
'@
                }
                $out.Code = [WuSrApi]::Create($d, [int]$t)
            } catch { $out.Error = $_.Exception.Message }
            if ($out.Code -ne 0) {
                try {
                    $r = Invoke-CimMethod -Namespace root/default -ClassName SystemRestore -MethodName CreateRestorePoint -Arguments @{
                        Description = $d; RestorePointType = [uint32]$t; EventType = [uint32]100 } -ErrorAction Stop
                    if ([int]$r.ReturnValue -eq 0) { $out = @{ Code = 0; Error = $null; Via = 'wmi'; Wmi = $null } }
                    else { $out.Wmi = 'code {0}' -f $r.ReturnValue }
                } catch { $out.Wmi = $_.Exception.Message }
            }
            $out
        }

        # Runs $createRp once as SYSTEM through a one-off scheduled task. The task, its script and
        # its result file (in C:\Windows\Temp) are always deleted afterwards.
        function Invoke-RpAsSystem([string]$d, [int]$t) {
            $id = [guid]::NewGuid().ToString('N').Substring(0, 12)
            $resultFile = Join-Path $env:SystemRoot "Temp\wu-rp-$id.json"
            $scriptFile = Join-Path $env:SystemRoot "Temp\wu-rp-$id.ps1"
            $taskName = "wu-restore-point-$id"
            $inner = '$createRp = {' + $createRp.ToString() + "}`n" +
                     ('$r = & $createRp ''{0}'' {1}' -f $d.Replace("'", "''"), $t) + "`n" +
                     ('$r | ConvertTo-Json -Compress | Set-Content -LiteralPath ''{0}'' -Encoding UTF8' -f $resultFile)
            $ps = Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe'
            try {
                [IO.File]::WriteAllText($scriptFile, $inner, (New-Object Text.UTF8Encoding $true))
                $action = New-ScheduledTaskAction -Execute $ps -Argument "-NoProfile -NonInteractive -ExecutionPolicy Bypass -File `"$scriptFile`""
                $principal = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -LogonType ServiceAccount -RunLevel Highest
                $null = Register-ScheduledTask -TaskName $taskName -Action $action -Principal $principal -Force -ErrorAction Stop
                Start-ScheduledTask -TaskName $taskName -ErrorAction Stop
                $sw = [Diagnostics.Stopwatch]::StartNew(); $i = 0
                while (-not (Test-Path -LiteralPath $resultFile) -and $sw.Elapsed.TotalMinutes -lt 3) {
                    Write-Status ("  {0} Creating a restore point  {1}" -f $spin[$i++ % 4], (Format-Elapsed $sw.Elapsed))
                    Start-Sleep -Milliseconds 250
                }
                Write-Status ''
                Write-Host "`r" -NoNewline
                if (-not (Test-Path -LiteralPath $resultFile)) { return @{ Code = $null; Error = 'no result within 3 minutes' } }
                Start-Sleep -Milliseconds 300   # let the file finish writing
                $j = Get-Content -LiteralPath $resultFile -Raw | ConvertFrom-Json
                return @{ Code = $j.Code; Error = $j.Error; Via = $j.Via; Wmi = $j.Wmi; Elapsed = $sw.Elapsed }
            } catch {
                Write-Status ''
                Write-Host "`r" -NoNewline
                return @{ Code = $null; Error = "couldn't run the SYSTEM task: $($_.Exception.Message)" }
            } finally {
                try { Unregister-ScheduledTask -TaskName $taskName -Confirm:$false -ErrorAction Stop } catch { }
                foreach ($tmpFile in $resultFile, $scriptFile) {
                    try { if (Test-Path -LiteralPath $tmpFile) { Remove-Item -LiteralPath $tmpFile -Force -ErrorAction Stop } } catch { }
                }
            }
        }
        function Format-RpResult($r) {
            if (-not $r) { return 'no result' }
            $t = if ($r.Error) { $r.Error }
                 elseif ($null -ne $r.Code -and $r.Code -ne 0) {
                     if ($r.Code -eq -1) { 'failed (no error code)' }
                     else { '{0} (code {1})' -f (New-Object ComponentModel.Win32Exception ([int]$r.Code)).Message.TrimEnd('.'), $r.Code }
                 } else { 'ok' }
            if ($r.Wmi) { $t = "{0}; WMI: {1}" -f "$t".TrimEnd('.'), "$($r.Wmi)".Trim().TrimEnd('.') }
            "$t".Trim().TrimEnd('.')
        }

        # Is System Protection on for the system drive? Windows keeps the protected volumes in
        # SPP\Clients, e.g. "\\?\Volume{...}\:(C%3A)". (SystemRestoreConfig's RPSessionInterval
        # is no good for this: it's 1 even on a fresh install where protection is off.)
        function Test-ProtectionOn {
            try {
                $v = (Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SPP\Clients' -ErrorAction Stop).'{09F7EDC5-294E-4180-AF6A-FB0E6A0E9513}'
                $drive = [uri]::EscapeDataString($env:SystemDrive)          # C: -> C%3A
                return [bool](@($v) | Where-Object { "$_" -like "*($drive)*" })
            } catch { return $null }                                        # can't tell
        }
        # Restore points need the Volume Shadow Copy services. Windows sets them to Manual; some
        # tuning tools set them to Disabled.
        function Get-DisabledShadowServices {
            @(Get-Service -Name VSS, swprv -ErrorAction SilentlyContinue | Where-Object { "$($_.StartType)" -eq 'Disabled' })
        }

        # ---- before trying: disabled services, protection off
        $off = @(Get-DisabledShadowServices)
        if ($off.Count) {
            $names = ($off | ForEach-Object { $_.DisplayName }) -join ' and '
            if ($NoPrompt) { Write-Line ("  Restore point: {0} is disabled, so none was made." -f $names) Yellow; return }
            $a = Read-Host ("  {0} is set to Disabled, which stops restore points. Set it back to Manual (Windows' default)? [Y/n]" -f $names)
            if ($a -match '^\s*(n|no)') { Write-Line '  Restore point: skipped.' DarkGray; return }
            try {
                foreach ($svc in $off) { Set-Service -Name $svc.Name -StartupType Manual -ErrorAction Stop }
                Write-Line ("  {0} set to Manual." -f $names) Green
            } catch {
                Write-Line ("  Couldn't change {0} ({1}), so no restore point was made." -f $names, $_.Exception.Message) Yellow
                return
            }
        }
        if ((Test-ProtectionOn) -eq $false) {
            if ($NoPrompt) { Write-Line '  Restore point: System Protection is off, so none was made.' Yellow; return }
            $a = Read-Host ("  System Protection (System Restore) is off for {0}. Turn it on so a restore point can be made? [Y/n]" -f $env:SystemDrive)
            if ($a -match '^\s*(n|no)') { Write-Line '  Restore point: skipped.' DarkGray; return }
            try {
                $r = Invoke-CimMethod -Namespace $ns -ClassName SystemRestore -MethodName Enable -Arguments @{ Drive = "$env:SystemDrive\" } -ErrorAction Stop
                if ($r.ReturnValue -ne 0) { throw (New-Object ComponentModel.Win32Exception ([int]$r.ReturnValue)).Message }
                Write-Line ("  System Protection turned on for {0}." -f $env:SystemDrive) Green
            } catch {
                Write-Line ("  Couldn't turn on System Protection ({0}), so no restore point was made." -f $_.Exception.Message) Yellow
                return
            }
        }

        # ---- make it (as SYSTEM); if refused, restart the shadow copy services and try once more
        $key = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SystemRestore'
        $freqName = 'SystemRestorePointCreationFrequency'
        $oldFreq = (Get-ItemProperty $key -Name $freqName -ErrorAction SilentlyContinue).$freqName
        try {
            Set-ItemProperty $key -Name $freqName -Value 0 -Type DWord -ErrorAction Stop
            $res = Invoke-RpAsSystem $Description $Type
            if (-not ($res.Code -eq 0 -and -not $res.Error)) {
                Write-Line ("  Restore point: Windows didn't make one: {0}" -f (Format-RpResult $res)) Yellow
                Write-Line '  Restarting the shadow copy services (VSS, swprv) and trying again...' DarkGray
                foreach ($svcName in 'swprv', 'VSS') {
                    try {
                        $sv = Get-Service -Name $svcName -ErrorAction Stop
                        if ("$($sv.Status)" -eq 'Running') { Restart-Service -Name $svcName -Force -ErrorAction Stop }
                        else { Start-Service -Name $svcName -ErrorAction Stop }
                    } catch { Write-Line ("    couldn't restart {0}: {1}" -f $svcName, $_.Exception.Message) DarkGray }
                }
                $res = Invoke-RpAsSystem $Description $Type
            }
            if ($res.Code -eq 0 -and -not $res.Error) {
                $took = if ($res.Elapsed) { ' ({0})' -f (Format-Elapsed $res.Elapsed) } else { '' }
                Write-Line ("  Restore point made: ""{0}""{1}" -f $Description, $took) Green
                return
            }
            # Still refused: show everything that can block restore points, then carry on.
            $srKey = Get-ItemProperty $key -ErrorAction SilentlyContinue
            $pol = Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\SystemRestore' -ErrorAction SilentlyContinue
            $prot = Test-ProtectionOn
            $svcText = (Get-Service -Name VSS, swprv -ErrorAction SilentlyContinue | ForEach-Object { '{0} {1}/{2}' -f $_.Name, $_.Status, $_.StartType }) -join ', '
            $show = { param($v) if ($null -eq $v) { 'not set' } else { "$v".Trim() } }
            $evText = 'none'
            try {
                $ev = Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'VSS', 'SystemRestore'; Level = 2, 3; StartTime = (Get-Date).AddMinutes(-10) } -MaxEvents 1 -ErrorAction Stop
                $evText = '{0} {1}: {2}' -f $ev.ProviderName, $ev.Id, (Limit-Text ((($ev.Message -split "`r?`n") | Where-Object { $_.Trim() } | Select-Object -First 2) -join ' ') 220)
            } catch { }
            Write-Line ("  Details: {0}; {1} protected: {2}; RPSessionInterval {3}; DisableSR {4}; policy DisableSR {5}, DisableConfig {6}; services {7}; last error event: {8}" -f `
                (Format-RpResult $res), $env:SystemDrive, $(if ($null -eq $prot) { 'unknown' } elseif ($prot) { 'yes' } else { 'no' }),
                (& $show $srKey.RPSessionInterval), (& $show $srKey.DisableSR), (& $show $pol.DisableSR), (& $show $pol.DisableConfig), $svcText, $evText) DarkGray
            if ($pol.DisableSR -eq 1 -or $pol.DisableConfig -eq 1) {
                Write-Line '  System Restore is turned off by a policy on this PC (gpedit: Computer Configuration > Administrative Templates > System > System Restore).' Yellow
            } elseif ($srKey.RPSessionInterval -eq 0 -or $srKey.DisableSR -eq 1) {
                Write-Line '  System Restore is switched off for the whole PC in the registry, even if a drive shows protection on.' Yellow
            }
            Write-Line '  Carrying on without a restore point.' Yellow
        } catch {
            Write-Status ''
            Write-Host "`r" -NoNewline
            Write-Line ("  Restore point: couldn't make one ({0}). Carrying on." -f $_.Exception.Message) Yellow
        } finally {
            if ($null -eq $oldFreq) { Remove-ItemProperty $key -Name $freqName -ErrorAction SilentlyContinue }
            else { Set-ItemProperty $key -Name $freqName -Value $oldFreq -Type DWord -ErrorAction SilentlyContinue }
        }
    }

    # ================================================================ 6. REPAIR WINDOWS
    function Invoke-RepairPart {
        Write-Heading 'REPAIR WINDOWS'
        Write-Line '  Step 1  DISM checks the Windows component store and downloads fresh copies of anything damaged.'
        Write-Line '  Step 2  SFC checks every protected system file and repairs it from that store.'
        Write-Line '  Together they usually take 10-30 minutes. You can keep using the PC meanwhile.' DarkGray
        Write-Line
        $a = Read-Host '  Start the repair? [Y/n]'
        if ($a -match '^\s*(n|no|q)') { Write-Line '  Repair not started.' DarkGray; Write-Line; return }

        Write-Line
        New-WuRestorePoint 'wu: before Repair Windows' 12
        $sys = Join-Path $env:SystemRoot 'System32'
        Write-Line
        Write-Line '  [1/2] DISM /Online /Cleanup-Image /RestoreHealth' White
        $sw = [Diagnostics.Stopwatch]::StartNew()
        $dism = Invoke-NativeTool (Join-Path $sys 'dism.exe') @('/Online', '/Cleanup-Image', '/RestoreHealth')
        Write-Line
        if ($dism -eq 0) {
            Write-Line ("        DISM finished: the component store is healthy  ({0})" -f (Format-Elapsed $sw.Elapsed)) Green
        } else {
            Write-Line ("        DISM FAILED  {0}" -f (Format-DismCode $dism)) Red
            Write-Line '        SFC will still run, but it may not be able to repair everything.' Yellow
        }

        Write-Line
        Write-Line '  [2/2] sfc /scannow' White
        $sw = [Diagnostics.Stopwatch]::StartNew()
        $sfc = Invoke-NativeTool (Join-Path $sys 'sfc.exe') @('/scannow')
        Write-Line
        if ($sfc -eq 0) {
            Write-Line ("        SFC finished  ({0}) - its result is shown just above" -f (Format-Elapsed $sw.Elapsed)) Green
        } else {
            Write-Line ("        SFC finished with exit code {0} - its result is shown just above" -f $sfc) Yellow
        }

        Write-Line
        Write-Heading 'SUMMARY'
        $c = if ($dism -eq 0) { 'Green' } else { 'Red' }
        Write-Line ('  {0,-12}' -f 'DISM') -NoNewline
        Write-Line $(if ($dism -eq 0) { 'healthy' } else { 'failed: ' + (Format-DismCode $dism) }) $c
        Write-Line ('  {0,-12}' -f 'SFC') -NoNewline
        Write-Line $(if ($sfc -eq 0) { 'finished - see its message above' } else { "exit code $sfc - see its message above" }) $(if ($sfc -eq 0) { 'Green' } else { 'Yellow' })
        Write-Line
        Write-Line '  If SFC says it repaired files, restart Windows to finish.' DarkGray
        Write-Line '  Details: C:\Windows\Logs\DISM\dism.log and C:\Windows\Logs\CBS\CBS.log' DarkGray
        Write-Line
    }

    # ================================================================ 7. CLEAN UP DISK SPACE
    function Invoke-CleanupPart {
        Write-Heading 'CLEAN UP DISK SPACE'

        # Top-level items in $Path, optionally only those untouched for $Hours. Links are skipped
        # so nothing outside the folder is ever measured or deleted.
        function Get-CleanTargets([string]$Path, [int]$Hours) {
            $exists = $false
            try { $exists = Test-Path -LiteralPath $Path -ErrorAction Stop } catch {}
            if (-not $exists) { return @() }
            $cut = (Get-Date).AddHours(-$Hours)
            @(Get-ChildItem -LiteralPath $Path -Force -ErrorAction SilentlyContinue | Where-Object {
                -not ($_.Attributes -band [IO.FileAttributes]::ReparsePoint) -and ($Hours -le 0 -or $_.LastWriteTime -lt $cut)
            })
        }
        function Measure-Targets($targets) {
            $sum = 0.0
            foreach ($t in $targets) {
                if ($t.PSIsContainer) {
                    $m = Get-ChildItem -LiteralPath $t.FullName -Recurse -Force -File -ErrorAction SilentlyContinue | Measure-Object Length -Sum
                    if ($m.Sum) { $sum += $m.Sum }
                } else { $sum += $t.Length }
            }
            $sum
        }
        function Remove-Targets($targets) {
            foreach ($t in $targets) {
                # .NET deletes links inside folders without following them. Files in use are skipped.
                try {
                    if ($t.PSIsContainer) { [IO.Directory]::Delete($t.FullName, $true) }
                    else { [IO.File]::Delete($t.FullName) }
                } catch {}
            }
        }

        $doCache = Join-Path $env:SystemRoot 'ServiceProfiles\NetworkService\AppData\Local\Microsoft\Windows\DeliveryOptimization\Cache'
        $jobs = @(
            [pscustomobject]@{ Key = 'usertemp'; Name = 'Your temporary files (older than 1 day)';   Path = $env:TEMP;                                              Hours = 24; Safe = $true }
            [pscustomobject]@{ Key = 'wintemp';  Name = 'Windows temporary files (older than 1 day)'; Path = (Join-Path $env:SystemRoot 'Temp');                    Hours = 24; Safe = $true }
            [pscustomobject]@{ Key = 'wucache';  Name = 'Windows Update download cache';             Path = (Join-Path $env:SystemRoot 'SoftwareDistribution\Download'); Hours = 0; Safe = $true }
            [pscustomobject]@{ Key = 'docache';  Name = 'Delivery Optimization cache';               Path = $doCache;                                               Hours = 0;  Safe = $true }
            [pscustomobject]@{ Key = 'winsxs';   Name = 'Old update components (DISM cleanup)';      Path = $null;                                                  Hours = 0;  Safe = $false }
        )
        $i = 0
        foreach ($j in $jobs) {
            $i++
            $j | Add-Member -NotePropertyName Index -NotePropertyValue $i
            if ($j.Path) {
                Write-Status ("  Measuring: {0}..." -f $j.Name) Cyan
                $size = 0.0
                try { $size = Measure-Targets (Get-CleanTargets $j.Path $j.Hours) } catch {}
                $j | Add-Member -NotePropertyName Size -NotePropertyValue $size
            } else {
                $j | Add-Member -NotePropertyName Size -NotePropertyValue -1
            }
        }
        Write-Status ''
        Write-Host "`r" -NoNewline

        function Show-CleanList {
            foreach ($j in $jobs) {
                Write-Line ('  {0,3}  ' -f $j.Index) White -NoNewline
                Write-Line ('{0,-46}' -f $j.Name) -NoNewline
                if ($j.Size -lt 0) { Write-Line '   varies' DarkGray }
                else { Write-Line ('{0,9}' -f $(if ($j.Size -gt 0) { Format-Size $j.Size } else { 'empty' })) Cyan }
            }
            Write-Line
            Write-Line '  5 makes older Windows updates permanent: they can no longer be uninstalled. It can take 10+ minutes.' DarkGray
        }
        Show-CleanList
        Write-Line
        Write-Line ("  Free space on {0} now: {1}" -f $env:SystemDrive, (Format-Size (Get-FreeSpace))) DarkGray
        Write-Line

        $chosen = @()
        while ($true) {
            Write-Line '  Choose:  ' White -NoNewline
            Write-Line 's' Green -NoNewline; Write-Line '=safe items 1-4  ' -NoNewline
            Write-Line 'a' Yellow -NoNewline; Write-Line '=all  ' -NoNewline
            Write-Line '1,3,5-7' White -NoNewline; Write-Line '=numbers  ' -NoNewline
            Write-Line 'q=quit' DarkGray
            $answer = Read-Host '  Selection [s]'
            if ([string]::IsNullOrWhiteSpace($answer)) { $answer = 's' }
            $answer = $answer.Trim().ToLower()
            if ($answer -match '^(q|quit|exit)$') { Write-Line '  Nothing cleaned.' DarkGray; Write-Line; return }
            $set = New-Object System.Collections.Generic.HashSet[int]
            $bad = $null
            foreach ($tok in ($answer -split '[,\s]+' | Where-Object { $_ })) {
                if ($tok -eq 's') { $jobs | Where-Object Safe | ForEach-Object { [void]$set.Add($_.Index) } }
                elseif ($tok -match '^(a|all)$') { $jobs | ForEach-Object { [void]$set.Add($_.Index) } }
                elseif ($tok -match '^(\d+)-(\d+)$') { [int]$matches[1]..[int]$matches[2] | ForEach-Object { [void]$set.Add($_) } }
                elseif ($tok -match '^\d+$') { [void]$set.Add([int]$tok) }
                else { $bad = $tok }
            }
            if ($bad) { Write-Line "  Didn't understand '$bad'" Red; continue }
            $chosen = @($set | Where-Object { $_ -ge 1 -and $_ -le $jobs.Count } | Sort-Object | ForEach-Object { $jobs[$_ - 1] })
            if ($chosen.Count -eq 0) { Write-Line '  Nothing selected.' Yellow; continue }
            break
        }

        # Sizes are doubles: a cache can easily be more than 2 GB, which overflows Int32.
        function Measure-Folder($j) {
            try { [double](Measure-Targets (Get-CleanTargets $j.Path $j.Hours)) } catch { 0.0 }
        }
        function Format-Freed([double]$bytes) { if ($bytes -gt 0) { Format-Size $bytes } else { 'nothing' } }

        $done = @{}
        $total = 0.0
        $k = 0
        foreach ($j in $chosen) {
            $k++
            Write-Line
            Write-Line ("  [{0}/{1}] {2}" -f $k, $chosen.Count, $j.Name) White
            $sw = [Diagnostics.Stopwatch]::StartNew()
            $note = ''
            # Folder items: freed = what the folder held before minus what's left (files in use).
            # DISM: no folder to measure, so use the change in free space instead.
            $sizeBefore = if ($j.Path) { Measure-Folder $j } else { 0.0 }
            $freeBefore = Get-FreeSpace
            try {
                switch ($j.Key) {
                    'wucache' {
                        $busy = $false
                        try { $busy = (New-Object -ComObject Microsoft.Update.Installer).IsBusy } catch {}
                        if ($busy) { $note = 'skipped - Windows Update is installing right now'; break }
                        Write-Status '      stopping Windows Update services...' Yellow
                        try {
                            Stop-Service -Name wuauserv, bits -Force -ErrorAction SilentlyContinue -WarningAction SilentlyContinue
                            Write-Status '      deleting the download cache...' Yellow
                            Remove-Targets (Get-CleanTargets $j.Path 0)
                        } finally {
                            Write-Status '      restarting Windows Update services...' Yellow
                            Start-Service -Name bits, wuauserv -ErrorAction SilentlyContinue -WarningAction SilentlyContinue
                        }
                    }
                    'docache' {
                        Write-Status '      clearing the Delivery Optimization cache...' Yellow
                        # Silenced: the cmdlet prints its own "Deleting..." messages.
                        $cmd = '"$ProgressPreference = ''SilentlyContinue''; try { Delete-DeliveryOptimizationCache -Force -ErrorAction Stop *> $null; exit 0 } catch { exit 1 }"'
                        $p = Start-WindowsPowerShell @('-NoProfile', '-Command', $cmd)
                        if ($p.ExitCode -ne 0) { $note = 'Windows reported a problem clearing it' }
                    }
                    'winsxs' {
                        Write-Status ''
                        Write-Line
                        $code = Invoke-NativeTool (Join-Path $env:SystemRoot 'System32\dism.exe') @('/Online', '/Cleanup-Image', '/StartComponentCleanup')
                        Write-Line
                        if ($code -ne 0) { $note = 'DISM failed: ' + (Format-DismCode $code) }
                    }
                    default {
                        Write-Status '      deleting...' Yellow
                        Remove-Targets (Get-CleanTargets $j.Path $j.Hours)
                    }
                }
            } catch {
                $note = $_.Exception.Message
            }
            $freed = 0.0
            if ($j.Path -and $sizeBefore -gt 0) {
                $freed = [Math]::Max([double]0, $sizeBefore - (Measure-Folder $j))
            } else {
                $freed = [Math]::Max([double]0, (Get-FreeSpace) - $freeBefore)
            }
            if ($note -like 'skipped*') {
                Write-Status ("        {0}" -f $note) DarkGray
                $done[$j.Index] = 'Skipped: Windows Update busy'
            } elseif ($note) {
                Write-Status ("        {0}" -f $note) Red
                $done[$j.Index] = 'Problem: ' + $note
            } else {
                $total += $freed
                Write-Status ("        freed {0}  ({1})" -f (Format-Freed $freed), (Format-Elapsed $sw.Elapsed)) Green
                $done[$j.Index] = 'Freed ' + (Format-Freed $freed)
            }
            Write-Line
        }

        Write-Line
        Write-Heading 'SUMMARY'
        foreach ($j in $chosen) {
            $st = $done[$j.Index]
            $c = if ($st -like 'Freed*') { 'Green' } elseif ($st -like 'Skipped*') { 'DarkGray' } else { 'Red' }
            Write-Line ('  {0,-30}' -f (Limit-Text $st 30)) $c -NoNewline
            Write-Line $j.Name
        }
        Write-Line
        Write-Line ("  Freed {0} in total. Free space on {1} is now {2}." -f (Format-Freed $total), $env:SystemDrive, (Format-Size (Get-FreeSpace))) Green
        Write-Line '  Files that were in use were left alone.' DarkGray
        Write-Line
    }

    # ================================================================ 8. UPDATE HISTORY
    function Invoke-HistoryPart {
        $days = 30
        $since = (Get-Date).AddDays(-$days)
        $inv = [Globalization.CultureInfo]::InvariantCulture   # "Sep", not "Sept", so columns line up

        # --- Windows Update
        Write-Heading 'WINDOWS UPDATES'
        try {
            $searcher = (New-Object -ComObject Microsoft.Update.Session).CreateUpdateSearcher()
            $count = $searcher.GetTotalHistoryCount()
            $entries = if ($count -gt 0) { @($searcher.QueryHistory(0, [Math]::Min(200, $count))) } else { @() }
            $shown = 0; $defShown = $false; $defHidden = 0
            foreach ($h in $entries) {
                if (-not $h.Title) { continue }
                # Defender definitions arrive several times a day: show the newest, count the rest
                # (failed ones are always shown).
                if ($h.Title -like 'Security Intelligence Update*' -and [int]$h.ResultCode -eq 2) {
                    if ($defShown) { $defHidden++; continue }
                    $defShown = $true
                }
                $when = ([datetime]$h.Date).ToLocalTime()
                $op = if ($h.Operation -eq 2) { 'Removed' } else { 'Installed' }
                switch ([int]$h.ResultCode) {
                    2 { $res = $op;           $c = 'Green' }
                    3 { $res = 'With errors'; $c = 'Yellow' }
                    4 { $res = 'FAILED';      $c = 'Red' }
                    5 { $res = 'Cancelled';   $c = 'Yellow' }
                    default { $res = 'In progress'; $c = 'DarkGray' }
                }
                Write-Line ('  ' + $when.ToString('dd MMM yyyy HH:mm', $inv) + '  ') DarkGray -NoNewline
                Write-Line ('{0,-12}' -f $res) $c -NoNewline
                Write-Line (Limit-Text $h.Title ((Get-ConsoleWidth) - 34))
                if ([int]$h.ResultCode -in 3, 4 -and $h.HResult -ne 0) {
                    Write-Line ('{0,33}{1}' -f '', (Format-HResult $h.HResult)) Red
                }
                $shown++
                if ($shown -ge 25) { break }
            }
            if ($shown -eq 0) { Write-Line '  No Windows Update history.' DarkGray }
            if ($defHidden -gt 0) { Write-Line ("  + {0} earlier Defender definition updates, all installed" -f $defHidden) DarkGray }
        } catch {
            Write-Line ("  Couldn't read Windows Update history: {0}" -f $_.Exception.Message) Red
        }

        # --- Desktop apps (winget and other installers record an install date here)
        Write-Line
        Write-Heading ("APPS INSTALLED OR UPDATED (last {0} days)" -f $days)
        $keys = @(
            'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
            'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
            'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
        )
        $apps = foreach ($k in $keys) {
            Get-ItemProperty -Path $k -ErrorAction SilentlyContinue | Where-Object {
                $_.DisplayName -and $_.InstallDate -match '^\d{8}$' -and $_.SystemComponent -ne 1
            } | ForEach-Object {
                $d = [datetime]::MinValue
                if ([datetime]::TryParseExact($_.InstallDate, 'yyyyMMdd', $null, 'None', [ref]$d) -and $d -ge $since.Date) {
                    [pscustomobject]@{ Date = $d; Name = $_.DisplayName; Version = $_.DisplayVersion }
                }
            }
        }
        $apps = @($apps | Sort-Object Date, Name -Descending -Unique | Sort-Object Date -Descending | Select-Object -First 30)
        if ($apps.Count -eq 0) { Write-Line '  None.' DarkGray }
        foreach ($a in $apps) {
            Write-Line ('  ' + $a.Date.ToString('dd MMM yyyy', $inv) + '        ') DarkGray -NoNewline
            Write-Line (Limit-Text $a.Name 50) -NoNewline
            if ($a.Version) { Write-Line ("  {0}" -f $a.Version) DarkGray } else { Write-Line }
        }

        # --- Microsoft Store apps (each version installs into its own folder)
        Write-Line
        Write-Heading ("STORE APPS INSTALLED OR UPDATED (last {0} days)" -f $days)
        # Get-AppxPackage can't load in PowerShell 7 on some PCs (Windows 10 LTSC: 0x80131539),
        # so from PowerShell 7 the list comes from a quick Windows PowerShell 5.1 call instead.
        function Get-AppxList {
            if ($PSVersionTable.PSEdition -eq 'Desktop') { return @(Get-AppxPackage -ErrorAction Stop) }
            $cmd = 'Get-AppxPackage | ForEach-Object { [pscustomobject]@{ Name = $_.Name; Version = "$($_.Version)"; InstallLocation = $_.InstallLocation; IsFramework = [bool]$_.IsFramework; SignatureKind = "$($_.SignatureKind)" } } | ConvertTo-Json -Compress'
            $ps51 = Join-Path $env:SystemRoot 'System32\WindowsPowerShell\v1.0\powershell.exe'
            $saved = $env:PSModulePath
            try {
                $env:PSModulePath = (@([Environment]::GetEnvironmentVariable('PSModulePath', 'User'), [Environment]::GetEnvironmentVariable('PSModulePath', 'Machine')) | Where-Object { $_ }) -join ';'
                $json = & $ps51 -NoProfile -NonInteractive -EncodedCommand ([Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))) 2>$null
            } finally { $env:PSModulePath = $saved }
            if (-not $json) { throw 'Windows PowerShell returned no app list' }
            @(($json -join '') | ConvertFrom-Json)
        }
        try {
            $store = @(Get-AppxList | Where-Object {
                -not $_.IsFramework -and "$($_.SignatureKind)" -eq 'Store' -and $_.InstallLocation
            } | ForEach-Object {
                $d = $null; try { $d = (Get-Item -LiteralPath $_.InstallLocation -ErrorAction Stop).CreationTime } catch {}
                if ($d -and $d -ge $since) { [pscustomobject]@{ Date = $d; Name = $_.Name; Version = "$($_.Version)" } }
            } | Sort-Object Date -Descending | Select-Object -First 30)
            if ($store.Count -eq 0) { Write-Line '  None.' DarkGray }
            foreach ($s in $store) {
                Write-Line ('  ' + $s.Date.ToString('dd MMM yyyy HH:mm', $inv) + '  ') DarkGray -NoNewline
                Write-Line (Limit-Text $s.Name 50) -NoNewline
                Write-Line ("  {0}" -f $s.Version) DarkGray
            }
        } catch {
            Write-Line ("  Couldn't read Store apps: {0}" -f $_.Exception.Message) Red
        }
        Write-Line
        Write-Line '  winget keeps no history of its own; its upgrades appear under apps above.' DarkGray
        Write-Line
    }

    # ================================================================ 17. INSTALL PDFCRAFT
    # winget only offers an old PDFcraft (0.19.0), so this installs the latest MSI from the
    # GitHub releases (github.com/storytold/pdfcraft) instead: x64 or ARM64 to match the PC,
    # checked against the release's SHA256SUMS.txt. It upgrades an older copy, including one
    # winget installed.
    function Get-PdfCraftVersion {
        $keys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
                'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
                'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
        $found = foreach ($k in $keys) {
            Get-ItemProperty $k -ErrorAction SilentlyContinue | Where-Object { "$($_.DisplayName)" -match '^pdfcraft\b' -and $_.DisplayVersion }
        }
        $v = @($found | ForEach-Object { try { [version]("$($_.DisplayVersion)" -replace '[^\d\.].*$', '') } catch { } } | Sort-Object -Descending)
        if ($v.Count) { $v[0] } else { $null }
    }
    # Turn off PDFcraft's update check at start: update_check_at_start = false in the [layout]
    # table of %APPDATA%\PdfCraft\config.toml (the same as Preferences > "Check for updates when
    # PdfCraft starts"). Help > Check for updates still works. Only that one line is changed or
    # added; the rest of the file is left as it is. Per user: it applies to the account running wu.
    function Disable-PdfCraftUpdateCheck {
        $dir  = Join-Path $env:APPDATA 'PdfCraft'
        $file = Join-Path $dir 'config.toml'
        $setting = 'update_check_at_start = false'
        try {
            if (-not (Test-Path -LiteralPath $file)) {
                # An older (0.22) profile is only imported when config.toml is missing, so don't create one in its way.
                if (Test-Path -LiteralPath (Join-Path $dir 'data\app.ron')) {
                    Write-Line '  Update check: left on - open PDFcraft once to bring over your old settings, then run 17 again.' Yellow
                    return
                }
                $null = New-Item -ItemType Directory -Path $dir -Force
                [IO.File]::WriteAllText($file, "[layout]`r`n$setting`r`n", (New-Object Text.UTF8Encoding $false))
            } else {
                $text = [IO.File]::ReadAllText($file)
                $nl = if ($text -match "`r`n") { "`r`n" } else { "`n" }
                $lines = [Collections.Generic.List[string]]::new()
                foreach ($l in ($text -split "`r?`n")) { $lines.Add($l) }
                if ($lines.Count -and $lines[$lines.Count - 1] -eq '') { $lines.RemoveAt($lines.Count - 1) }
                $head = -1
                for ($i = 0; $i -lt $lines.Count; $i++) { if ($lines[$i] -match '^\s*\[\s*layout\s*\]\s*(#.*)?$') { $head = $i; break } }
                if ($head -lt 0) {
                    if ($lines.Count -and $lines[$lines.Count - 1].Trim() -ne '') { $lines.Add('') }
                    $lines.Add('[layout]'); $lines.Add($setting)
                } else {
                    $end = $lines.Count
                    for ($i = $head + 1; $i -lt $lines.Count; $i++) { if ($lines[$i] -match '^\s*\[') { $end = $i; break } }
                    $at = -1
                    for ($i = $head + 1; $i -lt $end; $i++) { if ($lines[$i] -match '^\s*update_check_at_start\s*=') { $at = $i; break } }
                    if ($at -ge 0) {
                        if ($lines[$at] -match '^\s*update_check_at_start\s*=\s*false\s*(#.*)?$') { Write-Line '  Update check at start: already off' DarkGray; return }
                        $lines[$at] = $setting
                    } else { $lines.Insert($head + 1, $setting) }
                }
                [IO.File]::WriteAllText($file, ($lines -join $nl) + $nl, (New-Object Text.UTF8Encoding $false))
            }
            Write-Line '  Update check at start: turned off  (Help > Check for updates still works)' DarkGray
            if (Get-Process -Name pdfcraft -ErrorAction SilentlyContinue) {
                Write-Line '  PDFcraft is open - close it before it saves its settings, or the check may come back on.' Yellow
            }
        } catch {
            Write-Line ("  Couldn't turn off the update check: {0}" -f $_.Exception.Message) Yellow
        }
    }
    function Install-PdfCraft {
        Write-Heading 'INSTALL PDFCRAFT'
        $have = Get-PdfCraftVersion
        Write-Status '  Checking GitHub for the latest PDFcraft...'
        try { $rel = Invoke-RestMethod -UseBasicParsing 'https://api.github.com/repos/storytold/pdfcraft/releases/latest' -ErrorAction Stop }
        catch { Write-Status ''; Write-Host "`r" -NoNewline; Write-Line ("  Couldn't reach GitHub: {0}" -f $_.Exception.Message) Red; Write-Line; return }
        Write-Status ''
        Write-Host "`r" -NoNewline
        $latestText = ([string]$rel.tag_name).TrimStart('v')
        $latest = try { [version]$latestText } catch { $null }
        Write-Line ('  {0,-11}' -f 'Installed') White -NoNewline
        Write-Line $(if ($have) { "$have" } else { 'not installed' }) Gray
        Write-Line ('  {0,-11}' -f 'Latest') White -NoNewline
        Write-Line ("{0}  (GitHub, {1:d MMM yyyy})" -f $latestText, [datetime]$rel.published_at) Gray
        Write-Line
        if ($have -and $latest -and $have -ge $latest) { Write-Line '  PDFcraft is already up to date.' Green; Disable-PdfCraftUpdateCheck; Write-Line; return }

        $cpu = if ($env:PROCESSOR_ARCHITEW6432) { $env:PROCESSOR_ARCHITEW6432 } else { $env:PROCESSOR_ARCHITECTURE }
        $arch = if ($cpu -eq 'ARM64') { 'arm64' } else { 'x64' }
        $msiName = "pdfcraft-$latestText-windows-$arch.msi"
        $msiAsset = $rel.assets | Where-Object name -eq $msiName
        $sumAsset = $rel.assets | Where-Object name -eq 'SHA256SUMS.txt'
        if (-not $msiAsset) { Write-Line ("  This release has no {0}." -f $msiName) Red; Write-Line; return }

        $msi = Join-Path $env:TEMP $msiName
        try {
            # Download with a progress bar.
            Write-Line ("  Downloading {0}" -f $msiName) White
            $req = [Net.HttpWebRequest]::Create($msiAsset.browser_download_url)
            $req.UserAgent = 'wu'
            $resp = $req.GetResponse()
            $total = [double]$resp.ContentLength
            $in = $resp.GetResponseStream()
            $out = [IO.File]::Create($msi)
            $buf = New-Object byte[] 262144
            $done = [double]0
            $sw = [Diagnostics.Stopwatch]::StartNew(); $last = -1000
            try {
                while (($n = $in.Read($buf, 0, $buf.Length)) -gt 0) {
                    $out.Write($buf, 0, $n); $done += $n
                    if ($sw.ElapsedMilliseconds - $last -ge 200) {
                        $last = $sw.ElapsedMilliseconds
                        $pct = if ($total -gt 0) { $done / $total * 100 } else { 0 }
                        $speed = $done / [Math]::Max([double]0.5, $sw.Elapsed.TotalSeconds)
                        Write-Status ("        {0} {1,3:N0}%  {2} / {3}  {4}/s" -f (Get-Bar $pct), $pct, (Format-Size $done), (Format-Size $total), (Format-Size $speed)) Green
                    }
                }
            } finally { $out.Dispose(); $in.Dispose(); $resp.Close() }
            Write-Status ("        {0} 100%  {1}  downloaded in {2}" -f (Get-Bar 100), (Format-Size $done), (Format-Elapsed $sw.Elapsed)) Green
            Write-Line

            # Check it against the release's published SHA256.
            if ($sumAsset) {
                $wc = New-Object Net.WebClient; $wc.Headers['User-Agent'] = 'wu'
                try { $sums = $wc.DownloadString($sumAsset.browser_download_url) } finally { $wc.Dispose() }
                $want = ($sums -split "`r?`n" | Where-Object { $_ -match "^\s*([0-9a-fA-F]{64})\s+\*?(\S*/)?$([regex]::Escape($msiName))\s*$" } | ForEach-Object { $Matches[1] } | Select-Object -First 1)
                if (-not $want) { throw "SHA256SUMS.txt has no entry for $msiName" }
                if ((Get-FileHash $msi -Algorithm SHA256).Hash -ne $want.ToUpper()) { throw "$msiName didn't match its published SHA256, so it wasn't installed" }
                Write-Line '        SHA256 matches the published hash' DarkGray
            } else {
                Write-Line '        (this release publishes no SHA256SUMS.txt to check against)' DarkGray
            }

            # Install: /passive shows Windows Installer's own progress bar, no questions.
            Write-Line
            Write-Line ("  Installing PDFcraft {0}{1}..." -f $latestText, $(if ($have) { " (upgrading from $have)" } else { '' })) White
            $sw.Restart()
            # Since 0.23 the MSI installs "Only for me" unless told otherwise, and it refuses (1603) to
            # update a copy installed for everyone (as 0.22 and earlier were) without ALLUSERS=1. So:
            # a copy installed for this account stays per-user; anything else (an everyone copy, or a
            # new install, since wu runs as admin) is installed for everyone, in Program Files.
            $userCopy = (Test-Path 'HKCU:\Software\PdfCraft') -or
                        (Test-Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\App Paths\pdfcraft.exe') -or
                        @(Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue |
                          Where-Object { "$($_.DisplayName)" -match '^pdfcraft\b' }).Count -gt 0
            $msiLog = Join-Path $env:TEMP 'wu-pdfcraft-install.log'
            $msiArgs = @('/i', "`"$msi`"", '/passive', '/norestart', '/l*v', "`"$msiLog`"")
            if (-not $userCopy) { $msiArgs += 'ALLUSERS=1' }
            Write-Line ("        for {0}" -f $(if ($userCopy) { 'this account only (as before)' } else { 'everyone on this PC' })) DarkGray
            $p = Start-Process -FilePath (Join-Path $env:SystemRoot 'System32\msiexec.exe') -ArgumentList $msiArgs -PassThru
            $null = $p.Handle
            $p.WaitForExit()
            $code = [int]$p.ExitCode
            $now = Get-PdfCraftVersion
            switch ($code) {
                0       { Write-Line ("  PDFcraft {0} installed  ({1})" -f $(if ($now) { $now } else { $latestText }), (Format-Elapsed $sw.Elapsed)) Green }
                3010    { Write-Line ("  PDFcraft {0} installed - restart Windows to finish." -f $latestText) Yellow }
                1602    { Write-Line '  Install cancelled.' Yellow }
                1618    { Write-Line '  Another installation is running. Wait for it to finish, then try again.' Yellow }
                default { Write-Line ("  Install FAILED: {0} (code {1})" -f (New-Object ComponentModel.Win32Exception $code).Message.TrimEnd('.'), $code) Red }
            }
            if ($code -in 0, 3010, 1602) {
                Remove-Item -LiteralPath $msiLog -Force -ErrorAction SilentlyContinue
            } else {
                # Show the installer's own reason (e.g. a launch condition) if the log has one.
                $why = Select-String -LiteralPath $msiLog -Pattern 'This app is already installed for [^.]*\.|Error \d{4}\.[^\r\n]*' -Encoding Unicode -ErrorAction SilentlyContinue |
                       Select-Object -First 1 | ForEach-Object { $_.Matches[0].Value.Trim() }
                if ($why) { Write-Line ("  Reason: {0}" -f $why) Yellow }
                Write-Line ("  Installer log: {0}" -f $msiLog) DarkGray
            }
            if ($code -in 0, 3010) { Disable-PdfCraftUpdateCheck }
        } catch {
            Write-Status ''
            Write-Host "`r" -NoNewline
            Write-Line ("  FAILED: {0}" -f $_.Exception.Message) Red
        } finally {
            Remove-Item -LiteralPath $msi -Force -ErrorAction SilentlyContinue
        }
        Write-Line
    }

    # ================================================================ 20. INSTALL DESKTOPINFO
    # Glenn Delahoy's DesktopInfo 3.1.0 with Andy's desktopinfo.ini, from the desktopinfo folder of
    # the wu repo (GitHub Pages), into C:\DesktopInfo for everyone, started at sign-in by a shortcut in
    # the all-users Startup folder (shell:common startup). The x64 exe also runs on ARM64 (tested).
    $diBase    = 'https://andrewpayne68.github.io/wu/desktopinfo/'
    $diVersion = '3.1.0'
    # Exe and DLLs are checked against these hashes (the exe is also checked for Glenn's signature).
    # The ini, manual and templates aren't hashed, so they can be changed in the repo freely.
    $diFiles = [ordered]@{
        'DesktopInfo64.exe'             = '814022030A1D7BDFB85EBC8B2B9CBD11C5F0E0516B66C2B11A61E4087E98BA0A'
        'libeay32.dll'                  = 'A5E8150D8173CAAB16D8E38FC88DAAEE0BBF70D11EA49774C0716E73BA2A2BE1'
        'ssleay32.dll'                  = '1EFD1B84BFDA10A6A312F8E3202CBB0F37EAC132F3B9503C554665903A860DCF'
        'desktopinfo.ini'               = $null
        'Desktop Info Manual.pdf'       = $null
        'templates\export-to-html.html' = $null
        'templates\export-to-rtf.rtf'   = $null
        'templates\export-to-txt.txt'   = $null
        'templates\export-to-xml.xml'   = $null
    }
    function Get-DesktopInfoDir { Join-Path $env:SystemDrive 'DesktopInfo' }
    # Every DesktopInfo that's running, wherever it was started from (an older copy may run from
    # another folder, e.g. C:\DesktopInfo3010), with the ini it uses: /ini=<file> on its command line
    # (relative to its folder), otherwise desktopinfo.ini next to the exe.
    function Get-DesktopInfoProcesses {
        $mySession = (Get-Process -Id $PID).SessionId
        @(Get-CimInstance Win32_Process -Filter "Name LIKE 'DesktopInfo%'" -ErrorAction SilentlyContinue | Where-Object { $_.ExecutablePath } | ForEach-Object {
            $exeDir = Split-Path $_.ExecutablePath -Parent
            $ini = Join-Path $exeDir 'desktopinfo.ini'
            if ("$($_.CommandLine)" -match '/ini=(?:"([^"]+)"|(\S+))') {
                $given = if ($Matches[1]) { $Matches[1] } else { $Matches[2] }
                $ini = if ([IO.Path]::IsPathRooted($given)) { $given } else { Join-Path $exeDir $given }
            }
            [pscustomobject]@{ Id = [int]$_.ProcessId; Exe = $_.ExecutablePath; Dir = $exeDir; Ini = $ini; Here = ($_.SessionId -eq $mySession) }
        })
    }
    # Is DesktopInfo running on this desktop (this Windows session), from any folder?
    function Test-DesktopInfoRunning { [bool](Get-DesktopInfoProcesses | Where-Object Here) }
    # Starts DesktopInfo on this desktop if it isn't running, through Explorer so it isn't elevated like wu.
    function Start-DesktopInfoHere([string]$Exe = (Join-Path (Get-DesktopInfoDir) 'DesktopInfo64.exe')) {
        $dir = Split-Path $Exe -Parent
        $exe = $Exe
        if (-not (Test-Path -LiteralPath $exe) -or (Test-DesktopInfoRunning)) { return }
        try { Start-Process -FilePath (Join-Path $env:SystemRoot 'explorer.exe') -ArgumentList "`"$exe`"" }
        catch { try { Start-Process -FilePath $exe -WorkingDirectory $dir } catch {} }
        # Give it a moment to appear, so the questions after this can be judged on screen.
        for ($i = 0; $i -lt 20 -and -not (Test-DesktopInfoRunning); $i++) { Start-Sleep -Milliseconds 250 }
        if (Test-DesktopInfoRunning) { Write-Line '  DesktopInfo is running on the desktop, so the changes below show as you make them.' DarkGray }
    }
    # Downloads a file with a live progress bar.
    function Save-DownloadFile([string]$Url, [string]$Path) {
        $req = [Net.HttpWebRequest]::Create($Url)
        $req.UserAgent = 'wu'
        $resp = $req.GetResponse()
        $total = [double]$resp.ContentLength
        $in = $resp.GetResponseStream()
        $out = [IO.File]::Create($Path)
        $buf = New-Object byte[] 262144
        $done = [double]0
        $sw = [Diagnostics.Stopwatch]::StartNew(); $last = -1000
        try {
            while (($n = $in.Read($buf, 0, $buf.Length)) -gt 0) {
                $out.Write($buf, 0, $n); $done += $n
                if ($sw.ElapsedMilliseconds - $last -ge 200) {
                    $last = $sw.ElapsedMilliseconds
                    $pct = if ($total -gt 0) { $done / $total * 100 } else { 0 }
                    $speed = $done / [Math]::Max([double]0.5, $sw.Elapsed.TotalSeconds)
                    Write-Status ("        {0} {1,3:N0}%  {2} / {3}  {4}/s" -f (Get-Bar $pct), $pct, (Format-Size $done), (Format-Size $total), (Format-Size $speed)) Green
                }
            }
        } finally { $out.Dispose(); $in.Dispose(); $resp.Close() }
        Write-Status ("        {0} 100%  {1}  downloaded in {2}" -f (Get-Bar 100), (Format-Size $done), (Format-Elapsed $sw.Elapsed)) Green
        Write-Line
    }

    # Windows 11 still reports ProductName as "Windows 10 Pro" (etc.) in the registry, and Andy's ini
    # reads %productname% from there. On Windows 11 (build 22000+, not Server) this offers to comment
    # out that REG line and set productname to the right name instead, e.g. "set productname = Windows 11 Pro".
    function Repair-DesktopInfoWindowsName([string]$Ini = (Join-Path (Get-DesktopInfoDir) 'desktopinfo.ini')) {
        $ini = $Ini
        if (-not (Test-Path -LiteralPath $ini)) { return }
        $cv = Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -ErrorAction SilentlyContinue
        $build = 0; [void][int]::TryParse("$($cv.CurrentBuild)", [ref]$build)
        $regName = "$($cv.ProductName)"
        if ($build -lt 22000 -or "$($cv.InstallationType)" -eq 'Server' -or $regName -notmatch '^Windows 10\b') {
            Write-Line ("  Windows name: {0} - nothing to fix" -f $regName) DarkGray
            return
        }
        $want = $regName -replace '^Windows 10\b', 'Windows 11'
        try {
            $bytes = [IO.File]::ReadAllBytes($ini)
            $bom = $bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
            $text = [IO.File]::ReadAllText($ini)
            $nl = if ($text -match "`r`n") { "`r`n" } else { "`n" }
            $lines = [Collections.Generic.List[string]]::new()
            foreach ($l in ($text -split "`r?`n")) { $lines.Add($l) }
            if ($lines.Count -and $lines[$lines.Count - 1] -eq '') { $lines.RemoveAt($lines.Count - 1) }
            $setAt = -1; $regAt = @()
            for ($i = 0; $i -lt $lines.Count; $i++) {
                if ($lines[$i] -match '^\s*set\s+productname\s*=') { $setAt = $i }
                elseif ($lines[$i] -match '^\s*REG\s*=.*\\ProductName\s*,.*\bset\s*:\s*productname\b') { $regAt += $i }
            }
            $setOk = $setAt -ge 0 -and $lines[$setAt] -match ('^\s*set\s+productname\s*=\s*' + [regex]::Escape($want) + '\s*$')
            if ($setOk -and -not $regAt) { Write-Line ("  Windows name: already shows {0}" -f $want) DarkGray; return }
            if ($setAt -lt 0 -and -not $regAt) {
                Write-Line '  Windows name: desktopinfo.ini has no productname setting, so nothing was changed.' DarkGray
                return
            }
            Write-Line ("  Windows reports itself as ""{0}"" in the registry, so DesktopInfo shows the wrong name." -f $regName) Yellow
            $a = Read-Host ("  Show ""{0}"" in DesktopInfo instead? [Y/n]" -f $want)
            if ("$a".Trim() -match '^n') { Write-Line '  Windows name: left as it is.' DarkGray; return }
            $newSet = "set productname = $want"
            if ($setAt -ge 0) { $lines[$setAt] = $newSet }
            # Comment out the REG line(s) that would overwrite it, last first so the indexes hold.
            foreach ($i in ($regAt | Sort-Object -Descending)) { $lines[$i] = '#' + $lines[$i] }
            if ($setAt -lt 0) {
                $lines.Insert($regAt[0], $newSet)
                $lines.Insert($regAt[0], '# wu: Windows 11 still says "Windows 10" in the registry ProductName, so the name is set here')
            }
            [IO.File]::WriteAllText($ini, ($lines -join $nl) + $nl, (New-Object Text.UTF8Encoding $bom))
            Write-Line ("  Windows name: set to {0} in {1}" -f $want, $ini) Green
        } catch {
            Write-Line ("  Windows name: couldn't update {0}: {1}" -f $ini, $_.Exception.Message) Red
        }
    }

    # DesktopInfo 3.1 scales its fonts on a 4K (high DPI) screen but not its width, so the text gets
    # cut off. This shows the width= in [options] and asks for a new one (Enter keeps it), with a
    # suggestion from the display scaling. DesktopInfo notices the ini has changed and reloads by itself.
    function Set-DesktopInfoWidth([string]$Ini = (Join-Path (Get-DesktopInfoDir) 'desktopinfo.ini')) {
        $ini = $Ini
        if (-not (Test-Path -LiteralPath $ini)) { return }
        try {
            $bytes = [IO.File]::ReadAllBytes($ini)
            $bom = $bytes.Length -ge 3 -and $bytes[0] -eq 0xEF -and $bytes[1] -eq 0xBB -and $bytes[2] -eq 0xBF
            $text = [IO.File]::ReadAllText($ini)
            $nl = if ($text -match "`r`n") { "`r`n" } else { "`n" }
            $lines = [Collections.Generic.List[string]]::new()
            foreach ($l in ($text -split "`r?`n")) { $lines.Add($l) }
            if ($lines.Count -and $lines[$lines.Count - 1] -eq '') { $lines.RemoveAt($lines.Count - 1) }
            $head = -1
            for ($i = 0; $i -lt $lines.Count; $i++) { if ($lines[$i] -match '^\s*\[\s*options\s*\]') { $head = $i; break } }
            if ($head -lt 0) { Write-Line '  Width: desktopinfo.ini has no [options] section, so it was left alone.' DarkGray; return }
            $end = $lines.Count
            for ($i = $head + 1; $i -lt $lines.Count; $i++) { if ($lines[$i] -match '^\s*\[') { $end = $i; break } }
            $at = -1
            for ($i = $head + 1; $i -lt $end; $i++) { if ($lines[$i] -match '^\s*width\s*=') { $at = $i; break } }
            $cur = if ($at -ge 0 -and $lines[$at] -match '^\s*width\s*=\s*(\d+)') { [int]$Matches[1] } else { $null }

            # Display scaling of this account (96 dpi = 100%), as a hint for the new width.
            $dpi = 0
            foreach ($k in 'HKCU:\Control Panel\Desktop\WindowMetrics', 'HKCU:\Control Panel\Desktop') {
                $v = (Get-ItemProperty $k -ErrorAction SilentlyContinue).$(if ($k -like '*WindowMetrics') { 'AppliedDPI' } else { 'LogPixels' })
                if ($v) { $dpi = [int]$v; break }
            }
            $scale = if ($dpi -gt 0) { $dpi / 96 } else { 1 }
            Write-Line
            Write-Line ('  {0,-11}' -f 'Width') White -NoNewline
            Write-Line ("{0}  (display scaling {1:N0}%)" -f $(if ($cur) { "$cur pixels" } else { 'not set' }), ($scale * 100)) Gray
            Write-Line '  DesktopInfo scales its fonts on high-DPI (4K) screens but not its width, so text can be cut off.' DarkGray
            if ($cur -and $scale -gt 1) {
                $suggest = [int][Math]::Round($cur * $scale)
                Write-Line ("  At {0:N0}% scaling, {1} x {2:N2} = {3} pixels (if {1} was set for 100%)." -f ($scale * 100), $cur, $scale, $suggest) DarkGray
            }
            if (Test-DesktopInfoRunning) { Write-Line '  Each width you type shows on the desktop within a few seconds.' DarkGray }
            # Ask until Enter: each new width is saved straight away, so it can be tried and adjusted.
            $changed = $false
            while ($true) {
                $prompt = if ($changed) { "  Another width to try, or Enter if it looks right [{0}]" -f $cur }
                          else { "  New width in pixels, or Enter to keep {0}" -f $(if ($cur) { $cur } else { 'it as it is' }) }
                $a = ([string](Read-Host $prompt)).Trim()
                if (-not $a) { if (-not $changed) { Write-Line '  Width: left as it is.' DarkGray }; return }
                $new = 0
                if (-not [int]::TryParse($a, [ref]$new) -or $new -lt 100 -or $new -gt 4000) {
                    Write-Line '  Please type a number from 100 to 4000, or just press Enter.' Yellow; continue
                }
                if ($cur -eq $new) { Write-Line ("  Width: already {0}." -f $new) DarkGray; continue }
                if ($at -ge 0) { $lines[$at] = "width=$new" }
                else {
                    # No width= yet: put it after the last right= / left= / top= line, or straight after [options].
                    $at = $head + 1
                    for ($i = $head + 1; $i -lt $end; $i++) { if ($lines[$i] -match '^\s*(top|right|left|bottom)\s*=') { $at = $i + 1 } }
                    $lines.Insert($at, "width=$new")
                }
                [IO.File]::WriteAllText($ini, ($lines -join $nl) + $nl, (New-Object Text.UTF8Encoding $bom))
                Write-Line ("  Width: set to {0}" -f $new) Green
                $cur = $new; $changed = $true
            }
        } catch {
            Write-Line ("  Width: couldn't update {0}: {1}" -f $ini, $_.Exception.Message) Red
        }
    }

    function Install-DesktopInfo {
        Write-Heading 'INSTALL DESKTOPINFO'
        $dir = Get-DesktopInfoDir
        $exe = Join-Path $dir 'DesktopInfo64.exe'
        $cpu = if ($env:PROCESSOR_ARCHITEW6432) { $env:PROCESSOR_ARCHITEW6432 } else { $env:PROCESSOR_ARCHITECTURE }
        $fileVer = { param($p) try { $v = (Get-Item -LiteralPath $p).VersionInfo.FileVersion; if ($v) { $v } else { 'unknown version' } } catch { 'unknown version' } }
        $have = if (Test-Path -LiteralPath $exe) { & $fileVer $exe } else { $null }
        # Also look for DesktopInfo running from anywhere else (an older copy in another folder).
        $procs = Get-DesktopInfoProcesses
        $elsewhere = @($procs | Where-Object { $_.Dir -ne $dir } | Sort-Object Exe -Unique)
        Write-Line ('  {0,-11}' -f 'Installed') White -NoNewline
        Write-Line $(if ($have) { "$have  ($dir)" } elseif ($elsewhere) { "not in $dir" } else { 'not installed' }) Gray
        if ($have -and ($procs | Where-Object { $_.Dir -eq $dir })) { Write-Line ('  {0,-11}running' -f '') DarkGray }
        foreach ($p in $elsewhere) {
            Write-Line ('  {0,-11}' -f 'Running') White -NoNewline
            Write-Line ("{0}  ({1})" -f (& $fileVer $p.Exe), $p.Exe) Gray
        }
        Write-Line ('  {0,-11}' -f 'Available') White -NoNewline
        Write-Line ("{0}  (x64, also runs on ARM64)" -f $diVersion) Gray
        Write-Line
        if ($cpu -notin 'AMD64', 'ARM64') { Write-Line '  DesktopInfo needs 64-bit Windows (x64 or ARM64).' Red; Write-Line; return }

        if ($have) {
            $a = Read-Host '  DesktopInfo is already installed. Reinstall it (your desktopinfo.ini is backed up first)? [y/N]'
            $go = "$a".Trim() -match '^y'
        } elseif ($elsewhere) {
            Write-Line ("  DesktopInfo is already running from {0}." -f (($elsewhere | ForEach-Object Dir) -join ', ')) Yellow
            Write-Line ("  Installing puts {0} in {1} for all users, closes the DesktopInfo that's running and replaces its startup shortcut." -f $diVersion, $dir) DarkGray
            Write-Line '  The old folder is left as it is. Say no to keep the copy you have and just check its settings.' DarkGray
            $a = Read-Host ("  Install DesktopInfo {0} to {1}? [y/N]" -f $diVersion, $dir)
            $go = "$a".Trim() -match '^y'
        } else {
            $a = Read-Host ("  Install DesktopInfo {0} to {1} for all users? [Y/n]" -f $diVersion, $dir)
            $go = "$a".Trim() -notmatch '^n'
        }
        Write-Line
        if ($go) {
            $work = Join-Path $env:TEMP 'wu-desktopinfo'
            try {
                if (Test-Path -LiteralPath $work) { [IO.Directory]::Delete($work, $true) }
                $null = New-Item -ItemType Directory -Path (Join-Path $work 'templates') -Force
                Write-Line '  Downloading DesktopInfo' White
                $wc = New-Object Net.WebClient; $wc.Headers['User-Agent'] = 'wu'
                try {
                    foreach ($f in $diFiles.Keys) {
                        $url = $diBase + (($f -split '\\' | ForEach-Object { [Uri]::EscapeDataString($_) }) -join '/')
                        $dest = Join-Path $work $f
                        if ($f -eq 'DesktopInfo64.exe') { Save-DownloadFile $url $dest }
                        else { Write-Status ("        {0}" -f $f) Green; $wc.DownloadFile($url, $dest) }
                        if ($diFiles[$f] -and (Get-FileHash -LiteralPath $dest -Algorithm SHA256).Hash -ne $diFiles[$f]) {
                            throw "$f didn't match its expected SHA256, so nothing was installed"
                        }
                    }
                } finally { $wc.Dispose() }
                Write-Status ''; Write-Host "`r" -NoNewline
                $sig = Get-AuthenticodeSignature -LiteralPath (Join-Path $work 'DesktopInfo64.exe')
                if ($sig.Status -ne 'Valid' -or "$($sig.SignerCertificate.Subject)" -notmatch 'Glenn Stuart Delahoy') {
                    throw "DesktopInfo64.exe isn't validly signed by Glenn Delahoy ($($sig.Status)), so nothing was installed"
                }
                Write-Line '        SHA256 and signature check out' DarkGray

                # Close every running DesktopInfo (any folder, every signed-in user): one in this folder
                # locks the exe, and one from another folder would otherwise run alongside the new one.
                $running = @(Get-DesktopInfoProcesses)
                if ($running) {
                    Write-Line ("        closing DesktopInfo ({0} running)" -f $running.Count) DarkGray
                    foreach ($r in $running) { Stop-Process -Id $r.Id -Force -ErrorAction SilentlyContinue }
                    Start-Sleep -Milliseconds 800
                }
                $null = New-Item -ItemType Directory -Path (Join-Path $dir 'templates') -Force
                $oldIni = Join-Path $dir 'desktopinfo.ini'
                if (Test-Path -LiteralPath $oldIni) {
                    $bak = Join-Path $dir ('desktopinfo.ini.bak-{0:yyyyMMdd-HHmmss}' -f (Get-Date))
                    Copy-Item -LiteralPath $oldIni -Destination $bak -Force
                    Write-Line ("        old ini saved as {0}" -f (Split-Path $bak -Leaf)) DarkGray
                }
                foreach ($f in $diFiles.Keys) { Copy-Item -LiteralPath (Join-Path $work $f) -Destination (Join-Path $dir $f) -Force }
                Write-Line ("  OK      Files       {0}" -f $dir) Green

                # Start for everyone at sign-in: a shortcut in the all-users Startup folder (shell:common startup).
                $startup = [Environment]::GetFolderPath('CommonStartup')
                $lnk = Join-Path $startup 'DesktopInfo.lnk'
                $shell = New-Object -ComObject WScript.Shell
                try {
                    # Drop any other startup shortcut to DesktopInfo (all users', and this account's own)
                    # so it doesn't start twice.
                    $startups = @($startup, [Environment]::GetFolderPath('Startup')) | Where-Object { $_ } | Select-Object -Unique
                    Get-ChildItem -LiteralPath $startups -Filter *.lnk -ErrorAction SilentlyContinue | Where-Object { $_.FullName -ne $lnk } | ForEach-Object {
                        $t = try { $shell.CreateShortcut($_.FullName).TargetPath } catch { '' }
                        if ((Split-Path "$t" -Leaf) -like 'DesktopInfo*.exe') {
                            Remove-Item -LiteralPath $_.FullName -Force
                            Write-Line ("        removed the old startup shortcut {0}" -f $_.FullName) DarkGray
                        }
                    }
                    $sc = $shell.CreateShortcut($lnk)
                    $sc.TargetPath = $exe
                    $sc.WorkingDirectory = $dir
                    $sc.IconLocation = "$exe,0"
                    $sc.Description = 'DesktopInfo - system information on the desktop'
                    $sc.Save()
                } finally { [void][Runtime.InteropServices.Marshal]::ReleaseComObject($shell) }
                Write-Line ("  OK      Startup     {0}" -f $lnk) Green
            } catch {
                Write-Status ''; Write-Host "`r" -NoNewline
                Write-Line ("  FAILED: {0}" -f $_.Exception.Message) Red
                Write-Line
                return
            } finally {
                if (Test-Path -LiteralPath $work) { Remove-Item -LiteralPath $work -Recurse -Force -ErrorAction SilentlyContinue }
            }
        } elseif (-not $have -and -not $elsewhere) {
            Write-Line '  Nothing installed.' DarkGray; Write-Line; return
        } else {
            Write-Line $(if ($have) { '  Not reinstalled.' } else { '  Not installed - checking the copy that is running.' }) DarkGray
        }

        # Which copy to check: the new install, else the one running on this desktop, else C:\DesktopInfo,
        # else one running for another user.
        $target = $null
        if (-not $go) {
            $target = $procs | Where-Object Here | Select-Object -First 1
            if (-not $target -and -not $have) { $target = $procs | Select-Object -First 1 }
        }
        $useExe = if ($target) { $target.Exe } else { $exe }
        $useIni = if ($target) { $target.Ini } else { Join-Path $dir 'desktopinfo.ini' }
        if ($target -and $target.Dir -ne $dir) { Write-Line ("  Settings file: {0}" -f $useIni) DarkGray }

        # Start it first, so the Windows name and the width can be seen changing on the desktop.
        Start-DesktopInfoHere $useExe
        Repair-DesktopInfoWindowsName $useIni
        Set-DesktopInfoWidth $useIni

        if ($go) {
            Write-Line
            Write-Line '  DesktopInfo is installed and starts for every user when they sign in.' White
            $old = @($elsewhere | ForEach-Object Dir | Sort-Object -Unique)
            if ($old) { Write-Line ("  The old copy in {0} was left as it is; delete it when you no longer need it." -f ($old -join ', ')) DarkGray }
        }
        Write-Line
    }

    # ================================================================ EXTRAS
    # Options 4, 5, 12 and 19 run a one-line installer (irm <url> | iex) inside this PowerShell instead
    # of a new process. Microsoft Defender blocks a new powershell.exe whose command line is
    # "-ExecutionPolicy Bypass -Command irm <url> | iex" as a download-and-run trojan, whatever the
    # script is. The script runs in its own child scope, so it can't disturb the menu, then comes back.
    function Invoke-Remote([string]$Title, [string]$Url) {
        Write-Line ("  {0}" -f $Title.ToUpper()) Green
        Write-Line ("  Loading {0} ..." -f $Url) DarkGray
        Write-Line
        try {
            $script = Invoke-RestMethod -UseBasicParsing -Uri $Url
            & ([scriptblock]::Create([string]$script))
        } catch [System.Management.Automation.PipelineStoppedException] { throw }
        catch {
            Write-Line ("  Couldn't run {0}: {1}" -f $Title, $_.Exception.Message) Red
        }
        Write-Line
    }

    # Sets the default color scheme for every Windows Terminal profile (profiles.defaults.colorScheme),
    # the same as Settings > Color schemes > Set as default. Terminal picks the change up live.
    # CGA's colors, copied from Windows Terminal's defaults.json.
    $cgaScheme = [ordered]@{
        name = 'CGA'; foreground = '#AAAAAA'; background = '#000000'; cursorColor = '#00AA00'; selectionBackground = '#FFFFFF'
        black = '#000000'; red = '#AA0000'; green = '#00AA00'; yellow = '#AA5500'; blue = '#0000AA'; purple = '#AA00AA'; cyan = '#00AAAA'; white = '#AAAAAA'
        brightBlack = '#555555'; brightRed = '#FF5555'; brightGreen = '#55FF55'; brightYellow = '#FFFF55'; brightBlue = '#5555FF'; brightPurple = '#FF55FF'; brightCyan = '#55FFFF'; brightWhite = '#FFFFFF'
    }
    function Set-TerminalColorScheme([string]$Scheme, $Colors) {
        $paths = @(
            "$env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json"
            "$env:LOCALAPPDATA\Packages\Microsoft.WindowsTerminalPreview_8wekyb3d8bbwe\LocalState\settings.json"
            "$env:LOCALAPPDATA\Microsoft\Windows Terminal\settings.json"
        ) | Where-Object { Test-Path -LiteralPath $_ }
        if (-not $paths) {
            Write-Line ("  Color scheme: no Windows Terminal settings found yet; open Terminal once, then run this again.") Yellow
            return
        }
        foreach ($path in $paths) {
            try {
                $raw = [IO.File]::ReadAllText($path)
                try { $json = $raw | ConvertFrom-Json -ErrorAction Stop }
                catch {
                    # Terminal allows // comment lines; drop whole-line comments and retry.
                    $json = (($raw -split "`r?`n") | Where-Object { $_ -notmatch '^\s*//' }) -join "`n" | ConvertFrom-Json -ErrorAction Stop
                }
                if (-not $json.PSObject.Properties['profiles'] -or $null -eq $json.profiles) {
                    $json | Add-Member -NotePropertyName profiles -NotePropertyValue ([pscustomobject]@{}) -Force
                }
                if ($json.profiles -is [array]) {
                    $json.profiles = [pscustomobject]@{ defaults = [pscustomobject]@{}; list = $json.profiles }
                }
                if (-not $json.profiles.PSObject.Properties['defaults'] -or $null -eq $json.profiles.defaults) {
                    $json.profiles | Add-Member -NotePropertyName defaults -NotePropertyValue ([pscustomobject]@{}) -Force
                }
                $d = $json.profiles.defaults
                # Older Terminal versions (a clean Windows 11 install) don't have every built-in scheme,
                # so add the scheme's colors unless settings.json already defines one with that name.
                $schemes = @()
                if ($json.PSObject.Properties['schemes'] -and $null -ne $json.schemes) { $schemes = @($json.schemes) }
                $needDef = $Colors -and -not ($schemes | Where-Object { $_.PSObject.Properties['name'] -and $_.name -eq $Scheme })
                if (-not $needDef -and $d.PSObject.Properties['colorScheme'] -and $d.colorScheme -eq $Scheme) {
                    Write-Line ("  Color scheme: already {0}." -f $Scheme) Green
                    continue
                }
                if ($needDef) { $json | Add-Member -NotePropertyName schemes -NotePropertyValue (@($schemes) + [pscustomobject]$Colors) -Force }
                $d | Add-Member -NotePropertyName colorScheme -NotePropertyValue $Scheme -Force
                [IO.File]::WriteAllText($path, ($json | ConvertTo-Json -Depth 64), (New-Object Text.UTF8Encoding $false))
                Write-Line ("  Color scheme: set to {0}." -f $Scheme) Green
            } catch {
                Write-Line ("  Color scheme: couldn't update {0}: {1}" -f $path, $_.Exception.Message) Red
            }
        }
        Write-Line
    }

    # ================================================================ 21. INSTALL RUSTYRAR
    # RustyRAR (archive manager) from its GitHub releases; it isn't in winget. Its NSIS installer is
    # per-user (AppData\Local\Programs\RustyRAR), x64 only and not code-signed, so the download is
    # checked against the release's SHA256SUMS.txt. /S installs with no questions.
    function Get-RustyRarInstall {
        $r = Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\RustyRAR' -ErrorAction SilentlyContinue
        $dir = "$($r.InstallLocation)".Trim('"', ' ')
        if (-not $dir) { $dir = Join-Path $env:LOCALAPPDATA 'Programs\RustyRAR' }
        $exe = Join-Path $dir 'rustyrar-desktop.exe'
        $ver = $null
        if ($r -and (Test-Path -LiteralPath $exe)) { try { $ver = [version]"$($r.DisplayVersion)" } catch { $ver = [version]'0.0' } }
        [pscustomobject]@{ Version = $ver; Dir = $dir; Exe = $exe }
    }
    # RustyRAR won't start without Microsoft's Visual C++ runtime, which a new Windows doesn't have and
    # its installer doesn't add. Offers to install it from Microsoft if it's missing.
    function Install-VcRuntimeIfMissing {
        $sys = Join-Path $env:SystemRoot 'System32'
        $missing = @('msvcp140.dll', 'vcruntime140.dll', 'vcruntime140_1.dll' | Where-Object { -not (Test-Path -LiteralPath (Join-Path $sys $_)) })
        if (-not $missing.Count) { return }
        Write-Line ("  RustyRAR needs the Microsoft Visual C++ runtime, which isn't installed (no {0})." -f ($missing -join ', ')) Yellow
        $a = Read-Host '  Install it from Microsoft now? [Y/n]'
        if ("$a".Trim() -match '^n') { Write-Line '  Not installed, so RustyRAR may not start.' Yellow; return }
        $vc = Join-Path $env:TEMP 'wu-vc_redist.x64.exe'
        try {
            Save-DownloadFile 'https://aka.ms/vs/17/release/vc_redist.x64.exe' $vc
            $sig = Get-AuthenticodeSignature -LiteralPath $vc
            if ($sig.Status -ne 'Valid' -or $sig.SignerCertificate.Subject -notmatch 'O=Microsoft Corporation') { throw 'the download isn''t validly signed by Microsoft' }
            $p = Start-Process -FilePath $vc -ArgumentList '/install', '/passive', '/norestart' -PassThru
            $null = $p.Handle
            $p.WaitForExit()
            switch ([int]$p.ExitCode) {
                0       { Write-Line '  Visual C++ runtime installed.' Green }
                1638    { Write-Line '  A newer Visual C++ runtime is already installed.' Green }
                3010    { Write-Line '  Visual C++ runtime installed - restart Windows to finish.' Yellow }
                default { Write-Line ("  Visual C++ runtime install FAILED (code {0}), so RustyRAR may not start." -f $p.ExitCode) Red }
            }
        } catch {
            Write-Line
            Write-Line ("  Visual C++ runtime FAILED: {0}" -f $_.Exception.Message) Red
        } finally {
            Remove-Item -LiteralPath $vc -Force -ErrorAction SilentlyContinue
        }
    }
    function Install-RustyRar {
        Write-Heading 'INSTALL RUSTYRAR'
        $cpu = if ($env:PROCESSOR_ARCHITEW6432) { $env:PROCESSOR_ARCHITEW6432 } else { $env:PROCESSOR_ARCHITECTURE }
        if ($cpu -eq 'x86' -or ($cpu -eq 'ARM64' -and [Environment]::OSVersion.Version.Build -lt 22000)) {
            Write-Line '  RustyRAR is x64 only, so it can''t run on this Windows.' Red; Write-Line; return
        }
        $have = Get-RustyRarInstall
        Write-Status '  Checking GitHub for the latest RustyRAR...'
        $rel = $null; $why = ''
        try { $rel = Invoke-RestMethod -UseBasicParsing 'https://api.github.com/repos/Sujalx77/Rustyrar/releases/latest' -ErrorAction Stop }
        catch { $why = $_.Exception.Message }
        Write-Status ''
        Write-Host "`r" -NoNewline
        if (-not $rel) { Write-Line "  Couldn't reach GitHub: $why" Red; Write-Line; return }
        $latestText = ([string]$rel.tag_name).TrimStart('v')
        $latest = try { [version]$latestText } catch { $null }
        Write-Line ('  {0,-11}' -f 'Installed') White -NoNewline
        Write-Line $(if ($have.Version) { "$($have.Version)  ($($have.Dir))" } else { 'not installed' }) Gray
        Write-Line ('  {0,-11}' -f 'Latest') White -NoNewline
        Write-Line ("{0}  (GitHub, {1:d MMM yyyy})" -f $latestText, [datetime]$rel.published_at) Gray
        Write-Line ('  {0,-11}' -f 'For') White -NoNewline
        Write-Line ("{0} only (its installer is per account)" -f $env:USERNAME) Gray
        Write-Line

        $verb = 'installed'
        if ($have.Version) {
            if ($latest -and $have.Version -ge $latest) {
                Write-Line '  RustyRAR is already up to date.' Green
                $a = Read-Host '  Reinstall it? [y/N]'
                if ("$a".Trim() -notmatch '^y') { Install-VcRuntimeIfMissing; Write-Line; return }
                $verb = 'reinstalled'
            } else {
                $a = Read-Host ("  Update RustyRAR {0} to {1}? [Y/n]" -f $have.Version, $latestText)
                if ("$a".Trim() -match '^n') { Write-Line '  Left as it is.' DarkGray; Write-Line; return }
                $verb = 'updated'
            }
        }

        $setupName = "RustyRAR-v$latestText-windows-x64-setup.exe"
        $setupAsset = $rel.assets | Where-Object name -eq $setupName
        $sumAsset = $rel.assets | Where-Object name -eq 'SHA256SUMS.txt'
        if (-not $setupAsset -or -not $sumAsset) { Write-Line "  This release has no $setupName or no SHA256SUMS.txt." Red; Write-Line; return }

        $setup = Join-Path $env:TEMP $setupName
        try {
            Write-Line "  Downloading $setupName" White
            Save-DownloadFile $setupAsset.browser_download_url $setup
            $wc = New-Object Net.WebClient; $wc.Headers['User-Agent'] = 'wu'
            try { $sums = $wc.DownloadString($sumAsset.browser_download_url) } finally { $wc.Dispose() }
            $want = $sums -split "`r?`n" | Where-Object { $_ -match "^\s*([0-9a-fA-F]{64})\s+\*?(\S*/)?$([regex]::Escape($setupName))\s*$" } | ForEach-Object { $Matches[1] } | Select-Object -First 1
            if (-not $want) { throw "SHA256SUMS.txt has no entry for $setupName" }
            if (-not (Test-Path -LiteralPath $setup)) { throw 'the download has gone: your antivirus may have removed it' }
            if ((Get-FileHash -LiteralPath $setup -Algorithm SHA256 -ErrorAction Stop).Hash -ne $want) { throw 'the download didn''t match its published SHA256, so it wasn''t installed' }
            Write-Line '        SHA256 matches the published hash' DarkGray
            Write-Line

            # The installer force-closes RustyRAR (every window, every user) even in the middle of an
            # archive, so ask first. Its command-line rustyrar.exe would also lock the files.
            $open = @(Get-Process -Name 'rustyrar-desktop' -ErrorAction SilentlyContinue) +
                    @(Get-Process -Name 'rustyrar' -ErrorAction SilentlyContinue | Where-Object { $_.Path -eq (Join-Path $have.Dir 'rustyrar.exe') })
            $reopen = $false
            if ($open.Count) {
                Write-Line '  RustyRAR is open. Let anything it''s extracting or compressing finish first.' Yellow
                $a = Read-Host '  Close it and carry on? [y/N]'
                if ("$a".Trim() -notmatch '^y') { Write-Line '  Nothing was changed.' Yellow; Write-Line; return }
                $me = [Diagnostics.Process]::GetCurrentProcess().SessionId
                $reopen = [bool]($open | Where-Object { $_.Name -eq 'rustyrar-desktop' -and $_.SessionId -eq $me })
                $open | Stop-Process -Force -ErrorAction SilentlyContinue
                $open | Wait-Process -Timeout 15 -ErrorAction SilentlyContinue
            }
            # A silent install skips a file that's in use without saying so, so check that first.
            foreach ($f in $have.Exe, (Join-Path $have.Dir 'rustyrar.exe')) {
                if (-not (Test-Path -LiteralPath $f)) { continue }
                try { [IO.File]::Open($f, 'Open', 'ReadWrite', 'None').Dispose() }
                catch { throw "$f is in use or can't be written to" }
            }

            # The installer always makes a desktop shortcut. If you'd deleted yours, keep it that way.
            $lnk = Join-Path ([Environment]::GetFolderPath('Desktop')) 'RustyRAR.lnk'
            $dropLnk = $have.Version -and -not (Test-Path -LiteralPath $lnk)

            $sw = [Diagnostics.Stopwatch]::StartNew(); $i = 0
            $p = Start-Process -FilePath $setup -ArgumentList '/S' -PassThru
            $null = $p.Handle
            while (-not $p.HasExited) {
                Write-Status ("  {0} Installing RustyRAR {1}...  {2}" -f $spin[$i++ % 4], $latestText, (Format-Elapsed $sw.Elapsed))
                Start-Sleep -Milliseconds 150
            }
            $p.WaitForExit()
            Write-Status ''
            Write-Host "`r" -NoNewline
            $code = [int]$p.ExitCode
            $now = Get-RustyRarInstall
            if ($code -ne 0) { throw "the installer stopped with code $code" }
            if (-not $now.Version -or ($latest -and $now.Version -lt $latest)) {
                throw ("the installer finished, but the version is {0}" -f $(if ($now.Version) { "still $($now.Version)" } else { 'not showing as installed. Your antivirus may have blocked it' }))
            }
            if ($dropLnk) { Remove-Item -LiteralPath $lnk -Force -ErrorAction SilentlyContinue }
            Write-Line ("  RustyRAR {0} {1}  ({2})" -f $now.Version, $verb, (Format-Elapsed $sw.Elapsed)) Green
            Install-VcRuntimeIfMissing
            if ($reopen) {
                # Through Explorer, so it doesn't run as administrator.
                Start-Process -FilePath (Join-Path $env:SystemRoot 'explorer.exe') -ArgumentList "`"$($now.Exe)`""
            } else {
                Write-Line '  Open it from the Start menu, or right-click an archive (on Windows 11, under Show more options).' DarkGray
            }
        } catch {
            Write-Status ''
            Write-Host "`r" -NoNewline
            Write-Line ("  FAILED: {0}" -f $_.Exception.Message) Red
            if ($_.Exception.Message -match 'virus|unwanted') {
                Write-Line '  RustyRAR isn''t code-signed, so antivirus can block it. Nothing was turned off to get round that.' Yellow
            }
        } finally {
            Remove-Item -LiteralPath $setup -Force -ErrorAction SilentlyContinue
        }
        Write-Line
    }

    # ================================================================ MENU
    $os = Get-CimInstance Win32_OperatingSystem -ErrorAction SilentlyContinue
    Write-Line
    if ($os) { Write-Line ("  {0}  build {1}" -f $os.Caption, $os.BuildNumber) DarkGray; Write-Line }

    # Options given on the command line skip the menu.
    if ($Winget) { Invoke-WingetPart; return }
    if ($Store)  { Invoke-StorePart; return }
    if ($WindowsUpdate -or $ListOnly -or $Install -or $AutoReboot) { Invoke-WindowsUpdatePart; return }

    $menu = @(
        'Windows Update CLI'
        'Winget Update CLI'
        'Store Update CLI'
        'OhMyPosh Terminal Setup and Theme'
        'Chris Titus Windows Utility'
        'Repair Windows'
        'Clean Up Disk Space'
        'Update History'
        'System Information'
        'Install Store and Winget (LTSC/Server)'
        'Apply Windows Tweaks'
        'VMware Tools Installer & Updater'
        'Enable SSH to this Computer'
        'Enable RDP Connections to this Computer'
        'Debloat Microsoft Edge'
        'Terminal (Admin) Shortcut'
        'Install PDFcraft (all users / update check off)'
        'Install Zed Editor with OLED Theme'
        'Install OLED Theme for Windows 11 (Windhawk)'
        'Install DesktopInfo (all users / startup)'
        'Install RustyRAR'
    )
    while ($true) {
        $w = Get-ConsoleWidth
        Write-Line '  WINDOWS CLI MENU' Green
        Write-Line ('  ' + ('-' * ($w - 4))) DarkGray
        for ($m = 0; $m -lt $menu.Count; $m++) {
            Write-Line ('  {0,3}  ' -f ($m + 1)) White -NoNewline
            Write-Line $menu[$m] Gray
        }
        Write-Line
        Write-Line ('  {0,3}  ' -f 'r') White -NoNewline
        Write-Line 'Reboot' Gray
        Write-Line ('  {0,3}  ' -f 'q') White -NoNewline
        Write-Line 'Quit' Gray
        Write-Line
        $choice = ([string](Read-Host '  Selection [1]')).Trim()
        Write-Line
        if ($choice -match '^(q|x|quit|exit)$') { return }   # x is a silent extra, not shown in the menu
        elseif ($choice -match '^1?$') { Invoke-WindowsUpdatePart }
        elseif ($choice -eq '2') { Invoke-WingetPart }
        elseif ($choice -eq '3') { Invoke-StorePart }
        elseif ($choice -eq '4') {
            # No working winget (a new Server 2022 or LTSC): offer option 10 first, which shows what's
            # installed and asks [Y/n] itself. The installer can manage without it, but this sets winget
            # up properly for all users.
            $wgOk = $false
            $wgPath = Join-Path $env:LOCALAPPDATA 'Microsoft\WindowsApps\winget.exe'
            if (Test-Path $wgPath) { try { $null = & $wgPath --version 2>$null; $wgOk = ($LASTEXITCODE -eq 0) } catch { } }
            if (-not $wgOk) {
                Write-Line "  winget isn't installed (or doesn't run) - option 10 can install it first:" Yellow
                Write-Line
                Invoke-AppInstallerPart
            }
            Invoke-Remote 'OhMyPosh Terminal Setup and Theme' 'https://raw.githubusercontent.com/andrewpayne68/windows-terminal-ohmyposh/main/install.ps1'
            Set-TerminalColorScheme 'CGA' $cgaScheme
        }
        elseif ($choice -eq '5') { Invoke-Remote 'Chris Titus Windows Utility' 'https://christitus.com/win' }
        elseif ($choice -eq '6') { Invoke-RepairPart }
        elseif ($choice -eq '7') { Invoke-CleanupPart }
        elseif ($choice -eq '8') { Invoke-HistoryPart }
        elseif ($choice -eq '9') { Show-SystemInfo }
        elseif ($choice -eq '10') { Invoke-AppInstallerPart }
        elseif ($choice -eq '11') { Invoke-TweaksPart }
        elseif ($choice -eq '18') { Install-ZedEditor }
        elseif ($choice -eq '13') { Enable-SshServer }
        elseif ($choice -eq '14') { Enable-RdpServer }
        elseif ($choice -eq '15') { Invoke-EdgeDebloat }
        elseif ($choice -eq '16') { Install-AdminTerminalShortcut }
        elseif ($choice -eq '17') { Install-PdfCraft }
        elseif ($choice -eq '12') { Invoke-Remote 'VMware Tools Installer & Updater' 'https://andrewpayne68.github.io/vmtools' }
        elseif ($choice -eq '19') { Invoke-Remote 'Install OLED Theme for Windows 11 (Windhawk)' 'https://andrewpayne68.github.io/theme' }
        elseif ($choice -eq '20') { Install-DesktopInfo }
        elseif ($choice -eq '21') { Install-RustyRar }
        elseif ($choice -eq 'y') {
            # Hidden: update everything with no questions. -Install All makes each part pick
            # everything and skip its prompts (including Windows Update's restart question).
            Write-Line '  UPDATE EVERYTHING: Windows Update, Store and winget, no questions asked' Green
            Write-Line
            $Install = @('All')
            try {
                foreach ($part in 'Invoke-WindowsUpdatePart', 'Invoke-StorePart', 'Invoke-WingetPart') {
                    try { & $part }
                    catch [System.Management.Automation.PipelineStoppedException] { throw }
                    catch { Write-Line ("  {0} stopped: {1}" -f $part, $_.Exception.Message) Red; Write-Line }
                }
            } finally { $Install = $null }
            Write-Line '  UPDATE EVERYTHING finished.' Green
            try { if ((New-Object -ComObject Microsoft.Update.SystemInfo).RebootRequired) { Write-Line '  Windows needs a restart to finish its updates: press r.' Yellow } } catch {}
            Write-Line
        }
        elseif ($choice -match '^(r|reboot)$') {
            # Restart-Computer -Force signs everyone out and closes their apps without asking.
            Write-Line '  REBOOT THIS COMPUTER' Green
            Write-Line '  This restarts Windows now. Anyone signed in is signed out and unsaved work is lost.' Yellow
            Write-Line
            $a = Read-Host '  Are you sure? (y/N)'
            if ($a -match '^\s*(y|yes)\s*$') {
                Write-Line '  Restarting...' Yellow
                Restart-Computer -Force
                return
            }
            Write-Line '  Not restarted.' DarkGray
            Write-Line
        }
        else { Write-Line '  Please enter a number from 1 to 21, r or q.' Yellow; Write-Line; continue }
        Write-Line ('  ' + ('=' * ((Get-ConsoleWidth) - 4))) DarkGray
        Write-Line
    }
}

Invoke-WUCli @args
