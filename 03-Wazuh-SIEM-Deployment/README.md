# 03 — Wazuh SIEM Deployment, Sysmon Ingestion & Custom Detection Rules

This guide covers deploying **Wazuh 4.14.11** on Proxmox VE via the official OVA appliance, enrolling the Windows 11 agent, forwarding Sysmon telemetry, configuring Wazuh archives for raw log visibility, and authoring a custom MITRE ATT&CK detection rule (`100002`) for **Mimikatz** credential dumping (`T1003`).

---

## Part 1: Deploy Wazuh OVA on Proxmox VE

### Step 1: Transfer & Extract the Wazuh OVA
1. Open a terminal on your Proxmox node (`mkdir -p /var/lib/vz/wazuh`), then copy the downloaded `wazuh-4.14.11.ova` from your workstation via `scp`:
   ```bash
   scp "D:\Proxmox\wazuh-4.14.11.ova" root@<PROXMOX_IP>:/var/lib/vz/wazuh/
   ```

![Transfer Wazuh OVA via SCP](./images/01-scp-wazuh-ova.png)

2. In the Proxmox Shell, navigate to `/var/lib/vz/wazuh` and extract the OVA archive:
   ```bash
   cd /var/lib/vz/wazuh
   tar -xvf wazuh-4.14.11.ova
   ```

![Extract Wazuh OVA Archive](./images/02-extract-wazuh-ova.png)

### Step 2: Create the Wazuh VM Container
1. Right-click your Proxmox node (`pve`) and select **Create VM**.
2. Set **VM ID** (e.g., `100`) and **Name** (`Wazuh`).

![Create Wazuh VM General](./images/03-proxmox-create-wazuh-general.png)

3. On the **OS** tab, select **Do not use any media**.

![Create Wazuh VM OS Tab](./images/04-proxmox-create-wazuh-os.png)

4. On the **System** tab, set **Machine** to `q35` and **SCSI Controller** to `VirtIO SCSI single`.

![Create Wazuh VM System Tab](./images/05-proxmox-create-wazuh-system.png)

5. On the **Disks** tab, delete the default disk (we will import the VMDK from the OVA). Assign at least **4 CPU cores** and **8192 MB (8 GB) RAM**, then click **Finish**.

![Create Wazuh VM Confirm](./images/06-proxmox-create-wazuh-confirm.png)
![Wazuh VM Created](./images/07-proxmox-wazuh-vm-created.png)

### Step 3: Import VMDK Disk & Configure Boot Order
1. In the Proxmox Shell inside `/var/lib/vz/wazuh`, import `wazuh-4.14.11-disk-1.vmdk` into VM `100`:
   ```bash
   qm importdisk 100 wazuh-4.14.11-disk-1.vmdk local-lvm --format raw
   ```

![Import Wazuh VMDK Disk](./images/08-qm-importdisk-progress.png)
![Disk Import Complete](./images/09-qm-importdisk-complete.png)

2. Open **VM 100 > Hardware**, double-click **Unused Disk 0**, and click **Add** to attach it as `scsi0`.

![Attach Unused Disk](./images/10-attach-unused-disk.png)

3. Navigate to **VM 100 > Options > Boot Order**, uncheck `ide2` and `net0`, enable `scsi0`, and move it to the top.

![Configure Wazuh Boot Order](./images/11-wazuh-boot-order.png)

### Step 4: Boot & Access the Wazuh Dashboard
1. Start VM `100`, open **Console**, and log in with the default OVA console credentials (`wazuh-user` / `wazuh`). Run `ip a` to obtain the VM's IPv4 address.

![Wazuh Console Login and IP](./images/12-wazuh-console-ip.png)

2. Open `https://<WAZUH_IP>` in your browser, proceed past the self-signed certificate warning, and log in with `admin` / `admin`.

![Wazuh SSL Warning](./images/13-wazuh-ssl-warning.png)
![Wazuh Web Login](./images/14-wazuh-web-login.png)
![Wazuh Overview Dashboard](./images/15-wazuh-overview-dashboard.png)

---

## Part 2: Enroll Windows 11 Agent & Ingest Sysmon Logs

### Step 1: Deploy the Windows Agent
1. In the Wazuh dashboard, click **Deploy new agent**.

![Click Deploy New Agent](./images/16-deploy-new-agent-btn.png)

2. Select **Windows (MSI 32/64 bits)** and enter the Wazuh Manager IP address.

![Select Windows Package and Server IP](./images/17-agent-select-os-ip.png)

3. Assign a unique agent name (e.g., `Iffi-win11`) and copy the generated PowerShell installation command.

![Copy Agent Install Command](./images/18-agent-name-command.png)

4. Run the command in an **Administrator PowerShell** prompt on the Windows 11 VM and start the service (`net start wazuhsvc`):
   ```powershell
   Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='<WAZUH_IP>' WAZUH_AGENT_NAME='Iffi-win11'
   net start wazuhsvc
   ```

![Install Wazuh Agent in PowerShell](./images/19-install-agent-ps.png)

5. Verify that `Iffi-win11` registers under **Endpoints** in the Wazuh dashboard.

![Agent Registered in Wazuh](./images/20-agent-registered-list.png)

