# Ubuntu Migration to New SSD - Comprehensive Step-by-Step Guide

## Overview

This guide provides a detailed process for migrating an existing Ubuntu installation from one SSD to another in a dual-boot system with Windows. The goal is to move Ubuntu to the new SSD while keeping all data intact, resulting in a setup where one SSD hosts Windows and the other hosts Ubuntu, both bootable independently via GRUB. This maintains dual-boot functionality.

**Important Assumptions and Warnings:**
- The original SSD has a dual-boot setup (Ubuntu + Windows).
- The new SSD is empty or can be wiped.
- Device names (e.g., `/dev/nvme0n1`, `/dev/nvme1n1`) vary by system; always verify using tools like `lsblk` or `blkid` to avoid data loss.
- This process involves partitioning, copying files, and bootloader configuration—mistakes can lead to data loss or unbootable systems. Back up critical data from both OSes before starting.
- Use a reliable power source; interruptions during copying or partitioning can corrupt data.
- If you're unfamiliar with Linux commands, proceed with caution and consider seeking help from forums like Ask Ubuntu or Reddit's r/linux.
- The guide assumes UEFI boot mode (common on modern systems). If using legacy BIOS, steps for GRUB installation will differ—verify your boot mode in BIOS/UEFI settings.
- Test booting into both OSes after each major step where possible.

---

## Prerequisites

