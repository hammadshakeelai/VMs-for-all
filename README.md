# VMs-for-all

This is a fantastic initiative! Automating the setup of Linux environments solves a massive pain point for students and teachers—especially in environments with limited technical support or slow hardware.

Below is a professional, modular **README Template** based on your "Khan_Lubuntu" structure. You can use this for any future VM project (Kali Linux, Ubuntu, Windows Server, etc.) by simply filling in the bracketed information.

---

# [VM Name/Distro Name] - Automated Setup 🚀

### A Fully Automated Learning Environment for [Subject/Course Name]

This project provides a "one-click" solution to deploy a pre-configured [Distro Name] environment. No manual ISO installation, no complex VirtualBox configurations—just run the script and start learning.

---

## 🚀 GET STARTED IN SECONDS

1. **Download** `setup.bat` from this repository.
2. **Move** it to a folder where you have at least [X] GB of free space.
3. **Double-click** to run.
4. **Wait** for the automation to finish. That’s it!

## 🔐 LOGIN CREDENTIALS

| Field | Value |
| --- | --- |
| **Username** | `hammad` |
| **Password** | `'` | 
| **Also root password** | `'`

> ⚠️ **Note:** Please save these credentials. You will need them once the Virtual Machine (VM) boots up.

---

## 📁 FILE LOCATIONS & ARCHITECTURE

### VirtualBox Installation

* **Path:** `C:\Program Files\Oracle\VirtualBox\`
* **Auto-Install:** ✅ Yes (If not detected, version [X.X.X] will be installed automatically).

### Storage Management

| Item | Location |
| --- | --- |
| **Source VDI** | Same folder as `setup.bat` |
| **Final VM Folder** | `C:\Users\%USERNAME%\VirtualBox VMs\[VM_Name]\` |

💡 **Tip:** Once the script confirms the VM is created, you can delete the VDI file in your download folder to save space. The script clones it to the official VirtualBox directory.

---

## ✨ AUTOMATION FEATURES

* **🚀 Turbo Downloads:** Uses `aria2c` with 16 parallel connections for maximum speed.
* **🔄 Resume-Ready:** If your internet cuts out, just run `setup.bat` again. It picks up exactly where it left off.
* **😴 No-Sleep Mode:** Temporarily disables Windows Sleep/Hibernate so the 8GB+ download doesn't fail while you're away.
* **🛠️ Silent Config:** Automatically sets up CPU cores, RAM, and bidirectional clipboard without asking you a single question.

---

## 🖥️ VM SPECIFICATIONS

| Setting | Default Value |
| --- | --- |
| **RAM** | [e.g., 2048 MB] |
| **CPU** | [e.g., 1 Cores] |
| **Video Memory** | [e.g., 16 MB] |
| **Guest Additions** | ✅ Installed (Supports Full Screen) |
| **Clipboard** | Bidirectional (Copy from Windows ↔ Paste to Linux) |

---

## 📋 SYSTEM REQUIREMENTS

* **OS:** Windows 10 or 11 (64-bit)
* **RAM:** [e.g., 8GB Recommended]
* **Storage:** [e.g., 20GB Free Space]
* **Virtualization:** Enabled in BIOS (VT-x/AMD-V)

---

## 🤝 CREDITS & TOOLS

* **aria2c** - High-speed download utility.
* **VirtualBox** - Oracle Virtualization engine.
* **Archive.org** - Reliable file hosting.
* **[Distro Name]** - The underlying Linux distribution.

---
