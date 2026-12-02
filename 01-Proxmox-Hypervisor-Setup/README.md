# 01 — Proxmox VE Hypervisor Setup

This guide covers deploying **Proxmox Virtual Environment (Proxmox VE)** as the underlying virtualization platform for the SOC infrastructure (Wazuh SIEM and TheHive Server). Two deployment paths are documented:
1. **Primary Setup:** Nested virtualization on **Windows Hyper-V** (Proxmox VE 9.2 / 9.3).
2. **Alternative Setup:** Nested virtualization on **Oracle VirtualBox**.

---

## Prerequisites & ISO Download

1. Download the official **Proxmox VE ISO Installer** from the Proxmox downloads portal:
   `https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso`

![Download Proxmox VE ISO](./images/01-download-proxmox-iso.png)

---

## Path A: Installing Proxmox VE on Windows Hyper-V

### Step 1: Enable Windows Hyper-V
1. Open **Turn Windows features on or off** (`optionalfeatures.exe`), check **Hyper-V**, and click **OK**.

![Enable Hyper-V in Windows Features](./images/02-enable-hyper-v.png)

2. Wait for Windows to search for and install the required Hyper-V components.

![Installing Hyper-V Files](./images/03-hyper-v-installing.png)

3. Click **Restart now** to reboot the host machine and apply the changes.

![Restart Windows Host](./images/04-hyper-v-restart.png)

### Step 2: Create the Proxmox Virtual Machine
1. Launch **Hyper-V Manager**, select your host node, and choose **New > Virtual Machine...** from the Actions pane.

![Hyper-V Manager New VM](./images/05-hyper-v-manager.png)
![New Virtual Machine Wizard](./images/06-new-vm-wizard.png)

2. Specify the VM name (e.g., `Proxmox`) and storage directory.

![Specify VM Name and Location](./images/07-vm-name-location.png)

3. Select **Generation 2** for UEFI-based firmware support.

![Select Generation 2](./images/08-vm-generation-2.png)

4. Assign at least **6144 MB (6 GB)** of startup memory (increase based on host RAM so you can run Wazuh and TheHive concurrently) and uncheck Dynamic Memory if desired.

![Assign Startup Memory](./images/09-vm-assign-memory.png)

5. Connect the network adapter to **Default Switch** (or an External Virtual Switch for LAN access).

![Configure Networking](./images/10-vm-networking.png)

6. Attach the downloaded `proxmox-ve_*.iso` installer in **Installation Options**, then click **Finish**.

### Step 3: Disable Secure Boot & Install Proxmox VE
1. Open **Settings** for the `Proxmox` VM, navigate to **Security**, and uncheck **Enable Secure Boot**.

![Disable Secure Boot](./images/11-disable-secure-boot.png)

2. Double-click the VM and click **Start**.

![Start Proxmox VM](./images/12-start-proxmox-vm.png)

3. At the Proxmox VE boot menu, select **Install Proxmox VE (Graphical)**.

![Proxmox Boot Menu](./images/13-proxmox-boot-menu.png)

4. Review and accept the **End User License Agreement (EULA)**.

![Proxmox EULA](./images/14-proxmox-eula.png)

5. Select your target virtual hard disk, then configure your **Country**, **Time zone**, and **Keyboard Layout**.

![Location and Time Zone Selection](./images/15-proxmox-timezone.png)

6. Set a strong `root` administration password and enter an administrator email address.

![Administration Password and Email](./images/16-proxmox-password.png)

7. Verify or customize the **Management Network Configuration** (Hostname FQDN, static IP CIDR, Gateway, and DNS Server).

![Management Network Configuration](./images/17-proxmox-network-config.png)

8. Review the installation **Summary** and click **Install**.

![Installation Summary](./images/18-proxmox-summary.png)

### Step 4: Access the Proxmox Web Interface
1. Once rebooted, the console displays the management URL (`https://<PROXMOX_IP>:8006/`).

![Proxmox Console Management URL](./images/19-proxmox-console-url.png)

2. Navigate to `https://<PROXMOX_IP>:8006/` in your browser, click **Advanced**, and proceed past the self-signed TLS certificate warning.

![Browser SSL Warning](./images/20-proxmox-ssl-warning.png)

3. Log in with username `root` and your configured password to access the Proxmox VE Datacenter dashboard.

![Proxmox VE Dashboard](./images/21-proxmox-dashboard.png)

---

## Path B: Alternative Setup on Oracle VirtualBox

If deploying Proxmox VE inside **Oracle VirtualBox** instead of Hyper-V:

1. Open **VirtualBox Manager**, click **New**, name the VM (e.g., `Proxmox-ve`), attach the `proxmox-ve_*.iso` image, and set Type to **Linux / Debian (64-bit)**.

![VirtualBox New Proxmox VM](./images/22-vbox-new-proxmox.png)

2. Allocate at least **4096 MB** RAM and **2+ vCPUs** (enable Nested VT-x/AMD-V under System > Processor).

![VirtualBox Hardware Allocation](./images/23-vbox-proxmox-hardware.png)

3. Open **Settings > Network > Adapter 1**, set **Attached to** to **Bridged Adapter**, select your active Wi-Fi/Ethernet interface, and set **Promiscuous Mode** to **Allow All**.

![VirtualBox Bridged Network and Promiscuous Mode](./images/24-vbox-proxmox-network.png)

4. Start the VM and complete the Proxmox installer steps (Timezone, Password/Email, static LAN IP configuration, and Summary confirmation).

![VirtualBox Proxmox Timezone](./images/25-vbox-proxmox-timezone.png)
![VirtualBox Proxmox Password](./images/26-vbox-proxmox-password.png)
![VirtualBox Proxmox Network](./images/27-vbox-proxmox-ip.png)
![VirtualBox Proxmox Summary](./images/28-vbox-proxmox-summary.png)

5. When the installer reboots back to the ISO menu, power off the VM, open **Settings > Storage**, and click **Remove Disk from Virtual Drive** to unmount the `.iso` file.

![Unmount Proxmox ISO in VirtualBox](./images/29-vbox-unmount-iso.png)

6. Start the VM, note the `https://<PROXMOX_IP>:8006/` URL in the console, and sign in via your browser using `root`.

![VirtualBox Proxmox Console](./images/30-vbox-proxmox-console.png)
![VirtualBox Proxmox Login](./images/31-vbox-proxmox-login.png)
![VirtualBox Proxmox Web UI](./images/32-vbox-proxmox-ui.png)
