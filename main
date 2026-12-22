# ============================================================
# Deletes all local user profiles NOT in the whitelist below.
# Intended for deployment via Action1 or similar RMM tools.
# ============================================================

# --- Whitelist: Profiles to KEEP ----------------------------
$ProfilesToKeep = @(
    "Default",
    "Public",
    "LocalAdmin" #Use your own Admin accounts
)
# ------------------------------------------------------------

# Requires elevation
if (-not ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator)) {
    Write-Error "This script must be run as Administrator. Exiting."
    exit 1
}

Write-Output "=============================="
Write-Output " Profile Cleanup Started      "
Write-Output "=============================="
Write-Output "Profiles to KEEP: $($ProfilesToKeep -join ', ')"
Write-Output ""

# Get all non-special user profiles via WMI
$AllProfiles = Get-WmiObject -Class Win32_UserProfile | Where-Object { $_.Special -eq $false }

$deleted  = 0
$skipped  = 0
$errors   = 0

foreach ($profile in $AllProfiles) {

    $profileName = Split-Path -Leaf $profile.LocalPath

    if ($ProfilesToKeep -contains $profileName) {
        Write-Output "[KEEP]    Skipping profile: $profileName  ($($profile.LocalPath))"
        $skipped++
        continue
    }

    # Skip profiles that are currently loaded (user is logged in)
    if ($profile.Loaded) {
        Write-Warning "[LOADED]  Profile '$profileName' is currently in use. Skipping to avoid data loss."
        $skipped++
        continue
    }

    try {
        Write-Output "[DELETE]  Removing profile: $profileName  ($($profile.LocalPath))"
        $profile.Delete()
        Write-Output "          Successfully deleted: $profileName"
        $deleted++
    }
    catch {
        Write-Warning "[ERROR]   Failed to delete profile '$profileName': $_"
        $errors++
    }
}

Write-Output ""
Write-Output "=============================="
Write-Output " Summary                      "
Write-Output "=============================="
Write-Output "  Deleted:  $deleted"
Write-Output "  Skipped:  $skipped"
Write-Output "  Errors:   $errors"
Write-Output "=============================="
