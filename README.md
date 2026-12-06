<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Ali (@alit3k) - Windows Tools, Hardware Telemetry, and NFC Developer" src="./assets/banner-dark.svg" width="100%" />
  </picture>
</p>

Hi, I'm **Ali** (`@alit3k`). I build clean, offline-first Windows desktop utilities, hardware telemetry dashboards, NFC/RFID tools, and reversible system tuning scripts.

I focus on practical software that runs locally on `127.0.0.1`, avoids unnecessary dependencies or telemetry bloat, and stays transparent and easy to audit.

---

### Featured Projects

| Project | Focus | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| **[Zodiac NFC](https://github.com/alit3k/zodiac-nfc)** | 13.56 MHz NFC / RFID Desktop App | `Python` `PN532` `HTML/JS` | Flipper-style UI for Zodiac v1.6 / NXP PN532 readers with `.nfc` support, smart tag maker, built-in PL2303HXA Windows driver helper, and standalone [`ZodiacNFC.exe`](https://github.com/alit3k/zodiac-nfc/releases/latest) |
| **[SysPulse Monitor](https://github.com/alit3k/syspulse-monitor)** | Real-Time Hardware Telemetry | `Node.js` `PowerShell` `SSE` | Zero-dependency Windows monitor for CPU/GPU/SSD temperatures, RAM headroom, fan RPM & speed control, and glassmorphic Light/Dark UI |
| **[MSI GP60 2PE Optimizer](https://github.com/alit3k/msi-gp60-2pe-optimizer)** | Laptop Tuning & Optimization | `PowerShell` `Windows 10/11` | Reversible Windows 10/11 & LTSC scripts, Haswell CPU undervolt guide, and GeForce 840M setup for the MSI GP60 2PE Leopard (`MS-16GH`) |

---

### Core Stack

<p>
  <img src="https://img.shields.io/badge/Python-0F172A?style=for-the-badge&logo=python&logoColor=38BDF8" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-0F172A?style=for-the-badge&logo=javascript&logoColor=FACC15" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-0F172A?style=for-the-badge&logo=nodedotjs&logoColor=2DD4BF" alt="Node.js" />
  <img src="https://img.shields.io/badge/Shell-PowerShell-0F172A?style=for-the-badge&labelColor=0369A1" alt="PowerShell" />
  <img src="https://img.shields.io/badge/OS-Windows_10%2F11-0F172A?style=for-the-badge&labelColor=0D9488" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/NFC_%2F_PN532-0F172A?style=for-the-badge&logo=nfc&logoColor=2DD4BF" alt="NFC / PN532" />
</p>

---

### Engineering Principles

- **Offline-First & Local:** Desktop tools run strictly on localhost (`127.0.0.1`) with zero cloud lock-in or background tracking.
- **Zero-Bloat Architecture:** Native OS sensors, standard libraries, and lightweight standalone builds whenever possible.
- **Transparent & Reversible:** Open-source under MIT License with clean, readable scripts and full revert paths.
