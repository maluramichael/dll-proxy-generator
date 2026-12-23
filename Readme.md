# Dll Proxy Generator

[![Support me on Ko-fi](https://malura.de/assets/badge/kofi.svg)](https://malura.de/go/kofi?ref=dll-proxy-generator)
[![Check out my page](https://malura.de/assets/badge/malura.svg)](https://malura.de/go/site?ref=dll-proxy-generator)
[![Join the Discord](https://malura.de/assets/badge/discord.svg)](https://malura.de/go/discord?ref=dll-proxy-generator)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

This project creates a new dll which sits between a game and the original dll. This way you can intercept all dll calls.

Game -> Your proxy dll -> Original dll

Original by Kristoffer Blasiak (<https://www.codeproject.com/Articles/1179147/ProxiFy-Automatic-Proxy-DLL-Generation>) i modified his project so the output fits my needs.

## Build

Open DllProxyGenerator.sln with Visual Studio and build it.

## Usage

The generator reads the export table of a DLL and writes proxy source. Two modes:

### forward (default)

Writes `<stem>_proxy.cpp` (all exports forwarded to the real DLL via linker
`/export` pragmas) plus a ready-to-build `CMakeLists.txt`. You override only the
function you want to intercept; everything else passes through untouched. Works
for x86 and x64. This is the right shape for hooking a graphics DLL and drawing
an overlay.

```
DllProxyGenerator d3d9.dll --real C:\Windows\System32\d3d9 --override Direct3DCreate9,Direct3DCreate9Ex
DllProxyGenerator SDL2.dll --real SDL2_orig --override SDL_GL_SwapWindow
```

`--real` is the forward target: a bare module name of a renamed copy next to the
proxy (`SDL2_orig`), or an absolute path without extension so the forward never
resolves back to the proxy itself (`C:\Windows\System32\d3d9`).

### trampoline (legacy)

`--trampoline` writes the old `.def` + `.cpp` naked-jmp stubs, one per export, so
you can put C code in front of every export. MSVC and x86 only (inline `__asm`
has no x64 equivalent); use `--forward` for a 64-bit proxy.

### Build the proxy

```
cmake -A Win32 -B build   # x86 target process (e.g. WoW 3.3.5a)
cmake -A x64   -B build   # x64 target process (e.g. WRATH)
cmake --build build --config Release
```

Copy the built proxy DLL into the game directory. The Windows DLL search order
loads the application directory before system32, so the proxy wins.

## Featured in

- Paper: [A SLAHP in the Face of DLL Search Order Hijacking](https://hal.science/hal-04278110) (Verdier, Laborde, Kandi, Benzekri, UbiSec 2023, [DOI 10.1007/978-981-97-1274-8_12](https://doi.org/10.1007/978-981-97-1274-8_12)). Cited as reference [12], an example of the open-source tools that can create a proxy DLL.
- Article: [Adaptive DLL Hijacking](https://www.netspi.com/blog/technical-blog/red-teaming/adaptive-dll-hijacking/) by NetSPI. Listed under "Function Proxying" as a project that implements the technique.
- Article: [A Proximity Chat Mod for "Among Us"](https://chrz.de/2021/01/21/a-proximity-chat-mod-for-among-us/) on chrz.de (2021). The proxy code of the mod was generated with this tool.
- Project: [lr2_chainload](https://github.com/SayakaIsBaka/lr2_chainload), a `d3d9.dll` proxy that loads libraries into LR2. Its proxy DLL template was generated with this tool.
- Project: [EfpseCullFix](https://github.com/CG8516/EfpseCullFix), a mod that fixes 3D model culling in Easy FPS Engine. Its proxy DLL was made with this tool.
- Project: [AmongUs-Mumble](https://github.com/StarGate01/AmongUs-Mumble), the proximity voice chat mod for Among Us behind the chrz.de article. Its proxy DLL prototypes were generated with this tool.
- Project: [RMHook-Win](https://github.com/NohamR/RMHook-Win), a hook that points the reMarkable desktop app to a self-hosted cloud server. Its initial proxy DLL code was generated with this tool.
- Project: [DllProxyGenerator](https://github.com/z16166/DllProxyGenerator) by z16166, a C++20 generator with x64 support that credits this project.

## License

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE). Please credit Michael Malura (malura.de) when you use this code.

The generator is based on ProxiFy by Kristoffer Blasiak. The parts that come from ProxiFy stay under the license of the original article, only the modifications and additions in this repository are licensed under Apache-2.0.

Bugs, questions, ideas: come to the [Discord](https://malura.de/go/discord?ref=dll-proxy-generator).

## More reverse engineering projects

| Project | Game | What it is |
|---|---|---|
| [re-evermore](https://github.com/maluramichael/re-evermore) | Secret of Evermore (SNES, 1995) | A new C++ engine that converts your own ROM once and then runs on its own data. |
| [secret-of-evermore-re](https://github.com/maluramichael/secret-of-evermore-re) | Secret of Evermore (SNES, 1995) | Reverse-engineering notes, labels and ROM extraction tools. |
| [re-sacredgold](https://github.com/maluramichael/re-sacredgold) | Sacred Gold (2004) | A from-scratch C++ engine that reads the original game data. |
| [re-gruntz](https://github.com/maluramichael/re-gruntz) | Gruntz (1999) | A from-scratch C++ engine that reads the original game data. |
| [re-silver](https://github.com/maluramichael/re-silver) | Silver (1999) | A from-scratch C++ engine that reads the original game data. |
| [re-nfsu](https://github.com/maluramichael/re-nfsu) | Need for Speed Underground (2003) | A from-scratch C++ engine that reads the original game data. |
| [re-stta](https://github.com/maluramichael/re-stta) | Starship Troopers: Terran Ascendancy (2000) | The game rebuilt function by function into a native executable. |
| [stta-community-patch](https://github.com/maluramichael/stta-community-patch) | Starship Troopers: Terran Ascendancy (2000) | Unofficial patch that restores missing menu texts and fixes the mouse and the startup crash. |
| [azeroth-survivors-re](https://github.com/maluramichael/azeroth-survivors-re) | World of Warcraft 1.12.1 | A survivors roguelite running on a from-scratch WoW 1.12.1 client engine (Rust + Bevy). |
