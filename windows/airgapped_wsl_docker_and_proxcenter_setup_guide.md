# Airgapped WSL 2, Docker Engine, and ProxCenter Setup Guide

This guide documents how to install **WSL 2**, **Ubuntu 24.04**, **Docker Engine**, and **ProxCenter** on a completely airgapped Windows machine, including the root cause and permanent fix for the ProxCenter **noVNC console timeout / WebSocket (`3001`) issue**.

---

## Key Discoveries & Gotchas

1. **Microsoft Store `.AppxBundle` License Failures Offline:** Installing Ubuntu via the Microsoft Store or `Add-AppxPackage` on an airgapped machine often results in an app that installs but fails to launch. Extracting the `.AppxBundle` and inner `.appx` directly as ZIP archives bypasses Store licensing completely.
2. **Docker 29+ Networking Dependencies:** Installing `docker-ce` offline on a fresh Ubuntu 24.04 WSL image requires `iptables`, `nftables`, and their underlying libraries (e.g., `libnftables1`, `libxtables12`).
3. **USB Drives in WSL:** WSL does not auto-mount removable USB drives (e.g., `D:`). They must be mounted manually using `drvfs`.
4. **ProxCenter noVNC (`CONNECTION_REFUSED` / `closed before receiving a handshake` on Port `3001`):**
   - ProxCenter serves its web UI on port `3000` and expects its standalone noVNC WebSocket proxy (`ws-proxy.js`) to listen on port `3001`.
   - Two issues prevent noVNC from working out of the box:
     1. Port `3001:3001` must be explicitly published on the `proxcenter-frontend` container.
     2. Inside `proxcenter-frontend`, `start.js` failed to keep `ws-proxy.js` alive (leaving a dead zombie `[node-MainThread]` process with `0:00` runtime and swallowing the error from `docker logs`).
   - **Fix:** Explicitly launch `ws-proxy.js` alongside `start.js` using a `command:` override in `docker-compose.yml`.

---

## Phase 1: Prepare Files on an Online Machine

