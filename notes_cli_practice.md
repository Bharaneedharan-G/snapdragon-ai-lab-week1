# Command-Line & File Navigation Practice Notes

- **Student:** Bharaneedharan G (`7376252IT125`)
- **Shell:** Windows PowerShell
- **Date:** 2026-12-26

## Common Navigation & Inspection Commands Practised
| Command | Purpose | Example |
|---|---|---|
| `Get-Location` (or `pwd`) | Show current working directory | `pwd` |
| `Get-ChildItem` (or `ls` / `dir`) | List files and folders | `Get-ChildItem -Force` |
| `Set-Location` (or `cd`) | Change directory | `cd "c:\Bharanee\open hiring"` |
| `cd ..` | Move up one parent folder | `cd ..` |
| `New-Item -ItemType Directory` (or `mkdir`) | Create a new folder | `mkdir practice-test` |
| `git --version` | Verify Git installation | `git version 2.53.0.windows.2` |
| `code --version` | Verify VS Code CLI | `1.151.1` |

## Practical Observation
- Running `python --version` in PowerShell triggered the Windows Store alias (`WindowsApps\python.exe`), while the actual Python `3.15.0` installation is at `C:\Users\kalai\AppData\Local\Programs\Python\Python315\python.exe`. Knowing how to check `where.exe python` helps diagnose PATH issues.