- **Hardware:**
  - Original SSD: Contains Ubuntu and Windows partitions.
  - New SSD: Empty or wipeable (ensure it's detected in BIOS/UEFI).
  - USB drive (at least 4GB) for creating a Ubuntu live USB.
- **Software:**
  - Ubuntu ISO file (download from the official Ubuntu website: https://ubuntu.com/download/desktop).
  - Rufus (for creating bootable USB on Windows; download from https://rufus.ie).
  - Optional: GParted ISO for a dedicated partitioning live USB (download from https://gparted.org).
- **Backup:** 
  - Back up all important files from Ubuntu and Windows to an external drive or cloud storage.
  - Create a Windows recovery USB in case something goes wrong with the Windows bootloader.
- **Knowledge Check:** Familiarize yourself with BIOS/UEFI access (keys like F2, F10, Del, or Esc during boot) and basic terminal commands.
- **Time Estimate:** 2-4 hours, plus potential troubleshooting.

---

## Step 0: Prepare Ubuntu Live USB

A live USB allows booting into a temporary Ubuntu environment without affecting your installed OSes. This is essential for partitioning and copying files safely.

1. On your Windows system (or another computer), download the Ubuntu ISO.
2. Insert a USB drive (it will be wiped, so back up any data on it).
3. Open Rufus.
4. In Rufus:
   - Select your USB device from the dropdown (double-check to avoid selecting a wrong drive).
   - Click "Select" and choose the Ubuntu ISO file.
   - Leave default settings: Partition scheme (GPT for UEFI), File system (FAT32).
   - Ensure "Persistent partition size" is set to 0 if you don't need persistence.
5. Click "Start" and confirm the warning about data erasure. Wait for the process to complete (5-15 minutes).

**Cautions:**
- If Rufus fails, try another USB drive or tool like Etcher.
- Verify the USB after creation: Boot from it on another machine if possible.
- Optional: Prepare a GParted live USB using the same Rufus steps with the GParted ISO. This is useful for advanced partitioning, especially for NTFS (Windows) adjustments later.

---

## Step 0a: Boot into Ubuntu Live USB

1. Insert the Ubuntu live USB into your laptop/PC.
2. Reboot the system.
3. Enter BIOS/UEFI settings (press the appropriate key during boot logo—check your device's manual if unsure).
4. In BIOS/UEFI:
   - Navigate to the Boot tab.
   - Set the USB drive as the first boot device (disable Secure Boot temporarily if it blocks the USB).
   - Save changes and exit (usually F10 to save).
5. The system should boot from the USB. Select "Try Ubuntu" (not "Install Ubuntu") to load the live desktop environment.

**Cautions:**
- If the USB doesn't boot, recheck BIOS settings or recreate the USB.
- Disable Fast Boot in BIOS if booting issues persist.
- Once in the live session, open a terminal (Ctrl+Alt+T) and run `lsblk` to identify your SSDs and partitions. Note them down:
  - Example output: `/dev/nvme0n1` (original SSD), `/dev/nvme1n1` (new SSD).
  - Identify partitions: e.g., `/dev/nvme0n1pX` for old Ubuntu (ext4), `/dev/nvme0n1pY` for EFI (FAT32), Windows partitions (NTFS).

---

## Step 1: Partition the New SSD

Partitioning prepares the new SSD for Ubuntu. We'll create space for the root filesystem and later an EFI partition.

1. In the Ubuntu live session, open GParted (search for it in the menu; if not installed, run `sudo apt update && sudo apt install gparted`).
2. In GParted:
   - Select the new SSD from the dropdown (e.g., `/dev/nvme1n1`—confirm with `lsblk`).
   - Delete any existing partitions (right-click > Delete; this wipes the drive, so ensure it's the correct one).
   - Create a new partition: Right-click unallocated space > New.
     - File system: ext4.
     - Size: Nearly the full drive (e.g., 499-512 GB, leaving ~512 MB unallocated at the start for EFI later).
     - Label: Optional, e.g., "Ubuntu_New".
3. Click the green checkmark to apply changes immediately.

**What Each Action Does:**
- Deleting partitions: Frees up space by removing any existing data structures.
- Creating ext4 partition: ext4 is Ubuntu's default filesystem, optimized for Linux with journaling for data integrity.

**Cautions:**
- Triple-check the selected drive in GParted—wrong selection can erase Windows or data.
- If the new SSD has data, back it up first.
- Apply changes before closing GParted to avoid pending operations.
- Don't create the EFI partition yet; we'll do it properly in a later step to ensure correct placement and flags.

---

## Step 2: Mount Old and New Ubuntu Partitions

Mounting makes the filesystems accessible for copying.

In the terminal:

```bash
sudo mkdir -p /mnt/src /mnt/dest
sudo mount /dev/<old_ubuntu_partition> /mnt/src   # e.g., /dev/nvme0n1p5
sudo mount /dev/<new_ext4_partition> /mnt/dest    # e.g., /dev/nvme1n1p1
```

**What Each Command Does:**
- `sudo mkdir -p /mnt/src /mnt/dest`: Creates directories if they don't exist (`-p` prevents errors for existing ones). These are mount points.
- `sudo mount /dev/<partition> /mnt/path`: Attaches the partition's filesystem to the specified directory, allowing read/write access.

**Cautions:**
- Replace placeholders with actual partitions from `lsblk` (e.g., look for TYPE="ext4" and SIZE matching your Ubuntu install).
- If mount fails (e.g., "wrong fs type"), verify the partition is ext4 and not mounted elsewhere.
- Run `lsblk -f` to confirm filesystems.

---

## Step 3: Copy Files with Rsync

Rsync efficiently copies all files, preserving permissions and structure.

```bash
sudo rsync -aAXv /mnt/src/ /mnt/dest/
```

**What Each Command Does:**
- `sudo rsync -aAXv`: Copies files recursively.
  - `-a`: Archive mode (preserves permissions, ownership, timestamps, symlinks).
  - `-A`: Preserves ACLs (access control lists).
  - `-X`: Preserves extended attributes.
  - `-v`: Verbose output for progress.
- Source `/mnt/src/` to destination `/mnt/dest/` (trailing slash ensures contents are copied, not the directory itself).

**Common Errors and Fixes:**
- **Bus error or I/O error:** Indicates hardware issues (e.g., loose SSD connection) or live USB instability. Reboot the live USB, remount, and retry.
- **Session hangs (e.g., unable to allocate pty):** Reboot live USB and redo mounts.
- If interrupted: Resume with `--ignore-existing` to skip already-copied files:
  ```bash
  sudo rsync -aAXv --ignore-existing /mnt/src/ /mnt/dest/
  ```
- Post-copy check: Run `ls /mnt/dest`. If files are nested under a "src" folder (rare error), correct with:
  ```bash
  sudo mv /mnt/dest/src/* /mnt/dest/
  sudo mv /mnt/dest/src/.* /mnt/dest/ 2>/dev/null  # Moves hidden files, ignores errors
  sudo rm -rf /mnt/dest/src
  ```

**Cautions:**
- This can take 30-60 minutes depending on data size. Monitor progress.
- Ensure enough free space on the new partition.
- Verify copy integrity: Compare file counts/sizes with `du -sh /mnt/src` and `/mnt/dest` after.

---

## Step 4: Bind Mount System Directories

Bind mounts make system directories available in the new environment for chroot.

```bash
sudo mount --bind /dev /mnt/dest/dev
sudo mount --bind /proc /mnt/dest/proc
sudo mount --bind /sys /mnt/dest/sys
sudo mount --bind /run /mnt/dest/run
```

**What Each Command Does:**
- `sudo mount --bind /source /target`: Creates a view of the source directory at the target, allowing access to live system resources (e.g., devices, processes) within the chrooted environment.

**Cautions:**
- These are temporary and must be done before chroot.
- If errors occur, unmount everything (`sudo umount /mnt/dest/*`) and remount.

---

## Step 5: Chroot into the New Ubuntu Environment

Chroot changes the root directory to the new installation for running commands as if booted into it.

```bash
sudo chroot /mnt/dest /bin/bash
```

**What Each Command Does:**
- `sudo chroot /mnt/dest /bin/bash`: Sets `/mnt/dest` as the new root and starts a bash shell.

**Common Errors and Fixes:**
- **/bin/bash: No such file or directory:** Rsync failed to copy system files—recheck Step 3.
- **Mount or pty errors:** Stale session; reboot live USB, redo mounts, and retry.
- To exit chroot later: Type `exit`.

**Cautions:**
- Inside chroot, you're operating on the new Ubuntu—commands affect it directly.
- If network is needed inside chroot, bind `/etc/resolv.conf` first: `sudo mount --bind /etc/resolv.conf /mnt/dest/etc/resolv.conf`.

---

## Step 6: Create and Configure EFI Partition

The EFI partition is required for UEFI booting and stores bootloaders.

1. While still in the live session (exit chroot if inside), open GParted.
2. Select the new SSD.
3. Resize the ext4 partition: Right-click > Resize/Move, shrink from the *start* by ~512 MB (creates unallocated space at the beginning).
4. Create a new partition in the unallocated space:
   - File system: FAT32.
   - Size: ~512 MB.
   - Label: Optional, e.g., "EFI_New".
5. Set flags: Right-click the new partition > Manage Flags > Check "boot" and "esp".
6. Apply changes.
7. Back in terminal (re-enter chroot if needed), mount the EFI:
   ```bash
   mkdir -p /boot/efi  # Create mount point if missing
   mount /dev/<new_efi_partition> /boot/efi  # e.g., /dev/nvme1n1p1
   ```

**What Each Action Does:**
- Resizing: Frees space at the drive's start (EFI should be first for compatibility).
- Creating FAT32: Standard for EFI System Partition (ESP).
- Flags: "boot/esp" mark it as EFI, ensuring GRUB recognizes it.
- Mounting: Attaches the EFI for bootloader installation.

**Cautions:**
- Resizing from the start is safe if unallocated space is created correctly, but backup data first.
- Confirm partition with `lsblk` (TYPE="vfat" for FAT32).
- If EFI already exists on the new SSD, reuse it but ensure flags are set.

---

## Step 7: Install and Update GRUB Bootloader

GRUB handles dual-booting by detecting both OSes.

Inside chroot:

```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
update-grub
exit
```

**What Each Command Does:**
- `grub-install ...`: Installs GRUB to the EFI partition.
  - `--target=x86_64-efi`: Specifies UEFI mode for 64-bit systems.
  - `--efi-directory=/boot/efi`: Points to the mounted EFI.
  - `--bootloader-id=ubuntu`: Names the bootloader entry.
- `update-grub`: Scans for OSes (Ubuntu, Windows) and updates the GRUB menu configuration (/boot/grub/grub.cfg).
- `exit`: Leaves chroot.

**Cautions:**
- Ensure EFI is mounted before running.
- If errors (e.g., "no EFI found"), remount EFI and retry.
- `update-grub` output should list Windows Boot Manager— if not, check if Windows EFI is accessible (it might need manual addition later).

---

## Step 8: Cleanup, Unmount, and Reboot

Unmount to safely detach filesystems.

```bash
sudo umount -lR /mnt/dest
```

**What Each Command Does:**
- `sudo umount -lR /mnt/dest`: Unmounts all sub-mounts under /mnt/dest.
  - `-l`: Lazy unmount (detaches even if busy).
  - `-R`: Recursive for all binds.

Then:
1. Remove the live USB.
2. Reboot: `sudo reboot`.
3. Enter BIOS/UEFI and set the new SSD as the first boot device.
4. Boot: You should see the GRUB menu with Ubuntu and Windows options.

**Cautions:**
- If unmount fails (busy), close any open files/explorers in /mnt/dest and retry.
- Test booting: Select Ubuntu (boots from new SSD) and Windows (boots from original SSD).
- If GRUB doesn't appear, boot from live USB and reinstall GRUB.

---

## Step 9: Remove Old Ubuntu Partition

Once migration is confirmed:

1. Boot into Windows.
2. Open Disk Management (right-click Start > Disk Management).
3. Identify the old Ubuntu partition (ext4, unlabeled or "Unknown").
4. Right-click > Delete Volume (confirms it's not Windows or EFI).

**Cautions:**
- Do NOT delete EFI, Windows, or recovery partitions—use `lsblk` from live USB if unsure.
- Deleting creates unallocated space on the original SSD.

---

## Step 9b: Optional - Format or Merge Freed Space into Windows

To reclaim space for Windows:

1. Prepare and boot into GParted live USB (from Prerequisites).
2. In GParted (boots automatically):
   - Press Enter at prompts for defaults (language, mode).
   - Select the original SSD.
   - Options:
     - Format unallocated as NTFS: Right-click > New > File system: NTFS > Apply.
     - Or resize Windows partition: Right-click Windows NTFS > Resize/Move > Extend to include unallocated space > Apply.
3. Reboot and remove USB.

**Cautions:**
- Resizing can fail if recovery partitions block it—move them if needed (advanced).
- NTFS is Windows-compatible; Linux can read/write it.
- Apply changes and verify in Windows Disk Management after.

---

## Step 10: Update GRUB Menu on New Ubuntu

To clean up old entries:

1. Boot into the new Ubuntu.
2. Open terminal:
   ```bash
   sudo update-grub
   ```

**What Each Command Does:**
- `sudo update-grub`: Rescans OSes, removing references to the deleted old Ubuntu while retaining Windows.

**Cautions:**
- Run this after deleting the old partition to avoid stale entries.
- If Windows isn't detected, ensure its EFI is on a detectable drive or manually edit /etc/grub.d/ files (advanced).

---

## Additional Notes & Gotchas

- **Verification Tools:** Always use `lsblk`, `blkid`, or `fdisk -l` to confirm devices/partitions before actions.
- **EFI Best Practices:** Each SSD should have its own EFI for independent booting, but GRUB can chainload Windows from the other drive.
- **Common Pitfalls:**
  - Rsync interruptions: Use `--ignore-existing` for resumes.
  - Boot issues: Check Secure Boot (disable if needed), or use `boot-repair` tool from live USB.
  - Data integrity: After migration, run `fsck /dev/<new_ext4_partition>` from live USB to check for errors.
  - Partition alignment: GParted handles this, but ensure alignments are optimal for SSD performance.
- **If Something Goes Wrong:**
  - Unbootable Ubuntu: Boot live USB, chroot, and reinstall GRUB.
  - Unbootable Windows: Use Windows recovery USB to repair bootloader.
  - Consult resources: Ubuntu forums, man pages (e.g., `man rsync`), or Stack Exchange.
- **Customization:** Adjust sizes based on your needs (e.g., add swap partition if desired).
- **Final Setup:** You now have Ubuntu on the new SSD, Windows on the old, with GRUB managing dual-boot. Both SSDs are independent if swapped.

---

## Done

Congratulations! Your Ubuntu is migrated with data intact, and the system is dual-boot ready. Test thoroughly: Boot each OS, check files, and run updates (`sudo apt update && sudo apt upgrade` in Ubuntu). If issues arise, revert using backups.
