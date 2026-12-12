<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&pause=900&color=58A6FF&center=true&vCenter=true&width=620&height=42&lines=Simple+is+powerful." alt="Simple is powerful." />

**Hi I'm richard su. A coder liking Rust, C++, Go, V**

USB HID stacks · single-exe packers · Windows shell and task-manager UIs · editor tooling · local agents

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![V](https://img.shields.io/badge/V-5366E1?style=flat-square&logo=v&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Windows](https://img.shields.io/badge/Win32-0078D6?style=flat-square&logo=windows&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

[![followers](https://img.shields.io/github/followers/sekzerd?style=flat-square&label=followers&color=0e75b6&logo=github)](https://github.com/sekzerd?tab=followers)
[![stars](https://img.shields.io/github/stars/sekzerd?style=flat-square&label=stars&color=e3b341)](https://github.com/sekzerd?tab=repositories)
[![last commit](https://img.shields.io/github/last-commit/sekzerd/RTaskManager?style=flat-square&label=last%20commit&color=2ea043)](https://github.com/sekzerd/RTaskManager)
![views](https://komarev.com/ghpvc/?username=sekzerd&label=profile%20views&color=0e75b6&style=flat-square)

</div>

One rule runs through everything below: **talk to the system, ship one small binary.** No driver, no runtime, no installer leftovers — and when a stack gets in the way (Qt, a missing editor API, a closed protocol), write the small program that removes it.

## 🧩 The map

| Layer | Projects | What is shared between them |
| --- | --- | --- |
| 🔌 **USB HID** | [`hidpp`](https://github.com/sekzerd/hidpp) · [`gohid_win`](https://github.com/gohid-libs/gohid_win) · [`rshid_win`](https://github.com/sekzerd/rshid_win) · [`vhid_win`](https://github.com/sekzerd/vhid_win) · [`hid-deviceinfo`](https://github.com/sekzerd/hid-deviceinfo) | the same Win32 HID contract, written in four languages |
| 🪟 **Windows UI** | `KerneTile` + KTUI → [`KTaskManager`](https://github.com/sekzerd/KTaskManager) · `gpui-kit` → [`RTaskManager`](https://github.com/sekzerd/RTaskManager) | one Task Manager UX, two rendering engines |
| ✍️ **Editor tooling** | [`zed-hex-editor`](https://github.com/sekzerd/zed-hex-editor) · [`zed-fim-shim`](https://github.com/sekzerd/zed-fim-shim) · [`vize-fmt-bridge`](https://github.com/sekzerd/vize-fmt-bridge) | Zed's extension surface, bent into doing byte work and FIM |
| 🤖 **Local agents** | [`vola-agent`](https://github.com/VolaAI/vola-agent) · [`mcp`](https://github.com/sekzerd/mcp) | local models, MCP tools, SQLite memory |
| 📦 **Distribution** | [`uSFX`](https://github.com/sekzerd/uSFX) · the `install.sh` / `install.ps1` pair | a payload plus a stub, never an installer |
| 📚 **Practice** | [`design-pattern-cpp`](https://github.com/sekzerd/design-pattern-cpp) · [`leetcode-multi-thread`](https://github.com/sekzerd/leetcode-multi-thread) · [`qml-cpp-bridge`](https://github.com/sekzerd/qml-cpp-bridge) · [`novalog`](https://github.com/sekzerd/novalog) | where the C++, Qt and full-stack years went |

## 🔌 HID — one interface, four languages

Enumerate the collections Windows already exposes, group them per physical device, exchange reports. No driver, no C toolchain, no vendor SDK — the three DLLs below *are* the API.

```mermaid
flowchart TB
    DLL["Windows HID stack<br/>setupapi.dll · hid.dll · cfgmgr32.dll"]
    subgraph CONTRACT["one contract — enumerate → collections → endpoints → reports"]
        direction LR
        G["gohid_win<br/>Go · syscall.NewLazyDLL"]
        R["rshid_win<br/>Rust · windows-sys"]
        V["vhid_win<br/>V · dl.open"]
    end
    HP["hidpp<br/>C++20 · Win32 / hidraw / IOHIDManager"]
    APP["hid-deviceinfo<br/>KTUI inspector · xmake · single exe"]
    DLL --> CONTRACT
    DLL --> HP
    HP -->|"vendored source, BSD-3"| APP
```

| Repo | Lang | What it is | Ship |
| --- | --- | --- | --- |
| [`gohid_win`](https://github.com/gohid-libs/gohid_win) | ![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white) | `syscall.NewLazyDLL` over setupapi / hid / cfgmgr32 — no cgo, no source to build | [pkg.go.dev](https://pkg.go.dev/github.com/sekzerd/gohid_win) |
| [`rshid_win`](https://github.com/sekzerd/rshid_win) | ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white) | the same three DLLs via `windows-sys`; collections grouped into `HidDevice` + `endpoints` | [![crates](https://img.shields.io/crates/v/rshid_win?style=flat-square&label=crates.io)](https://crates.io/crates/rshid_win) |
| [`vhid_win`](https://github.com/sekzerd/vhid_win) | ![V](https://img.shields.io/badge/-V-5366E1?style=flat-square&logo=v&logoColor=white) | the same entry points through V's `dl` module (`LoadLibraryW` + `GetProcAddress`) | [![vpm](https://img.shields.io/badge/vpm-v0.1.1-5366E1?style=flat-square)](https://vpm.vlang.io/packages/sekzerd.vhidwin) |
| [`hidpp`](https://github.com/sekzerd/hidpp) | ![C++](https://img.shields.io/badge/-C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white) | the grown-up one: Windows + `/dev/hidraw` + `IOHIDManager`, feature reports, read timeouts, CMake and xmake | [![ci](https://img.shields.io/github/actions/workflow/status/sekzerd/hidpp/ci.yml?branch=main&style=flat-square&label=ci)](https://github.com/sekzerd/hidpp/actions) [![release](https://img.shields.io/github/v/release/sekzerd/hidpp?style=flat-square&label=release&color=2ea043)](https://github.com/sekzerd/hidpp/releases) |
| [`hid-deviceinfo`](https://github.com/sekzerd/hid-deviceinfo) | ![C++](https://img.shields.io/badge/-C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white) | GUI on top of `hidpp` + KerneTile: descriptors, hex send, auto-read, timestamped log, en/zh, update check | [![ci](https://img.shields.io/github/actions/workflow/status/sekzerd/hid-deviceinfo/ci.yml?branch=master&style=flat-square&label=ci)](https://github.com/sekzerd/hid-deviceinfo/actions) [![release](https://img.shields.io/github/v/release/sekzerd/hid-deviceinfo?style=flat-square&label=release&color=2ea043)](https://github.com/sekzerd/hid-deviceinfo/releases) |

The Go, Rust and V versions deliberately stop at the same small surface, so the same three calls appear in three languages. `hidpp` is where the extra work lives — three OS backends, timeouts, feature reports — and `hid-deviceinfo` is its only consumer that a human looks at.

```mermaid
pie showData
    title HID family — code bytes per language
    "C++ (hidpp + hid-deviceinfo)" : 275340
    "Rust (rshid_win)" : 35260
    "V (vhid_win)" : 32716
    "Go (gohid_win)" : 22239
```

## 🪟 One Task Manager UX, two engines

Windows 11's Task Manager is the spec. Building it twice is the cheapest way to compare a C++ immediate-mode engine against Rust desktop UI.

```mermaid
flowchart LR
    SPEC["Windows 11<br/>Task Manager spec"] --> KT["KerneTile + KTUI<br/>C++ · compute shaders"]
    SPEC --> GP["gpui-kit<br/>Rust · Zed GPUI"]
    KT --> KTM["KTaskManager<br/>C++20 · xmake"]
    GP --> RTM["RTaskManager<br/>Rust · single exe"]
    KTM -.->|"same pages<br/>same data"| RTM
```

| Repo | Stack | What it is | Ship |
| --- | --- | --- | --- |
| [`RTaskManager`](https://github.com/sekzerd/RTaskManager) | ![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white) `gpui-kit` | eight list pages plus settings, Mica / Mica Alt backdrop, zoom, live sparklines, SRUM app history, en/zh | [![release](https://img.shields.io/github/v/release/sekzerd/RTaskManager?style=flat-square&label=release&color=2ea043)](https://github.com/sekzerd/RTaskManager/releases) |
| [`KTaskManager`](https://github.com/sekzerd/KTaskManager) | ![C++](https://img.shields.io/badge/-C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white) `KerneTile`/KTUI | the C++ twin — same pages and data sources, different rendering model (fork of Laster-dev/KTaskManager) | xmake |
| [`KerneTile`](https://github.com/sekzerd/KerneTile) | ![C++](https://img.shields.io/badge/-C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) | compute-shader tile renderer + KTUI widget layer behind both of them (MIT, fork of Laster-dev/KerneTile) | — |

## ✍️ Editor tooling — one editor, three shims

Zed's extension API has no custom-editor surface and no OpenRouter provider, so each gap got a small program behind a socket or a pipe instead of a fork of the editor.

```mermaid
flowchart LR
    ZED["Zed"]
    ZED -->|"FIM request · /v1/completions"| SHIM["zed-fim-shim<br/>127.0.0.1:8789<br/>FIM → chat/completions"]
    SHIM -->|"SSE · 300–800 ms"| LLM["OpenRouter · any<br/>OpenAI-compatible model"]
    ZED -->|"wasm32-wasip2"| EXT["hex editor extension"]
    EXT --> CORE["hex-core<br/>mmap · piece-table overlay<br/>streaming search"]
    CLI["hex CLI · TUI · MCP server"] --> CORE
    ZED -->|"stdin / stdout"| BR["vize-fmt-bridge<br/>temp file → vize fmt -w → stdout"]
```

| Repo | What it is |
| --- | --- |
| [`zed-hex-editor`](https://github.com/sekzerd/zed-hex-editor) | Zed extension + `hex-core` engine + `hex` CLI (TUI and MCP context server). A multi-GB file opens as fast as a small one; the agent gets `hex_read` / `hex_write` / `hex_search` at real offsets. |
| [`zed-fim-shim`](https://github.com/sekzerd/zed-fim-shim) | `127.0.0.1:8789` proxy that translates Zed's fill-in-the-middle requests into streamed `chat/completions`, so inline completions run on any OpenRouter model. |
| [`vize-fmt-bridge`](https://github.com/sekzerd/vize-fmt-bridge) | A few tens of KB of Rust for formatters that only accept paths: stdin → temp file → `vize fmt -w` → stdout. `install.sh` / `install.ps1` fetch the asset and patch Zed's `settings.json`. |

## 🤖 Local agents — one core, two front-ends, scripted tools

```mermaid
flowchart TB
    TUI["vola-tui<br/>REPL · ask · serve"] --> CORE
    GUI["vola-gui<br/>TSX via nsh"] -->|"WebSocket :8765"| CORE
    CORE["vola-core<br/>LLM clients · SQLite memory<br/>skills · tools"]
    CORE -->|"/v1/chat/completions"| OLLAMA["Ollama · local models"]
    CORE -->|"MCP JSON-RPC"| IDX["mcp_index :8100<br/>registry + REST"]
    IDX --> IMG["mcp_seedream<br/>text → image"]
    IDX --> VOI["mcp_doubao_voice<br/>text → audio"]
    CORE -->|"hex tools"| HEXC["zed-hex-editor<br/>context server"]
```

| Repo | What it is |
| --- | --- |
| [`vola-agent`](https://github.com/VolaAI/vola-agent) | Rust agent: runs commands, reads and writes files, keeps its own skills, stores sessions and long-term memory in SQLite. `vola-core` + TUI + a native TSX GUI over WebSocket. |
| [`mcp`](https://github.com/sekzerd/mcp) | Independently runnable MCP servers: an index/registry (REST + JSON-RPC, `:8100`), Doubao Seedream text-to-image, Doubao voice generation. |

## 📦 Shipping — a payload and a stub

| Project | What it is |
| --- | --- |
| [`uSFX`](https://github.com/sekzerd/uSFX) | `uPack` zips a program or file tree, inverts every byte and appends it to a stub. The resulting single exe unpacks to a temp directory, launches the entry program and cleans up on exit. C++17 + Win32, vendored zlib 1.3.1 and minizip — no Qt, no DLLs. |
| `install.sh` / `install.ps1` | One-liners that download the right release asset, install the binary and wire it into an editor config without asking questions. |

## 📊 By the numbers

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=sekzerd&show_icons=true&theme=github_dark&hide_border=true&rank_icon=github&custom_title=sekzerd" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sekzerd&layout=donut&langs_count=8&theme=github_dark&hide_border=true&exclude_repo=xmake-repo,nsh,pyrogram,KerneTile,KTaskManager" alt="Most used languages" />
</p>

<p align="center">
  <img height="170" src="https://streak-stats.demolab.com?user=sekzerd&theme=github-dark&hide_border=true" alt="Contribution streak" />
</p>

> Language shares come from GitHub's linguist byte counts across my own repositories; forks I only build on are excluded.

## 🗓️ The 2026 sprint

Thirteen new repositories in seven weeks — the HID family, both task managers, the Zed tooling and the agent stack — plus the first stable releases of two older ones.

| Phase | Dates | What landed |
| --- | --- | --- |
| 1 | 31 Oct – 13 Nov | `mcp` · `novalog` · `gohid_win` · `rshid_win` |
| 2 | 22 – 26 Nov | `vhid_win` · `vola-agent` · `zed-fim-shim` · `zed-hex-editor` |
| 3 | 8 – 12 Dec | `vize-fmt-bridge` · `KerneTile` · `KTaskManager` · `RTaskManager` · `hidpp` v1.0.0 — plus `hid-deviceinfo` v0.2.2 |

## 🧠 How I build

- **One less dependency is one less problem** — standard library and Win32 first; third-party code gets vendored and linked statically (`zlib 1.3.1` inside `uSFX`, `hidpp` sources inside `hid-deviceinfo`).
- **One exe, no runtime** — distribute a file, not an installer, and leave nothing behind on the user's machine.
- **Talk to the system directly** — HID collections, DLL entry points, handles, SRUM and PDH counters, `WTS` sessions: skip the abstraction layer when it costs more than it hides.
- **The same interface, rewritten** — writing `gohid_win` / `rshid_win` / `vhid_win` taught more about the Win32 HID contract than any one of them did alone.
- **Simple is powerful** — the shortest implementation that still reports its errors honestly.

---

<div align="center">

**[VolaAI](https://github.com/VolaAI)** · **[gohid-libs](https://github.com/gohid-libs)** · [crates.io](https://crates.io/users/sekzerd) · [vpm](https://vpm.vlang.io/packages/sekzerd.vhidwin) · [pkg.go.dev](https://pkg.go.dev/github.com/sekzerd/gohid_win)

</div>
