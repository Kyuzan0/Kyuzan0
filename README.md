# Hi, I'm Julyanto (Kyuzan)

**Software Developer · Indonesia** — Building AI developer tooling, cross-platform desktop applications, and Windows networking utilities.

[![Open VSX](https://img.shields.io/open-vsx/v/kyuzan0/ag-ide-prompt-enhancer?style=flat-square&label=Antigravity%20IDE%20Ext&color=7aa2f7)](https://open-vsx.org/extension/kyuzan0/ag-ide-prompt-enhancer)
[![Latest CLI Release](https://img.shields.io/github/v/release/Kyuzan0/Enhance-Prompt-Antigravity-CLI?style=flat-square&label=Antigravity%20CLI&color=7aa2f7)](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity-CLI/releases/latest)
![Profile Views](https://komarev.com/ghpvc/?username=Kyuzan0&color=7aa2f7&style=flat-square)

I focus on building practical tools that streamline developer workflows—from IDE extensions and CLI wrappers to native desktop apps and system networking utilities in **Go**, **TypeScript**, and **Rust**.

<details>
<summary>Versi Bahasa Indonesia</summary>

Halo, saya **Julyanto (Kyuzan)**, developer dari Indonesia yang berfokus membangun **AI developer tooling**, **aplikasi desktop lintas platform**, dan **utilitas jaringan Windows** menggunakan **Go**, **TypeScript**, dan **Rust**.

</details>

---

## Featured Projects: Antigravity Prompt Enhancer Suite

### [Antigravity IDE Prompt Enhancer](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity)

[![Open VSX](https://img.shields.io/open-vsx/v/kyuzan0/ag-ide-prompt-enhancer?style=flat-square&label=Open%20VSX&color=7aa2f7)](https://open-vsx.org/extension/kyuzan0/ag-ide-prompt-enhancer)
[![License: MIT](https://img.shields.io/badge/License-MIT-24283b?style=flat-square)](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity/blob/main/LICENSE)

Token-efficient in-chat Prompt Enhancer extension (`kyuzan0.ag-ide-prompt-enhancer`) for **Antigravity IDE**, published on Open VSX.

- **In-Place Rewriting & 1-Click Undo:** Enhances active prompt drafts directly inside the chat sidebar via the `✦` button or customizable shortcut (`Ctrl+Alt+E` / `Cmd+Alt+E`), with instant undo and toggle-cancel.
- **Context & Token Preservation:** Preserves `@mentions`, file chips, and Lexical attachments while supporting quick settings, output presets (`general`, `debug`, `refactor`, `architecture`), and strict tool containment.
- **Self-Healing Local Architecture:** Runs an isolated loopback HTTP/WebSocket reverse proxy with automatic post-update patch recovery and built-in diagnostics.
- **Stack:** `JavaScript` · `Node.js` · `VS Code Extension API` · `HTTP/WebSocket Proxy`
- **Links:** [Repository](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity) · [Open VSX Marketplace](https://open-vsx.org/extension/kyuzan0/ag-ide-prompt-enhancer) · [Releases](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity/releases/latest)

### [Antigravity CLI Prompt Enhancer (`agy`)](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity-CLI)

[![Latest Release](https://img.shields.io/github/v/release/Kyuzan0/Enhance-Prompt-Antigravity-CLI?style=flat-square&label=Latest%20Release&color=7aa2f7)](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity-CLI/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-24283b?style=flat-square)](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity-CLI/blob/main/LICENSE)

Cross-platform prompt enhancement toolkit and interactive terminal wrapper for **Antigravity CLI (`agy`)**.

- **Interactive Cross-Platform Launchers:** Native **Go ConPTY wrapper** on Windows and Linux CLI launcher (Ubuntu/Kubuntu) providing `Ctrl+E` prompt rewriting before submission.
- **Plugin & Fail-Closed Hook Architecture:** Includes an additive `PreInvocation` plugin, `/enhance` skill (`hybrid`, `llm`, and `local` modes), and a fail-closed hook specification.
- **Modular Core Engine:** Standalone ESM/TypeScript engine with payload validation, anti-injection sanitization, retry backoff, and contract drift verification.
- **Stack:** `Go` · `ConPTY` · `TypeScript / Node.js (ESM)` · `Shell`
- **Links:** [Repository](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity-CLI) · [Latest Release](https://github.com/Kyuzan0/Enhance-Prompt-Antigravity-CLI/releases/latest)

---

## Other Notable Projects

| Project | Stack | Description |
| :--- | :--- | :--- |
| **[LLM Tester](https://github.com/Kyuzan0/LLM-Tester)** | Go, Wails v2, TypeScript, SQLite | Desktop workbench for testing OpenAI, Anthropic, Gemini, and custom LLM endpoints with latency/token dashboards, HTTP logs, and AES-GCM + OS keyring API key encryption. |
| **[OpenCode Manager](https://github.com/Kyuzan0/opencodetool)** | Electron, React, TypeScript, Tailwind CSS | Desktop GUI for managing OpenCode configs, agents, plugins, skills, runtime control, ZIP backup/restore, and an integrated terminal. |
| **[Anjaymabar Net Tools](https://github.com/Kyuzan0/Anjaymabar-Net-Tools)** | Rust, Tauri 2, React 19, TypeScript | Windows network management desktop app for SMB configuration, adapter IP/DNS management, share browsing, and Windows firewall controls. |
| **[Split Tunnel Manager](https://github.com/Kyuzan0/Split-Tunnel-Manager)** | Go, Fyne, Windows Routing | Desktop utility adding instant LAN/CIDR route-table split-tunneling bypass rules for VPN clients without native split-tunneling support. |

---

## Tech Stack

**Languages**  
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

**Desktop & Frontend**  
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white)
![Wails](https://img.shields.io/badge/Wails-DF0000?style=flat-square&logo=wails&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Runtime & Systems**  
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## GitHub Activity

<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Kyuzan0&theme=tokyonight&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=Kyuzan0&theme=default&hide_border=true" />
    <img height="165" alt="GitHub Streak" src="https://streak-stats.demolab.com/?user=Kyuzan0&theme=tokyonight&hide_border=true" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Kyuzan0&layout=compact&theme=tokyonight&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Kyuzan0&layout=compact&theme=default&hide_border=true" />
    <img height="165" alt="Top Languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Kyuzan0&layout=compact&theme=tokyonight&hide_border=true" />
  </picture>
</p>

---

## Explore & Connect

- **All Repositories:** [Browse Public Projects](https://github.com/Kyuzan0?tab=repositories)
- **Open VSX:** [Antigravity IDE Prompt Enhancer](https://open-vsx.org/extension/kyuzan0/ag-ide-prompt-enhancer)
- Open to feedback, bug reports, and open-source collaboration via Issues or Pull Requests.