Transfer all of the following onto a USB drive (e.g., `D:\`):

1. **WSL 2 Installer:** Download the latest `wsl.<version>.x64.msi` from the [Microsoft WSL GitHub Releases](https://github.com/microsoft/WSL/releases).
2. **Ubuntu 24.04 Package:** Download the Ubuntu 24.04 `.AppxBundle`.
3. **Docker Engine `.deb` Packages (5 files):**
   Download the latest matching versions for Ubuntu 24.04 (`noble` / `amd64`) from `https://download.docker.com/linux/ubuntu/dists/noble/pool/stable/amd64/`:
   - `containerd.io_<version>_amd64.deb`
   - `docker-ce_<version>_amd64.deb`
   - `docker-ce-cli_<version>_amd64.deb`
   - `docker-buildx-plugin_<version>_amd64.deb`
   - `docker-compose-plugin_<version>_amd64.deb`
4. **Networking Dependencies (`iptables` & `nftables`):**
   On an online machine with Docker, pull the exact dependency tree for Ubuntu 24.04:
   ```bash
   mkdir -p ./net-debs
   docker run --rm -v "$(pwd)/net-debs:/out" ubuntu:24.04 bash -c "
     apt-get update &&
     apt-get install -y --download-only iptables nftables &&
     cp /var/cache/apt/archives/*.deb /out/
   "
   ```
5. **ProxCenter Images & Compose Files:**
   Export your required Docker images as tarballs (`docker save -o <image>.tar <image:tag>`) along with your ProxCenter `docker-compose.yml` and `.env` files.

---

## Phase 2: Airgapped Windows & WSL 2 Setup

### 1. Clean Up Any Failed Microsoft Store Ubuntu Installs (If Applicable)
Open **PowerShell** and run:
```powershell
wsl --list --all
# If an Ubuntu entry exists, unregister it:
wsl --unregister Ubuntu-24.04

# Remove the Store package:
Get-AppxPackage *Ubuntu* | Remove-AppxPackage

# Reset WSL background processes:
wsl --shutdown
```

### 2. Enable WSL Features & Install WSL 2
Open **PowerShell as Administrator**:
```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
**Restart Windows**, then double-click and install your **WSL `.msi` installer**. Verify with `wsl --version`.

### 3. Extract and Install Ubuntu 24.04 Offline
1. Create a permanent folder for Ubuntu (e.g., `C:\WSL\Ubuntu2404`).
2. Rename your Ubuntu `.AppxBundle` to `.zip` and extract it.
3. Locate the `Ubuntu_2404..._x64.appx` file inside, rename it to `.zip`, and extract its contents directly into `C:\WSL\Ubuntu2404`.
4. Double-click `ubuntu2404.exe` inside `C:\WSL\Ubuntu2404` to unpack the filesystem and create your Linux user.
5. Verify in PowerShell that it is running as WSL 2:
   ```powershell
   wsl -l -v
   ```

---

## Phase 3: Mount USB & Install Docker Engine Offline

### 1. Mount the USB Drive in WSL
If your files are on `D:\`, mount the drive inside Ubuntu WSL (or copy them to `C:\docker-debs` in Windows File Explorer first):
```bash
sudo mkdir -p /mnt/d
sudo mount -t drvfs D: /mnt/d
```
*(When finished, unmount before unplugging with `sudo umount /mnt/d`.)*

### 2. Install Docker & Networking Dependencies Together
Place all 5 Docker `.deb` files and all `net-debs/*.deb` files into a single folder (e.g., `/mnt/c/docker-debs`), then install them in one command:
```bash
cd /mnt/c/docker-debs
sudo dpkg -i *.deb
sudo usermod -aG docker $USER
```

### 3. Enable `systemd` and Start Docker
Ensure `/etc/wsl.conf` inside Ubuntu contains:
```ini
[boot]
systemd=true
```
Restart WSL from **Windows PowerShell** (`wsl --shutdown`), reopen Ubuntu, and enable Docker:
```bash
sudo systemctl enable --now docker
sudo systemctl status docker
```

---

## Phase 4: Deploy ProxCenter & Fix noVNC

### 1. Load Offline Docker Images
```bash
docker load -i <proxcenter-image>.tar
```

### 2. Configure `docker-compose.yml` (Port `3001` + `ws-proxy.js` Fix)
In `/opt/proxcenter/docker-compose.yml`, update the `proxcenter-frontend` service to:
1. Publish both **`3000:3000`** (Web UI) and **`3001:3001`** (noVNC WebSocket proxy).
2. Add the **`command:`** override so `ws-proxy.js` starts reliably alongside `start.js`.

```yaml
services:
  proxcenter-frontend:
    # ...keep your existing image, environment, volumes, and networks...
    ports:
      - "3000:3000"
      - "3001:3001"
    command: ["sh", "-c", "node ws-proxy.js & exec node start.js"]
```

### 3. Start the Stack
```bash
cd /opt/proxcenter
docker compose up -d
```

---

## Verification

1. **Confirm both Node processes are running (no zombie process):**
   ```bash
   docker exec proxcenter-frontend sh -c "ps aux 2>/dev/null || ps"
   ```
   You should see both `node ws-proxy.js` and `node start.js` actively running.

2. **Confirm `ws-proxy.js` is listening on port `3001`:**
   ```bash
   docker logs proxcenter-frontend | grep 3001
   ```
   Expected output:
   ```text
   [WS] Standalone proxy listening on port 3001
   ```

3. **Test noVNC in the Browser:**
   - Open ProxCenter at `http://127.0.0.1:3000` (using `127.0.0.1` avoids Windows/WSL IPv6 `localhost` routing delays).
   - Open a VM console. In Browser DevTools (**F12 > Network > WS**), the connection to `ws://127.0.0.1:3001/api/...` should return **`101 Switching Protocols`** and load the VM console.