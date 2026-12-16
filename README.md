# RDCMan - Remote Desktop Connection Manager

Download latest version from Releases:       
https://github.com/rdvex/RDCMan/releases/tag/v3.23

## Introduction

Remote Desktop Connection Manager (RDCMan) is a Windows utility for managing multiple Remote Desktop Protocol (RDP) sessions from a single interface. It is designed for system administrators, support engineers, and IT operations teams that connect to Windows servers, workstations, and virtual machines. Instead of opening separate Remote Desktop Connection windows, administrators can organize computers into a server tree, save connection settings, and open sessions as needed.

RDCMan uses configuration files to store server entries, groups, display options, and connection properties. A group can contain individual servers or nested groups, making it easier to represent environments such as production, testing, branch offices, or customer networks. Settings can be inherited from a parent group, allowing administrators to apply common credentials, gateway details, or session preferences without configuring every server separately. Individual server properties can override inherited values when a host requires different settings.

The application provides a tabbed workspace for active RDP connections and supports session thumbnails and switching between servers. Connection properties include screen resolution, color depth, device and resource redirection, and other Remote Desktop client settings. RDCMan can use saved credentials, while configuration and credential-protection options should be handled according to the organization's security policy.

Typical uses include routine server administration, troubleshooting, patch verification, and access to infrastructure across multiple environments. Organized connection definitions reduce repetitive setup, standardize RDP parameters, and help IT staff maintain a clear inventory of frequently accessed remote systems.

## Organizing Servers and Configuring Remote Desktop Connections

Create or open an RDCMan configuration file, then add a server group for each logical environment. For example, create groups named Production, Test, and Domain Controllers, and add the relevant host names or IP addresses. Nested groups are useful when infrastructure is divided by site, business unit, or platform. This server tree makes large collections of RDP connections easier to navigate.

Configure common properties at group level. These may include logon credentials, Remote Desktop gateway, connection settings, and display preferences. Child servers can inherit these values, reducing duplicated configuration. Open an individual server's properties to override a setting when necessary, such as using a dedicated administrator account or a lower display resolution for a host on a limited connection

For each connection, verify the computer name, authentication details, and gateway settings before connecting. Display options let administrators select a fixed resolution or use the available desktop size. Local resource settings control whether supported devices, drives, printers, clipboard data, and audio are redirected to the remote session. Enable only the redirection features required for the task; unnecessary device sharing can introduce security and operational risks.

Connect to one server or open multiple sessions from the tree. Use session tabs to move between systems and thumbnails to identify active desktops. Save the configuration file after making changes, and keep separate files for environments that require different access policies. This structure speeds up recurring administration while keeping each RDP connection easy to locate and update.

## Key Capabilities & Features

### Multi-Session Workspace & Live Thumbnails
* **Hierarchical Server Tree:** Organize hundreds of Windows servers and virtual machines into nested groups (`Production`, `Staging`, `Data Center`, `Hyper-V Labs`).
* **Live Thumbnail Wall:** Monitor real-time desktop activity across an entire server group at a glance and switch into full interactive control with a single click.
* **Bulk Group Actions:** Connect, reconnect, disconnect, or log off all servers inside a group simultaneously using a single command or hotkey.
* **Dynamic Smart Groups:** Automatically filter and populate virtual views (`Connected`, `Recent`, `Connect To`, and custom rule-based Smart Groups).

### Enterprise Security & Credential Inheritance
* **Centralized Credential Profiles:** Define logon credentials once at the parent group level and inherit them across child servers—updating lab passwords in a single place.
* **Strong Local Encryption:** Passwords inside `.rdg` files are encrypted using Windows **DPAPI (`CryptProtectData`)** tied to the local user account or a custom **X.509 certificate**.
* **Zero-Trust RDP Modes:** Full support for **Restricted Admin (`/restrictedAdmin`)**, **Remote Credential Guard (`/remoteGuard`)**, Network Level Authentication (NLA), and RD Gateway tunneling.

### Productivity, Bulk Import & Scaling
* **Pattern-Based Bulk Server Import:** Add entire server clusters in seconds using range and iteration syntax (e.g., `server[001-15]` or `{dca,dcb}rack[1-5]sql[1-2]`).
* **Smart Dynamic Window Resizing:** Seamless session scaling and automatic resolution matching when resizing docked or undocked RDCMan panes.
* **Built-In Remote Key Injection:** Send system key combinations (`Ctrl+Alt+Del`, `Alt+Tab`, `Win+R`) directly into nested remote sessions without triggering local host shortcuts.

---

## Quick Start & Command-Line Automation

RDCMan requires **no installation** and runs directly as a standalone executable:

```cmd
:: Launch RDCMan and automatically open specific server group files (.rdg)
RDCMan.exe C:\Admin\ProductionServers.rdg C:\Admin\LabCluster.rdg

:: Open RDCMan with a clean workspace without loading previous session files
RDCMan.exe /noconnect
```

### Essential Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + N` / `Ctrl + Shift + N` | Add a new Server connection or a new Server Group |
| `Ctrl + Alt + Shift + C` | Connect to all selected servers in the current group |
| `Ctrl + Alt + Shift + D` | Disconnect all selected sessions in the current group |
| `Ctrl + Shift + S` | Save all modifications to `.rdg` configuration files |
| `F2` / `F5` | Rename selected server entry / Refresh current session view |

---

## Keywords & Use Cases

`RDCMan` • `Remote Desktop Connection Manager` • `Multi-RDP Client` • `Windows Server Administration` • `Sysinternals RDCMan` • `RDP Tab Manager` • `RDG File Manager` • `Live RDP Thumbnails` • `Bulk RDP Tool` • `Terminal Services Client` • `Remote Credential Guard` • `Portable RDP Manager`
