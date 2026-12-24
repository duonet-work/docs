# Windows Performance & Debloat Guide

A personal reference and checklist of system tweaks, BIOS settings, and PowerShell commands used to reduce Windows background strain, cut telemetry overhead, and improve responsiveness.

> **Disclaimer:** Always create a [System Restore Point](https://support.microsoft.com/en-us/windows/create-a-system-restore-point-77e02e2a-3298-c869-9974-ef5658ea3be9) before disabling core Windows services or modifying power and memory settings.

---

## 1. BIOS & Hardware Tweaks

* **Resizable BAR (ReBAR) / Above 4G Decoding:** Enabled in BIOS to allow the CPU to access the full GPU frame buffer at once.
* **XMP / EXPO:** Enable your RAM's rated speed profile (usually located near the ReBAR settings in BIOS).

---

## 2. Memory & System Services

| Feature / Service | Action | Notes |
| :--- | :--- | :--- |
| **Memory Compression** | Disabled (`Disable-MMAgent -mc`) | Reduces CPU overhead on systems with **16 GB+ RAM**. *Note: On 8 GB systems, disabling this can cause earlier paging to disk—re-enable with `Enable-MMAgent -mc` if multitasking hitches.* |
| **SysMain (Superfetch)** | Disabled (`services.msc`) | Stops Windows from preloading apps into RAM in the background. |
| **Windows Search (`WSearch`)** | Disabled | Stops constant background disk indexing. |
| **Core Isolation / Memory Integrity (HVCI)** | Disabled (Windows Security) | Reduces CPU overhead during heavy workloads and gaming. |

### Optional (Isolated VMs / Offline Environments Only)
* **Microsoft Defender Antivirus (`MsMpEng.exe`) & Windows Firewall:** Disabling these removes aggressive background scanning overhead, but should **only** be done in isolated virtual machines or environments with alternative security measures.

---

## 3. Telemetry & Scheduled Tasks

### Services
Disable the following in `services.msc` (set Startup Type to **Disabled** and stop the service):
* **`DiagTrack`** (Connected User Experiences and Telemetry)
* **`dmwappushservice`** (Device Management Wireless Application Protocol Push message Routing Service)

### Task Scheduler (`taskschd.msc`)
Even with telemetry services disabled, these scheduled tasks can still trigger CPU and disk spikes:
* **Microsoft Compatibility Appraiser:** `Task Scheduler Library > Microsoft > Windows > Application Experience` → **Disable**
* **Customer Experience Improvement Program (CEIP):** `Task Scheduler Library > Microsoft > Windows > Customer Experience Improvement Program` → Disable **`Consolidator`** and **`UsbCeip`**

---

## 4. UI, Power & Storage Tweaks

* **Startup Apps:** Open Task Manager (`Ctrl + Shift + Esc`) → **Startup apps** and disable unnecessary updaters, launchers, and chat clients.
* **Visual Effects:** Press `Win + R`, run `sysdm.cpl` → **Advanced > Performance > Settings** → select **Adjust for best performance** (optionally re-check *Smooth edges of screen fonts* and *Show thumbnails instead of icons*).
* **Delivery Optimization:** Go to *Settings > Windows Update > Advanced options > Delivery Optimization* → turn off **Allow downloads from other PCs**.
* **Taskbar Widgets:** Right-click the taskbar → **Taskbar settings** → toggle off **Widgets** to stop background WebView2 processes.
* **Hardware-Accelerated GPU Scheduling (HAGS) & Game Mode:** Enable under *Settings > System > Display > Graphics > Default graphics settings* and *Settings > Gaming > Game Mode*.
* **Disable Hibernation:** Frees up storage (`hiberfil.sys`) and stops background hibernation writes. Run in an **Administrator** terminal:
  ```powershell
  powercfg /h off
  ```
* **Ultimate Performance Power Plan:** Unlock and select in *Control Panel > Power Options*:
  ```powershell
  powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
  ```

---

## 5. Verification Script (Read-Only)

Run this in an **Administrator PowerShell** window to verify that telemetry services, search indexing, and the Compatibility Appraiser task are disabled:

```powershell
# Check service status (Target: Status = Stopped, StartType = Disabled)
Get-Service -Name DiagTrack, dmwappushservice, WSearch -ErrorAction SilentlyContinue |
    Format-Table Name, Status, StartType -AutoSize

# Check scheduled task status (Target: State = Disabled)
Get-ScheduledTask -TaskPath "\Microsoft\Windows\Application Experience\" -TaskName "Microsoft Compatibility Appraiser" -ErrorAction SilentlyContinue |
    Format-Table TaskName, State -AutoSize
```