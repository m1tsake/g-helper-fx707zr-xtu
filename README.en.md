# G-Helper · FX707ZR XTU

**ASUS TUF Gaming F17 FX707ZR** · [中文](README.md) · [Source](https://github.com/m1tsake/g-helper/tree/15f68e924d3514146c4d1321c1332e5dcf1a06a8) · [Measurements](tests/README.md)

On one FX707ZR, CPU power limits had little effect with automatic fans. Applying a custom fan curve could stop the GPU fan. This experimental build adds an option in **Fans + Power** to set PL1 and PL2 through Intel XTU while the BIOS controls the fans.

This is an unofficial modification of [G-Helper v0.291 by seerge and contributors](https://github.com/seerge/g-helper/releases/tag/v0.291), briefly tested on one laptop. For other models, use [upstream G-Helper](https://github.com/seerge/g-helper/releases).

> [!IMPORTANT]
> **XTU 7.14.x is checked at runtime. XTU 10.x is unsupported.** Only **7.14.2.71** has hardware test data. Other 7.14.x versions, including 7.14.2.135, are experimental and untested on hardware. The i7-12700H is outside [Intel’s supported platforms](https://www.intel.com/content/www/us/en/download/17881/intel-extreme-tuning-utility-intel-xtu.html). If XTU is unavailable, skip this build and keep your security settings enabled.

**[Download for Windows x64](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/download/v0.291-xtu.2/GHelper-FX707ZR-XTU-v0.291-xtu.2-win-x64.zip)** · [Pre-release notes](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/tag/v0.291-xtu.2) · [SHA-256](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/download/v0.291-xtu.2/SHA256SUMS.txt) · [Full application source ZIP](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/download/v0.291-xtu.2/GHelper-FX707ZR-XTU-v0.291-xtu.2-source.zip)

## XTU compatibility

| Version | Evidence |
| --- | --- |
| 7.14.2.71 | Earlier build tested for writes, readback and restore. New read-only interface probe passed on the same unit. |
| Other 7.14.x, including 7.14.2.135 | Experimental runtime detection. Synthetic tests only, no installation or hardware tests on these versions. |
| 10.x and other series | Rejected. Intel targets newer Core Ultra platforms with 10.x. |

[7.14.2.135 release notes](https://downloadmirror.intel.com/873886/XTU-7.14.2.135-ReleaseNotes.pdf) describe driver and OS changes without guaranteeing this interface. The bridge checks matching client and service versions, batch method, control names, units, live tuning and allowed values. No fallback to ASUS CPU writes on failure. From the extracted application source root, run `& .\app\Mode\XtuBridge.ps1 -ProbeOnly` in elevated Windows PowerShell 5.1 for a read-only check. A pass does not guarantee a successful write.

## Try it

1. Use Windows x64, the [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), ASUS System Control Interface and Windows PowerShell 5.1. XTU must be installed in its default location with **XTU3SERVICE** running. The XTU window can stay closed. Avoid competing power tools. A busy XTU session, boot profile restoration or unavailable controls will prevent tuning.
2. Back up the official executable and `%APPDATA%\GHelper\config.json`. Both builds share settings. In the official app, turn off custom fan curves and power limits for each mode you use. Confirm normal automatic fan behavior, then exit from the tray. If cooling is abnormal, stop the workload and resolve that first.
3. Verify the ZIP with `Get-FileHash -Algorithm SHA256 .\GHelper-FX707ZR-XTU-v0.291-xtu.2-win-x64.zip`. Extract to a separate folder, plug in AC and run the unsigned `GHelper.exe` as administrator. Keep one instance running and leave startup settings alone during the trial.
4. In **Fans + Power**, select **Intel XTU limits · BIOS fans** first. Confirm fan controls are disabled. Set PL1 and PL2, then enable **Apply Power Limits**. The XTU switch is global. Power settings are per mode. The code checks 5 ≤ PL1 ≤ 90 and PL1 ≤ PL2 ≤ 115 W, subject to hardware support. These are validation bounds, not recommended settings.
5. Check the on-screen readback. A checkmark confirms the values at the time of the write. Actual watts can differ and firmware may change the limits later. Watch both fans and temperatures during a brief test. Stop the load immediately if cooling is abnormal.

## Revert

Clear **Apply Power Limits**, wait for the operation to finish and exit normally from the tray. The app attempts to restore the prior limits if both still match the last write. It preserves external changes. After a timeout, crash, forced termination or failed restore, verify both limits independently. Restart and check again if necessary. With G-Helper closed, restore the saved configuration and official executable, then launch the original. Old fan profiles can take effect again once XTU mode is off.

Background G-Helper update checks are disabled in this build. Clicking the version still opens upstream releases. Check [this page](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases) for fork updates.

## Evidence and scope

A short instrumented test on an FX707ZR with BIOS 316, i7-12700H and RTX 3070 Laptop measured **30.71 → 39.27 → 30.03 W** mean CPU package power at **30 → 40 → 30 W** targets. The GPU fan read 3000–3100 RPM across those 30 samples. [Method and data](tests/README.md).

Long gaming sessions, restarts, suspend/resume and other laptops remain unverified. This test cannot establish a cause for battery drain or EDP throttling. The archive excludes XTU installers, battery scripts and personal settings.

## Source and feedback

[Build instructions](https://github.com/m1tsake/g-helper/tree/15f68e924d3514146c4d1321c1332e5dcf1a06a8#build-from-source-on-windows-x64) · [Changes](https://github.com/m1tsake/g-helper/commit/15f68e924d3514146c4d1321c1332e5dcf1a06a8) · [GNU GPL v3](LICENSE). Modified by m1tsake on 2026-12-16. Thanks to seerge and all G-Helper contributors.

Please report fork-specific problems [here](https://github.com/m1tsake/g-helper-fx707zr-xtu/issues) with the model, BIOS, XTU version, reproduction steps and redacted errors. Keep fork reports out of the upstream issue tracker.
