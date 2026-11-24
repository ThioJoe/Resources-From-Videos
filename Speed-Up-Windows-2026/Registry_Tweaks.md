# Windows Registry Tweaks

Paste into Command Prompt. Sign out or reboot afterward for the changes to apply.

## Menu Show Delay (100 ms)

```bat
reg add "HKCU\Control Panel\Desktop" /v MenuShowDelay /t REG_SZ /d 100 /f
```

## Mouse Hover Time (250 ms)

```bat
reg add "HKCU\Control Panel\Mouse" /v MouseHoverTime /t REG_SZ /d 250 /f
```

## Remove Startup App Delay

```bat
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Serialize" /v StartupDelayInMSec /t REG_DWORD /d 1 /f & reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Serialize" /v WaitForIdleState /t REG_DWORD /d 0 /f
```

## Disable Power Throttling (desktops only, run as admin)

```bat
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Power\PowerThrottling" /v PowerThrottlingOff /t REG_DWORD /d 1 /f
```

---

# Undo

## Menu Show Delay (default 400 ms)

```bat
reg add "HKCU\Control Panel\Desktop" /v MenuShowDelay /t REG_SZ /d 400 /f
```

## Mouse Hover Time (default 400 ms)

```bat
reg add "HKCU\Control Panel\Mouse" /v MouseHoverTime /t REG_SZ /d 400 /f
```

## Restore Startup App Delay

```bat
reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Serialize" /v StartupDelayInMSec /f & reg delete "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Serialize" /v WaitForIdleState /f
```

## Re-enable Power Throttling (run as admin)

```bat
reg delete "HKLM\SYSTEM\CurrentControlSet\Control\Power\PowerThrottling" /v PowerThrottlingOff /f
```
