# 02 — Windows 11 Endpoint & Sysmon Deployment

This guide details provisioning a **Windows 11 Pro** virtual machine in Oracle VirtualBox and configuring **Microsoft Sysinternals Sysmon** with Olaf Hartong's `sysmon-modular` configuration to generate rich endpoint telemetry for Wazuh SIEM.

---

## Step 1: Create the Windows 11 VM in VirtualBox

1. Open **Oracle VirtualBox Manager** and click **New**.
2. Set the VM Name (e.g., `window11`), select your `Windows.iso` image, and choose **Microsoft Windows > Windows 11 (64-bit)**.

![Create Windows 11 VM](./images/01-vbox-win11-create.png)

3. Configure **Base Memory** (`4096 MB` minimum), **2+ CPUs**, and ensure **Use EFI** is checked.

![Configure Windows 11 Hardware](./images/02-vbox-win11-hardware.png)

4. Create a new **VDI** virtual hard disk with **80.00 GB** capacity and click **Finish**.

![Create Windows 11 Virtual Disk](./images/03-vbox-win11-disk.png)

---

## Step 2: Install Windows 11 Pro

1. Start the VM and select your language, time/currency format, and keyboard layout.

![Windows 11 Language Selection](./images/04-win11-language.png)

2. Choose **Install Windows 11**, check the acknowledgment box, and click **Next**.

![Windows 11 Setup Option](./images/05-win11-setup-option.png)

3. Select **Windows 11 Pro** from the operating system list.

![Select Windows 11 Pro](./images/06-win11-select-pro.png)

4. Select **Disk 0 Unallocated Space** (`80.0 GB`) and click **Next**.

![Select Disk Partition](./images/07-win11-disk-partition.png)

5. Review the installation summary and click **Install**.

![Ready to Install Windows 11](./images/08-win11-ready-to-install.png)

6. Allow Windows 11 to complete file installation and automated reboots, then finish the Out-of-Box Experience (OOBE) account and PIN setup.

![Installing Windows 11 Phase 1](./images/09-win11-installing-1.png)
![Installing Windows 11 Phase 2](./images/10-win11-installing-2.png)

---

## Step 3: Download & Install Sysmon with Modular Config

1. Download **Sysmon** from Microsoft Sysinternals:
   `https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon`

![Download Sysmon from Microsoft Sysinternals](./images/11-download-sysmon.png)

2. Right-click `Sysmon.zip` in your Downloads folder and select **Extract All...**.

![Extract Sysmon Archive](./images/12-extract-sysmon.png)

3. Download a modular Sysmon XML configuration (e.g., `sysmonconfig-15.21.xml`) from Olaf Hartong's `sysmon-modular` repository:
   `https://github.com/olafhartong/sysmon-modular/releases`

![Download Sysmon Modular Config](./images/13-download-sysmon-config.png)

4. Move `sysmonconfig-15.21.xml` into the extracted `Sysmon` directory alongside `Sysmon.exe` and `Sysmon64.exe`.

![Sysmon Directory Contents](./images/14-sysmon-folder-files.png)

5. Open **Windows PowerShell as Administrator**, navigate to the Sysmon folder, and install the Sysmon driver and service:
   ```powershell
   cd C:\Users\<USER>\Downloads\Sysmon
   .\Sysmon.exe -i .\sysmonconfig-15.21.xml
   ```

![Install Sysmon via PowerShell](./images/15-install-sysmon-ps.png)

---

## Step 4: Validate Sysmon Event Logging

1. Open **Event Viewer** (`eventvwr.msc`).
2. Navigate to **Applications and Services Logs > Microsoft > Windows > Sysmon > Operational**.
3. Confirm that live events (such as Event ID 1 Process Create and Event ID 13 Registry Value Set) are actively populating.

![Verify Sysmon Logs in Event Viewer](./images/16-verify-sysmon-eventviewer.png)