### Step 2: Configure Sysmon Channel Collection
1. On the Windows 11 VM, navigate to `C:\Program Files (x86)\ossec-agent\` and open `ossec.conf` in Notepad as Administrator.

![Navigate to ossec-agent Directory](./images/21-ossec-agent-folder.png)
![Open ossec.conf](./images/22-ossec-conf-file.png)

2. Confirm the Sysmon Operational channel name (`Microsoft-Windows-Sysmon/Operational`) in Event Viewer Properties and ensure the `<localfile>` block is present inside `ossec.conf`:
   ```xml
   <localfile>
     <location>Microsoft-Windows-Sysmon/Operational</location>
     <log_format>eventchannel</log_format>
   </localfile>
   ```

![Add Sysmon EventChannel to ossec.conf](./images/23-add-sysmon-localfile.png)

3. Open `services.msc`, right-click **Wazuh**, and select **Restart**.

![Restart Wazuh Windows Service](./images/24-restart-wazuh-service.png)

4. Navigate to **Explore > Discover** in the Wazuh dashboard and search for `sysmon` to confirm `Microsoft-Windows-Sysmon/Operational` events are arriving.

![Verify Sysmon Telemetry in Discover](./images/25-verify-sysmon-discover.png)

---

## Part 3: Enable Archive Logging & Author Custom Mimikatz Detection Rule

### Step 1: Download Mimikatz for Controlled Adversary Simulation
1. Temporarily disable Microsoft Defender Real-time Protection on the isolated Windows 11 lab VM.
2. Download `mimikatz_trunk.zip` from `https://github.com/gentilkiwi/mimikatz/releases` and extract it.

![Download Mimikatz Release](./images/26-download-mimikatz.png)

### Step 2: Enable Wazuh `logall_json` & Filebeat Archives
To inspect raw Sysmon telemetry prior to rule creation, enable full archive logging on the Wazuh Manager:
1. SSH into the Wazuh Manager (`root@<WAZUH_IP>`), back up `ossec.conf`, and edit it:
   ```bash
   cp /var/ossec/etc/ossec.conf ~/ossec_backup.conf
   nano /var/ossec/etc/ossec.conf
   ```

![Backup Manager ossec.conf](./images/27-backup-manager-ossec.png)

2. Inside the `<global>` section, set both `<logall>` and `<logall_json>` to `yes`:
   ```xml
   <logall>yes</logall>
   <logall_json>yes</logall_json>
   ```

![Enable logall and logall_json](./images/28-enable-logall-json.png)

3. Restart `wazuh-manager`:
   ```bash
   systemctl restart wazuh-manager.service
   ```

![Restart Wazuh Manager](./images/29-restart-wazuh-manager.png)

4. Edit `/etc/filebeat/filebeat.yml` and set `archives: enabled: true` under `filebeat.modules`:

![Enable Filebeat Archives](./images/30-enable-filebeat-archives.png)

5. Restart `filebeat`:
   ```bash
   systemctl restart filebeat.service
   ```

![Restart Filebeat Service](./images/31-restart-filebeat.png)

### Step 3: Create the `wazuh-archives-*` Index Pattern
1. In the Wazuh UI, open the left navigation menu and go to **Dashboard management > Index patterns**.

![Open Dashboard Management](./images/32-dashboard-management.png)
![Select Index Patterns](./images/33-index-patterns-menu.png)

2. Click **Create index pattern**, enter `wazuh-archives-*`, select `timestamp` as the primary time field, and click **Create index pattern**.

![Click Create Index Pattern](./images/34-create-index-pattern-btn.png)
![Define wazuh-archives-* Pattern](./images/35-define-archives-pattern.png)
![Configure Timestamp Field](./images/36-configure-archives-timestamp.png)

### Step 4: Execute Mimikatz & Inspect Raw Sysmon Telemetry
1. On the Windows 11 VM, open PowerShell and launch `.\mimikatz.exe`.

![Execute Mimikatz in PowerShell](./images/37-run-mimikatz-ps.png)

2. Switch the index pattern in **Discover** to `wazuh-archives-*` and search for `mimikatz` to inspect the raw Sysmon Event ID 1 fields (`data.win.eventdata.originalFileName`, `data.win.eventdata.hashes`).

![Inspect Mimikatz in Wazuh Archives](./images/38-discover-mimikatz-archive.png)

### Step 5: Author Custom Detection Rule `100002`
1. Navigate to **Server management > Rules > Custom rules**, open `local_rules.xml`, and add the following rule matching Sysmon Event ID 1 (`sysmon_event1`) where `originalFileName` matches `mimikatz.exe`:
   ```xml
   <rule id="100002" level="10">
     <if_group>sysmon_event1</if_group>
     <field name="win.eventdata.originalFileName" type="pcre2">(?i)mimikatz\.exe</field>
     <description>Mimikatz Usage Detected</description>
     <mitre>
       <id>T1003</id>
     </mitre>
   </rule>
   ```
2. Click **Save** and reload the manager.

![Add Custom Rule 100002 in local_rules.xml](./images/39-add-custom-rule-100002.png)

3. Re-execute `mimikatz.exe` on the endpoint, switch back to the `wazuh-alerts-*` index pattern in **Discover**, and verify that Rule `100002` (`Mimikatz Usage Detected`, Level `10`, MITRE `T1003`) triggers.

![Rule 100002 Alert in Discover](./images/40-rule-100002-discover-hit.png)
![Rule 100002 Alert Metadata](./images/41-rule-100002-field-details.png)
