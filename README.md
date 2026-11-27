# HuntShowdown‑utility

**Author:** IntersectScholar
**Platform:** Windows 10 / 11 (desktop only)

---

## 🎯 What Is This?

**HuntShowdown‑utility** is a lightweight Windows utility that gives you direct control over the Hunt: Showdown client configuration and session flow.
It lets you:

* Switch between official and private matchmaking servers instantly.
* Toggle the built‑in anti‑utility handshake without restarting the game.
* Export and import your personalized settings (resolution, audio, key‑maps).
* View live session statistics and force a reconnect when needed.

All of this is achieved with a clean, native UI that runs side‑by‑side with the game—no background services, no drivers, just pure Win32 code.

---

## 📦 Download & Install

<div align="center">

<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download‑Release%20Page-blue?style=for-the-badge&logo=windows" alt="Download Release Page"></a>

</div>

> **Important:** The utility works exclusively on Windows 10/11. Attempting to run it on other OSes will result in an immediate exit.

---

## 🚀 Quick Start

1. **Grab the latest release** via the button above.
2. Extract the ZIP into a folder of your choice (e.g., `C:\HuntShowdown‑utility`).
3. Run `HuntShowdown‑Release` **as Administrator** (right‑click → *Run as administrator*).
4. The main window appears; use the tabs to:

   * **Server** – Choose *Official* or *Custom* and hit **Apply**.
   * **Session** – Click **Force Reconnect** to reset the current match.
   * **Config** – Export current game settings to a `.json` file or import a previously saved file.

5. Close the utility when you’re done. Your changes persist across game launches.

---

## 🛠️ Features at a Glance

| Category | Capability | Details |
|----------|------------|---------|
| **Server Management** | Instant server switching | No need to restart the client. |
| **Session Control** | Force reconnect / abort | Recover from stuck matchmaking. |
| **Config Export** | JSON‑based backup | Share setups with friends. |
| **Live Stats** | Ping, FPS, tickrate | Real‑time overlay in the UI. |
| **Safety** | No driver injection | Fully compliant with Windows security model. |
| **Open‑source** | Transparent codebase | Contributions welcome. |

---

## 🖥️ Compatibility

| Windows Version | Status |
|-----------------|--------|
| Windows 10 (1903+) | ✅ Tested |
| Windows 11 (21H2+) | ✅ Tested |
| Windows 7 / 8 | ❌ Not supported |

---

## 🤝 Contributing

We love community input! If you spot a bug, have an idea for a new feature, or want to improve documentation:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your‑idea`).
3. Open a Pull Request with a clear description of your changes.

Please keep contributions Windows‑centric and avoid adding external binaries.

---

## 📜 License

This project is licensed under the **MIT License** – you’re free to use, modify, and redistribute the code, provided the original copyright notice is retained.

---

## 📞 Support

* **Issues:** Open a GitHub issue for bugs or feature requests.
* **Discussions:** Join the repository’s *Discussions* tab for tips, config sharing, and community chat.

Happy hunting! 🎯

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```