# AURUM — Precision Disk Cleaner

A premium, safety-first local disk-cleaning desktop app for Windows. It
aggressively reclaims space from developer caches and temporary junk while
treating the operating system as strictly off-limits.

Black-and-gold cinematic UI built with **PySide6 (Qt 6)**.

## Highlights

- **Ironclad safety.** A hard blacklist means the app never scans, lists, or
  deletes anything inside `C:\Windows`, `C:\ProgramData\Microsoft`, `System32`,
  `SysWOW64`, `WinSxS`, `Program Files`, your personal document folders, or
  system files like `pagefile.sys` / `hiberfil.sys`. Every path is re-checked
  right before deletion, and symlinks/junctions are never followed.
- **Fast multi-threaded scanner.** Sources are scanned concurrently with a
  thread pool using `os.scandir` for minimal syscalls.
- **You are always in control.** Nothing is auto-deleted. Results are shown in
  an organized, checkable tree grouped by category; you confirm before anything
  is removed.
- **Recycle Bin by default.** Deletions are recoverable unless you flip the
  toggle to permanent.

## Largest Files (whole-drive)

Click **LARGEST FILES** to find the biggest files on C:.

- **Turbo backend:** if **WizTree** or **Everything (`es.exe`)** is installed,
  it uses their NTFS Master File Table index — results in seconds.
- **Fallback:** otherwise a fast, multi-threaded breadth-first `os.scandir`
  walk (the WinDirStat approach).
- **Precision:** skips cloud placeholders/reparse points, de-duplicates
  hard-linked files by physical identity, and shows both logical and on-disk
  (compression/sparse-aware) size.
- Double-click to reveal a file in Explorer; tick files and delete straight to
  the Recycle Bin (system-protected paths are always skipped by the safety
  gate).

## System Analysis (protected zones)

Click **SYSTEM ANALYSIS** to open a read-only report on the areas the cleaner
will never hand-delete (`C:\Windows`, `WinSxS`, `System32`, `Program Files`,
`ProgramData\Microsoft`). It:

- Measures reclaimable space in Windows Temp, Update cache, Delivery
  Optimization, WER, Windows Logs, Prefetch, `Windows.old`, and old Defender
  definitions.
- Runs `DISM /AnalyzeComponentStore` to report the **true** WinSxS size and
  whether cleanup is recommended (folder size in Explorer is misleading because
  of hard-links).
- Delegates actual removal to Microsoft's own safe tools: **DISM
  StartComponentCleanup** and **Disk Cleanup (cleanmgr)**. It never deletes
  system files itself.

WinSxS analysis/cleanup requires running the app as Administrator.

## Target zones (safe to purge)

Temp files · Python/pip cache · Node/npm/Yarn caches · Browser caches
(Chrome/Edge/Brave/Firefox, all profiles) · Unity / game-dev caches ·
crash dumps & error reports · stray `.log`/`.dmp`/`.etl` files · Gradle/NuGet
caches.

## Install & run

```powershell
cd disk-cleaner
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python main.py
```

Or double-click **`run.bat`** (creates the venv and installs deps on first run).

> Some system-owned caches require elevation. Running normally is fine and
> safe; running as Administrator simply lets a few extra files be removed.
> Locked files (e.g. an open browser's cache) are safely skipped.

## Project structure

```
disk-cleaner/
├─ main.py                 # entry point
├─ requirements.txt
├─ run.bat                 # one-click launcher (Windows)
├─ core/
│  ├─ safety.py            # ironclad blacklist + guards
│  ├─ targets.py           # safe-to-purge category definitions
│  ├─ scanner.py           # multi-threaded scan engine
│  ├─ cleaner.py           # Recycle Bin / permanent deletion engine
│  ├─ bigfiles.py          # whole-drive largest-files finder (turbo + fast)
│  ├─ system_tools.py      # read-only protected-zone analyzer (DISM/cleanmgr)
│  ├─ winattrs.py          # cloud/reparse detection, physical on-disk size
│  └─ utils.py             # size formatting, disk usage
└─ ui/
   ├─ theme.py             # black-and-gold palette + stylesheet
   ├─ widgets.py           # animated toggle switch, shadows
   ├─ bigfiles_dialog.py   # Largest Files view
   ├─ system_dialog.py     # System Analysis view
   └─ main_window.py       # window layout + logic wiring
```

## Safety model in one line

Whitelist of known-disposable folders **plus** an authoritative denylist gate
on every single deletion — when in doubt, a path is protected and left alone.
