# 🛠️ Source Code: setup.bat

Below is the core automation script used to deploy the Khan Virtual Machine environments. 

This script handles:
1.  **Admin Elevation** (Required for VirtualBox configuration)
2.  **Environment Selection** (Lubuntu, Kali, or Ubuntu)
3.  **Prerequisite Checks** (BIOS Virtualization & Disk Space)
4.  **VirtualBox Detection**
5.  **VDI Download & Cloning**
6.  **VM Launch**

```batch
@echo off
:: ============================================
:: 🚀 AUTO ELEVATE TO ADMINISTRATOR
:: ============================================
net session >nul 2>&1
if %errorlevel% neq 0 (
    echo Requesting Administrator privileges...
    powershell -Command "Start-Process '%~f0' -Verb RunAs"
    exit /b
)

title Khan VM Multi-Setup Engine
setlocal enabledelayedexpansion
cd /d "%~dp0"

:: ============================================
:: 📊 STEP 1: SELECT YOUR VM TYPE
:: ============================================
:menu
cls
echo =======================================================
echo    KHAN AUTOMATED VM DEPLOYMENT SYSTEM
echo =======================================================
echo.
echo Select the environment you want to install:
echo [1] Lubuntu 24.04 (Lightweight - Best for Beginners)
echo [2] Kali Linux (Advanced - Cybersecurity)
echo [3] Ubuntu Desktop (Standard - Coding / General)
echo [Q] Quit
echo.
set /p choice="Enter your choice (1-3): "

if "%choice%"=="1" (
    set "VM_NAME=KhanLubuntu"
    set "VDI_NAME=KhanLubuntu24.04.vdi"
    set "VDI_URL=[https://archive.org/download/khanlubuntu24.04/KhanLubuntu24.04.vdi](https://archive.org/download/khanlubuntu24.04/KhanLubuntu24.04.vdi)"
    set "OS_TYPE=Ubuntu_64"
    set "VM_RAM=2048"
    set "VM_CPU=2"
    set "REQUIRED_GB=20"
) else if "%choice%"=="2" (
    set "VM_NAME=KhanKali"
    set "VDI_NAME=KhanKali.vdi"
    set "VDI_URL=[https://archive.org/download/your-kali-link/kali.vdi](https://archive.org/download/your-kali-link/kali.vdi)"
    set "OS_TYPE=Debian_64"
    set "VM_RAM=4096"
    set "VM_CPU=2"
    set "REQUIRED_GB=30"
) else if "%choice%"=="3" (
    set "VM_NAME=KhanUbuntu"
    set "VDI_NAME=KhanUbuntu.vdi"
    set "VDI_URL=[https://archive.org/download/your-ubuntu-link/ubuntu.vdi](https://archive.org/download/your-ubuntu-link/ubuntu.vdi)"
    set "OS_TYPE=Ubuntu_64"
    set "VM_RAM=4096"
    set "VM_CPU=4"
    set "REQUIRED_GB=40"
) else if /i "%choice%"=="Q" (
    exit /b
) else (
    goto menu
)

:: ============================================
:: 🛡️ STEP 2: PREREQUISITE CHECKS
:: ============================================
echo.
echo [CHECK] Verifying hardware compatibility...

:: Check Virtualization in BIOS
systeminfo | findstr /C:"Virtualization Enabled In Firmware: Yes" >nul
if %errorlevel% neq 0 (
    echo [ERROR] VT-x/AMD-V is DISABLED in BIOS. Please enable it before running.
    pause && exit /b
)

:: Check Disk Space
for /f "tokens=*" %%a in ('powershell "[math]::round(((Get-Volume -DriveLetter %~d0).SizeRemaining / 1GB), 0)"') do set "FREE_SPACE=%%a"
if %FREE_SPACE% LSS %REQUIRED_GB% (
    echo [ERROR] Low Disk Space! Need %REQUIRED_GB%GB, only have %FREE_SPACE%GB.
    pause && exit /b
)

:: Prevent Sleep
powercfg -change -standby-timeout-ac 0

:: ============================================
:: ⚙️ STEP 3: LOCATE OR INSTALL VIRTUALBOX
:: ============================================
for /f "tokens=2*" %%a in ('reg query "HKEY_LOCAL_MACHINE\SOFTWARE\Oracle\VirtualBox" /v "InstallDir" 2^>nul') do set "VBOX_PATH=%%b"
if defined VBOX_PATH (
    set "VBOXMANAGE=%VBOX_PATH%VBoxManage.exe"
) else (
    set "VBOXMANAGE=C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
)

if not exist "%VBOXMANAGE%" (
    echo [INFO] VirtualBox not found. Starting automatic installation...
    :: [Insert your VirtualBox download/silent install logic here]
)

:: ============================================
:: 📥 STEP 4: DOWNLOAD VDI (using aria2c)
:: ============================================
if not exist "%VDI_NAME%" (
    echo [INFO] Downloading %VM_NAME% VDI...
    aria2c.exe -x 16 -s 16 --continue=true -o "%VDI_NAME%" "%VDI_URL%"
)

:: ============================================
:: 🏗️ STEP 5: CLEANUP & VM CREATION
:: ============================================
echo [INFO] Preparing Virtual Machine...

:: Force cleanup of any old registration
"%VBOXMANAGE%" unregistervm "%VM_NAME%" --delete >nul 2>&1
"%VBOXMANAGE%" closemedium disk "%VDI_NAME%" --delete >nul 2>&1

:: Create VM
"%VBOXMANAGE%" createvm --name "%VM_NAME%" --ostype "%OS_TYPE%" --register
"%VBOXMANAGE%" modifyvm "%VM_NAME%" --memory %VM_RAM% --cpus %VM_CPU% --vram 128 --graphicscontroller vmsvga --nic1 nat --clipboard-mode bidirectional

:: Attach Storage
set "VM_FOLDER=%USERPROFILE%\VirtualBox VMs\%VM_NAME%"
if not exist "%VM_FOLDER%" mkdir "%VM_FOLDER%"

echo [INFO] Cloning disk to VM folder...
"%VBOXMANAGE%" clonemedium disk "%~dp0%VDI_NAME%" "%VM_FOLDER%\%VDI_NAME%"

"%VBOXMANAGE%" storagectl "%VM_NAME%" --name "SATA Controller" --add sata
"%VBOXMANAGE%" storageattach "%VM_NAME%" --storagectl "SATA Controller" --port 0 --device 0 --type hdd --medium "%VM_FOLDER%\%VDI_NAME%"

:: ============================================
:: 🏁 STEP 6: LAUNCH
:: ============================================
echo.
echo =======================================================
echo SUCCESS: %VM_NAME% is ready!
echo =======================================================
"%VBOXMANAGE%" startvm "%VM_NAME%"

:: Restore Sleep settings
powercfg -change -standby-timeout-ac 15
pause