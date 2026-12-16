# G-Helper FX707ZR XTU · v0.291-xtu.2

This is an unofficial modification by m1tsake dated 2026-12-16. G-Helper is by seerge and its contributors. The application and fork changes are distributed under GNU GPL v3. See LICENSE. No warranty is provided.

- [Upstream v0.291](https://github.com/seerge/g-helper/tree/f62d584d24d4ea12ff902b873f9127edafbcd742)
- [Source and build instructions](https://github.com/m1tsake/g-helper/tree/15f68e924d3514146c4d1321c1332e5dcf1a06a8)
- [Complete application source archive](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/download/v0.291-xtu.2/GHelper-FX707ZR-XTU-v0.291-xtu.2-source.zip)
- [Downloads, documentation and support](https://github.com/m1tsake/g-helper-fx707zr-xtu)

The fork adds an optional Intel XTU bridge for FX707ZR, skips custom fan writes in that mode and disables background app update checks. Intel XTU is a separate installation. No XTU client DLL, installer or XTU driver is distributed here. ASUS, Intel and other names belong to their respective owners. This project is independent of the hardware vendors and upstream maintainers.

## Third-party components in the Windows package

The Windows archive includes license texts under `licenses/`. Versions follow the [project file](https://github.com/m1tsake/g-helper/tree/15f68e924d3514146c4d1321c1332e5dcf1a06a8/app/GHelper.csproj) and NuGet dependency resolution.

- FftSharp 2.2.0 · Scott W Harden · MIT · [source](https://github.com/swharden/FftSharp/tree/3f5158f7ab146c8fb651028e8dce67407b3ded81)
- HidSharpCore 1.3.0 · James F. Bellinger and InfinityGhost · Apache 2.0 · [source](https://github.com/OpenTabletDriver/HIDSharpCore/tree/bca4aee1c349985b0119eed24aba83e2dd63492d)
- NAudio.Core and NAudio.Wasapi 2.4.0 · Mark Heath and contributors · MIT · [source](https://github.com/naudio/NAudio/tree/7c855e6737435f781dcbac782930a0de7a13cb2b)
- NvAPIWrapper.Net 0.8.1.101 · Copyright © Soroush Falahati 2018 · LGPL v3 · [source](https://github.com/falahati/NvAPIWrapper/tree/v0.8.1.101). To use a modified library, build it from source, reference the compatible replacement package in app/GHelper.csproj and republish the application using the build instructions above.
- System.Management 10.0.12 and .NET app host · Microsoft and contributors · MIT · [source](https://github.com/dotnet/runtime)
- TaskScheduler 2.12.2 · David Hall and contributors · MIT · [source](https://github.com/dahall/taskscheduler/tree/8f4803cf060b35f8299db26b45bfd6ff0f599c3c)
- WinForms.DataVisualization 1.10.2 · .NET Foundation and contributors · MIT · [source](https://github.com/kirsan31/winforms-datavisualization/tree/063510db7fa1e7fafbb19a6b1c79a8f25112a700)

Upstream resources and credits are preserved in the source archive. See also the [upstream acknowledgements](https://github.com/m1tsake/g-helper/tree/15f68e924d3514146c4d1321c1332e5dcf1a06a8/docs/README.md).
