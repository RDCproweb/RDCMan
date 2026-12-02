<div align="center">

# ❖ RDCMan — Remote Desktop Connection Manager ❖

**Centralized Multi-Server Remote Desktop (RDP) Management, Live Session Thumbnail Grid & Credential Vault for Windows.**

*Fast, lightweight, and 100% portable Sysinternals administration console for organizing, grouping, and monitoring dozens of simultaneous RDP sessions in a single window.*


</div>

---

## 🔍 Overview & Purpose

**Remote Desktop Connection Manager (`RDCMan`)** is a dedicated multi-session **RDP client and server lab management utility** for Windows. Built for system administrators, infrastructure engineers, DevOps teams, and IT support specialists, it replaces dozens of scattered `.rdp` shortcuts with an organized **hierarchical tree view** and **live real-time session thumbnails**.

Engineered for clean, zero-install operation, RDCMan stores server topologies in portable `.rdg` configuration files, inherits credentials across server groups, and supports modern enterprise security standards.

---

## ✨ Key Capabilities & Features

### 🖥️ Multi-Session Workspace & Live Thumbnails
* **🌳 Hierarchical Server Tree:** Organize hundreds of Windows servers and virtual machines into nested groups (`Production`, `Staging`, `Data Center`, `Hyper-V Labs`).
* **🖼️ Live Thumbnail Wall:** Monitor real-time desktop activity across an entire server group at a glance and switch into full interactive control with a single click.
* **⚡ Bulk Group Actions:** Connect, reconnect, disconnect, or log off all servers inside a group simultaneously using a single command or hotkey.
* **🔍 Dynamic Smart Groups:** Automatically filter and populate virtual views (`Connected`, `Recent`, `Connect To`, and custom rule-based Smart Groups).

### 🔐 Enterprise Security & Credential Inheritance
* **🔑 Centralized Credential Profiles:** Define logon credentials once at the parent group level and inherit them across child servers—updating lab passwords in a single place.
* **🛡️ Strong Local Encryption:** Passwords inside `.rdg` files are encrypted using Windows **DPAPI (`CryptProtectData`)** tied to the local user account or a custom **X.509 certificate**.
* **🔒 Zero-Trust RDP Modes:** Full support for **Restricted Admin (`/restrictedAdmin`)**, **Remote Credential Guard (`/remoteGuard`)**, Network Level Authentication (NLA), and RD Gateway tunneling.

### ⚙️ Productivity, Bulk Import & Scaling
* **🚀 Pattern-Based Bulk Server Import:** Add entire server clusters in seconds using range and iteration syntax (e.g., `server[001-15]` or `{dca,dcb}rack[1-5]sql[1-2]`).
* **📐 Smart Dynamic Window Resizing:** Seamless session scaling and automatic resolution matching when resizing docked or undocked RDCMan panes.
* **⌨️ Built-In Remote Key Injection:** Send system key combinations (`Ctrl+Alt+Del`, `Alt+Tab`, `Win+R`) directly into nested remote sessions without triggering local host shortcuts.

---

## 💻 Quick Start & Command-Line Automation

RDCMan requires **no installation** and runs directly as a standalone executable:

```cmd
:: Launch RDCMan and automatically open specific server group files (.rdg)
RDCMan.exe C:\Admin\ProductionServers.rdg C:\Admin\LabCluster.rdg

:: Open RDCMan with a clean workspace without loading previous session files
RDCMan.exe /noconnect
```

### ⌨️ Essential Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + N` / `Ctrl + Shift + N` | Add a new Server connection or a new Server Group |
| `Ctrl + Alt + Shift + C` | Connect to all selected servers in the current group |
| `Ctrl + Alt + Shift + D` | Disconnect all selected sessions in the current group |
| `Ctrl + Shift + S` | Save all modifications to `.rdg` configuration files |
| `F2` / `F5` | Rename selected server entry / Refresh current session view |

---

## 🏷️ Keywords & Use Cases

`RDCMan` • `Remote Desktop Connection Manager` • `Multi-RDP Client` • `Windows Server Administration` • `Sysinternals RDCMan` • `RDP Tab Manager` • `RDG File Manager` • `Live RDP Thumbnails` • `Bulk RDP Tool` • `Terminal Services Client` • `Remote Credential Guard` • `Portable RDP Manager`
