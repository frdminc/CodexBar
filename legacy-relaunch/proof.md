# First-upgrade proof for CodexBar PR 5209

The repair is in local commit `8dec5cb5a036c621f48d6d868b27d893a3e95fa6`. All installed-app tests ran in the macOS guest. The host app stayed at PID 85619 and the guest is stopped.

| Incoming bundle | Outgoing v0.85.0 PID | Old PID stayed alive after starting its relaunch shell | Result |
|---|---:|---:|---|
| `f4891b393` | 736 | 5.669 s | The incoming process exited and the guest had no running CodexBar. |
| `8dec5cb5a` | 1154 | 5.586 s | PID 1358 finished AppKit startup and was the only running instance. |

Both runs started the signed v0.85.0 executable and invoked its own updater through About. The old process called the guest-only cask fixture and spawned the original one-second relaunch shell. The fixture supplied the bundle swap. After v0.85.0 started, its on-disk version was temporarily lowered to expose the Update button against the current v0.85.0 cask listing. The guest paused the outgoing app’s real loopback HTTP helper to reproduce AppKit’s deferred shutdown. The candidate was an ad-hoc-signed app bundle with a freshly built release executable and the standard packaged framework search path.

The repaired app kept the synthetic Color by provider and Merge Icons preferences. Opening a separately staged copy with `open -n -g -W` returned 0 in 1.545 seconds and left PID 1358 alone. The focused Swift suite passed 12 tests. `make check` passed with `BASH_ENV` unset, and SwiftFormat and strict SwiftLint passed on both touched files.

[Baseline receipt](baseline-receipt.json) · [Fixed receipt](fixed-receipt.json) · [Duplicate launch](fixed-duplicate-receipt.log)

[Update button](repaired-update-button.png) · [Before menu](repaired-before-menu.png) · [After menu](repaired-after-menu.png) · [Before setting](repaired-before-setting.png) · [After setting](repaired-after-setting.png)
