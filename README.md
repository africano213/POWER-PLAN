# ⚡ POWER PLAN — AFRICANO

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)
![Release](https://img.shields.io/github/v/release/africano213/POWER-PLAN?style=for-the-badge&color=success)

A custom Windows Power Plan package (`AFRICANOV1.pow`) designed for responsive performance and clean power management.

---

## 📦 Package Contents

Inside `Power_Plan_AFRICANO.rar` (`Power Plan AFRICANO/`):
- `AFRICANOV1.pow` — Custom Windows Power Plan configuration file
- `sPowers.ini` — Configuration settings
- `sPowers_x64.exe` — Power plan helper utility (64-bit)

---

## 🚀 Download & Installation

1. **Download** `Power_Plan_AFRICANO.rar` from the [**Latest Release**](https://github.com/africano213/POWER-PLAN/releases/latest) (or directly from the repository).
2. **Extract** the archive using **WinRAR** or **7-Zip**.
3. **Apply the Power Plan** using either method:
   - **Method A (Command Prompt as Administrator):**
     ```cmd
     powercfg -import "C:\path\to\Power Plan AFRICANO\AFRICANOV1.pow"
     ```
     Then open **Control Panel → Power Options** (or run `powercfg.cpl`) and select the imported plan.
   - **Method B (Included Utility):**
     Run `sPowers_x64.exe` as **Administrator** and apply the plan.

---

## ⚠️ Note
- It is recommended to create a **Windows System Restore Point** before applying any system or power configuration changes.
