# Remove-UserProfiles

PowerShell script that deletes all local user profiles on a Windows device except a whitelist you define. Built for end-of-year cleanup of shared student devices, where profiles accumulate all school year — eating disk space, slowing sign-ins, and leaving prior students' cached data on machines other students use.

## What it does

- Enumerates all non-special local user profiles via `Win32_UserProfile`
- Keeps any profile named in the `$ProfilesToKeep` whitelist
- Skips profiles that are currently loaded (user signed in) to avoid data loss
- Deletes everything else and prints a summary: deleted / skipped / errors

## Safety

- Requires elevation — exits immediately if not run as Administrator
- Whitelist protects system and admin profiles (`Default`, `Public`, plus your own admin accounts — replace the placeholders in the script with yours before deploying)
- Loaded profiles are never touched
- Per-profile error handling, so one failure doesn't stop the run

## Usage

1. Edit `$ProfilesToKeep` at the top of the script to list the profiles that must survive.
2. Run elevated, or deploy through your RMM (written for Action1-style deployment):

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\Remove-UserProfiles.ps1
