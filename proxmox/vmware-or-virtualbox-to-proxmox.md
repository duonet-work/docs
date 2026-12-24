# Migrating a VMware or VirtualBox VM to Proxmox

## Step 1 - Copy the Disk to USB

Shut down the source VM completely (do not leave it in a saved state, and delete/consolidate any snapshots).

Copy your `.vmdk` (VMware) or `.vdi` (VirtualBox) file to a USB drive formatted as **exFAT**, **NTFS**, or **ext4** (avoid FAT32, which has a 4 GB file size limit).

> [!NOTE]
> **VMware:** If your VM uses multi-file disks (e.g., `vm.vmdk` plus `vm-flat.vmdk` or `-s001.vmdk` files), copy **all** of them into the same folder on the USB drive.

## Step 2 - Mount the USB in the Proxmox Shell

Find your USB partition name (usually the largest partition on `sdb`, `sdc`, etc.):

```bash
lsblk
```

Mount it to a local folder (replace `sdX1` with your actual partition):

```bash
mkdir -p /mnt/usb
mount /dev/sdX1 /mnt/usb
```

## Step 3 - Create the VM

Create a new VM in the Proxmox GUI with these settings:

- **General:** Name and VM ID as desired
- **OS:** Select **Do not use any media**
- **System:** Default (or switch BIOS to **OVMF (UEFI)** and add an **EFI Disk** with **Pre-Enroll keys** unchecked if the original VM used UEFI)
- **Disks:** Click the trash can icon next to `scsi0` so the VM has no disks
- **CPU / Memory:** Match or adjust as needed
- **Network:** Default (for Windows, switching Model to **Intel E1000** ensures network works before VirtIO drivers are installed)

## Step 4 - Import the Disk

Import the disk into your new VM (for multi-file VMware disks, point to the main descriptor `.vmdk`):

```bash
qm disk import <vmid> "/mnt/usb/<your-file.vmdk-or-vdi>" <storage-name>
```

Example:

```bash
qm disk import 105 "/mnt/usb/win10.vdi" local-lvm
```

Once the import finishes, safely unmount the USB drive:

```bash
umount /mnt/usb
```

## Step 5 - Attach the Disk & Match Firmware

Open your new VM in the Proxmox GUI, go to **Hardware**, double-click **Unused Disk 0**, and attach it:

- **Windows VMs (VirtualBox or VMware):** Set **Bus/Device** to **SATA** (Windows does not include VirtIO drivers by default and will BSOD with `INACCESSIBLE_BOOT_DEVICE` on VirtIO SCSI).
- **Linux VMs:** **SCSI** (with the default **VirtIO SCSI single** controller) usually works out of the box; fall back to **SATA** if it fails to find the root drive.

### If Proxmox Says "No Bootable Device" (UEFI Mismatch)

Most modern VMware VMs (and some VirtualBox VMs) use UEFI instead of Legacy BIOS. If it fails at the BIOS screen:

1. Go to **Hardware → BIOS** and change it to **OVMF (UEFI)**.
2. Click **Add → EFI Disk**, choose your storage, and **uncheck Pre-Enroll keys**.

## Step 6 - Set the Boot Order

Go to **Options → Boot Order**, double-click it, check **Enabled** next to your newly attached drive (`sata0` or `scsi0`), and drag it to the top of the list. Start the VM.