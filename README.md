# Hi, I'm Richard Su 👋

> Simple is better.

Systems programmer with a focus on Windows. I mostly write low-level tooling in **Rust** and **C++**: USB HID libraries, single-file packers, editor extensions, local AI agents. I like zero runtime dependencies, calling system DLLs directly, and squeezing complicated things into one small executable.

- 🔭 Currently maintaining [vola-agent](https://github.com/VolaAI/vola-agent) under the **VolaAI** org — a local AI agent written in Rust
- 🧩 Also building Zed extensions: a [hex editor](https://github.com/sekzerd/zed-hex-editor) and a [FIM completion proxy](https://github.com/sekzerd/zed-fim-shim)
- 🔌 The same Windows HID interface, written three times: [Go](https://github.com/sekzerd/gohid_win) / [Rust](https://github.com/sekzerd/rshid_win) / [V](https://github.com/sekzerd/vhid_win)
- 🌱 Following the V language and nsh native UI

---

## Organizations

| Organization | Role | Public repos |
| --- | --- | --- |
| [VolaAI](https://github.com/VolaAI) | I created it and lead its development (created 2026-11-23) | [vola-agent](https://github.com/VolaAI/vola-agent) |

> Note: the GitHub API returns an empty public org list — VolaAI has no public member roster, so the membership is hidden. The commits and releases on vola-agent are pushed from my side.

---

## Featured projects

### 🤖 AI / Agents

| Project | Description | Stack |
| --- | --- | --- |
| [VolaAI/vola-agent](https://github.com/VolaAI/vola-agent) | A locally running AI agent: speaks the OpenAI-compatible `/v1/chat/completions` tools protocol (served by local Ollama), actually executes commands, reads and writes files, maintains its own skills, and stores sessions plus long-term memory in SQLite. Ships a TUI and a native nsh/TSX GUI | Rust, SQLite, WebSocket |
| [mcp](https://github.com/sekzerd/mcp) | A set of independently runnable MCP servers: an index/registry (REST + JSON-RPC), Doubao Seedream text-to-image, and Doubao voice generation | Python |

### 🪟 Windows internals / HID

| Project | Description | Stack |
| --- | --- | --- |
| [gohid_win](https://github.com/sekzerd/gohid_win) | Windows USB HID library: calls `setupapi.dll` / `hid.dll` through the syscall package only — no driver, no third-party library, no source to compile | Go |
| [rshid_win](https://github.com/sekzerd/rshid_win) | Rust port of the above, talking to the Windows HID stack directly | Rust |
| [vhid_win](https://github.com/sekzerd/vhid_win) | V language version of the same interface, using V's `dl` module (`LoadLibraryW` + `GetProcAddress`) to reach system DLLs | V |
| [hid-deviceinfo](https://github.com/sekzerd/hid-deviceinfo) | Small Windows tool for inspecting USB HID devices, Qt Quick / QML, following the Fluent 2 design system | C++, QML |

### 🧰 Tools

| Project | Description | Stack |
| --- | --- | --- |
| [uSFX](https://github.com/sekzerd/uSFX) | Packs any program or file tree into a single self-extracting exe: it unpacks into a temp directory, launches the entry program, and cleans up on exit. Windows only, **no Qt and no third-party runtime**, with a vendored zlib 1.3.1 | C++17, Win32 |
| [zed-hex-editor](https://github.com/sekzerd/zed-hex-editor) | Hex editor extension for Zed: byte-level viewing and editing of any file, where opening a multi-gigabyte file costs the same as opening a small one | Rust |
| [zed-fim-shim](https://github.com/sekzerd/zed-fim-shim) | A local `127.0.0.1:8789` proxy that translates Zed Edit Prediction's FIM requests into streamed `chat/completions` calls, so inline completions can run on any OpenRouter or OpenAI-compatible model | Rust |

### 🌐 Full-stack boilerplates

[novalog](https://github.com/sekzerd/novalog) (Go + Gin + GORM + Vue3 + Vuetify + MariaDB) · [fullstack-sanic-vue](https://github.com/sekzerd/fullstack-sanic-vue) · [fullstack-nestjs-vue](https://github.com/sekzerd/fullstack-nestjs-vue) · [pywebview-vue](https://github.com/sekzerd/pywebview-vue) · [electron-demo](https://github.com/sekzerd/electron-demo)

### 📚 Early practice

[leetcode-multi-thread](https://github.com/sekzerd/leetcode-multi-thread) (concurrency problems in C++) · [design-pattern-cpp](https://github.com/sekzerd/design-pattern-cpp) (design patterns in C++) · [clang-format](https://github.com/sekzerd/clang-format)

---

## Tech stack

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![V](https://img.shields.io/badge/V-5366E1?style=flat-square&logo=v&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Language breakdown (20 original repos)**: C++ 5 · Rust 4 · Vue 3 · Python 3 · JavaScript 1 · Go 1 · V 1

---

## How I like to build

- **One less dependency is one less problem**: prefer the standard library and the Win32 API; when third-party code is unavoidable, vendor it and compile it in statically
- **Single executable**: easy to distribute, works out of the box, leaves nothing behind on the user's machine
- **Talk to the system directly**: HID, DLLs, handles — skip the abstraction layer when you can
- **Simple over clever**: `Simple is better.`

---

## By the numbers

GitHub account created 2016-01-26 · 25 public repos (20 original / 5 forks) · 6 public gists

<sub>This README was generated from public GitHub data as of 2026-11-28.</sub>
