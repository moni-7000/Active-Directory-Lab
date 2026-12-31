# **Build Log**

**12-30-2026  - VM setup and installation**

**What I did:**
- Checked if Virtualization was enabled.
- Downloaded and installed Oracle Virtualbox.
- Downloaded and installed Windows Server 2025 ISO.
- Created a new VM named "DC01" using the ISO:
  - *4096 MB RAM*
  - *2 CPUs*
  - *60 GB Disk Size*
  
![DC01 Settings](../ScreenShots/DC01create1.png)
![DC01 Settings2](../ScreenShots/DC01create2.png)

- After this, I started the VM and began the Windows Server installation
- Renamed to DC01 in server manager, and took a snapshot in VirtualBox

  ![Server Manager](../ScreenShots/image_2026-12-30_210836362.png)


**Challenges faced during this step:**
- Problem: Black screen upon first starting VM
  - Actions taken: Waited, observed logs, and saw it stalled during EFI startup
  - Solution: Disabaling UEFI (used BIOS instead)
  - Result: VM was able to boot correctly and begin Windows Server installation.

**Things that I learned:**
- Differences between BIOS & MBR, vs UEFI & GPT: MBR tops out at about 2TB disk space and 4 maximum partitions, while GPT goes far beyond.
