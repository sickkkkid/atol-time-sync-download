# ATOL Time Sync

Android app for setting an ATOL 22F cash register clock from Internet time.

## Download

[Download the latest APK](https://github.com/sickkkkid/atol-time-sync-download/releases/latest/download/ATOL-Time-Sync-pilot.apk)

The app uses Internet NTP time and sets the register to Moscow time (UTC+3), regardless of the tablet timezone. It needs Internet access to UDP port 123. It leaves the register unchanged while a shift is open or when Internet time is unavailable. The daily 06:00 run still follows the tablet clock and timezone.

Fixed Moscow time can be wrong for fiscal receipts at locations in other timezones. Use only where UTC+3 is intended. Verify at one location before wider rollout.
