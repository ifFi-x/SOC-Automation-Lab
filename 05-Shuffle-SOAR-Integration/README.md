# 05 — Shuffle SOAR Integration (Wazuh + VirusTotal + TheHive + Email)

This guide walks through building an automated **SOAR playbook in Shuffle** (`shuffler.io`) that receives Wazuh alerts for Rule `100002` (Mimikatz execution), extracts the executable's `SHA256` hash via regex, queries **VirusTotal v3** for file intelligence, creates a structured alert in **TheHive**, and sends an automated triage email to the SOC team.

![Complete Shuffle SOAR Workflow](./images/00-complete-shuffle-workflow.png)

---

## Step 1: Create Shuffle Workflow & Webhook Trigger

1. Sign in to [Shuffle](https://shuffler.io/), navigate to **Workflows**, and click **+ Create Workflow**. Name the workflow (e.g., `Iffi-SocLab`) and select **Create from Scratch**.

![Create Workflow in Shuffle](./images/01-shuffle-create-workflow.png)

2. Drag a **Webhook** trigger onto the canvas, click **Start** so it listens for incoming events, and copy the **Webhook URI**.

![Copy Shuffle Webhook URI](./images/02-shuffle-webhook-uri.png)

---

## Step 2: Configure Wazuh Manager Webhook Integration

1. SSH into the Wazuh Manager and open `/var/ossec/etc/ossec.conf`. Add the `<integration>` block targeting custom rule `100002`:
   ```xml
   <integration>
     <name>shuffle</name>
     <hook_url>https://shuffler.io/api/v1/hooks/webhook_<YOUR_HOOK_ID></hook_url>
     <rule_id>100002</rule_id>
     <alert_format>json</alert_format>
   </integration>
   ```

![Configure Shuffle Integration in Wazuh ossec.conf](./images/03-wazuh-shuffle-integration.png)

2. Restart the Wazuh Manager service:
   ```bash
   systemctl restart wazuh-manager.service
   ```

![Restart Wazuh Manager](./images/04-restart-wazuh-after-hook.png)

3. Trigger `mimikatz.exe` on the Windows 11 VM and open the **Debug** tab in Shuffle to verify that the webhook received the JSON alert payload (`"rule_id": "100002"`, `"title": "Mimikatz Usage Detected"`).

![Verify Webhook Execution in Shuffle Debug](./images/05-shuffle-webhook-debug-hit.png)

---

## Step 3: Extract SHA256 Hash with Shuffle Tools (Regex)

1. Delete the placeholder `Change Me` node, drag **Shuffle Tools** onto the canvas, rename it to `SHA256 hash`, and connect it to `Webhook 1`.
2. Set the action to **Regex capture group** and enter the regex pattern:
   ```regex
   SHA256=([0-9A-Fa-f]{64})
   ```

![Configure Regex Capture Group Node](./images/06-shuffle-regex-node.png)

3. Click the `+` icon inside **Input data** and map the Sysmon hashes field from the runtime webhook payload (`$exec.all_fields.full_log.win.eventdata.hashes`).

![Map Sysmon Hashes Input Field](./images/07-shuffle-regex-input-data.png)

---

## Step 4: Enrich File Hash via VirusTotal v3

1. Drag the **Virustotal v3** app onto the canvas and connect it to the `SHA256 hash` node.

![Add VirusTotal v3 Node](./images/08-shuffle-add-virustotal.png)

2. Click **Add Authentication**, paste your **VirusTotal API key**, set the URL to `https://www.virustotal.com`, and click **Submit**.

![VirusTotal Add Authentication](./images/09-vt-add-auth-btn.png)
![Submit VirusTotal API Key](./images/10-vt-submit-apikey.png)

3. Set the action to **Get a hash report** and initially map `Id` to `$sha256_hash`. Save the workflow, ensure the webhook is active, and re-execute Mimikatz.

![Initial VirusTotal Hash Mapping](./images/11-vt-initial-id-mapping.png)
![Workflow Saved and Webhook Active](./images/12-shuffle-webhook-active.png)
![SHA256 Node Green](./images/13-sha256-node-green.png)

4. **Troubleshooting Note:** Passing the entire `$sha256_hash` JSON object returns `HTTP 404 NotFoundError` from VirusTotal because the regex output stores the captured string inside a list (`group_0`). Update the **Id** parameter to `$sha256_hash.group_0.#` (select `group_0` > list item `#`).

![Debug 404 NotFoundError on Raw Object](./images/14-debug-group0-vt-404.png)
![Map group_0 List Element in VirusTotal Id](./images/15-vt-fix-group0-mapping.png)

5. Re-run the workflow and confirm `Virustotal v3 1` returns `"status": 200` with full file reputation attributes.

![VirusTotal HTTP 200 Success](./images/16-vt-status-200-success.png)

---

## Step 5: Configure TheHive Organisation, Users & SOAR Integration

1. Log in to TheHive (`http://<THEHIVE_VM_IP>:9000`) as `admin@thehive.local` and click `+` to create a new organisation (e.g., `Iffii-SOC`).

![TheHive Create Organisation Button](./images/17-thehive-create-org-btn.png)
![Enter TheHive Organisation Details](./images/18-thehive-org-details.png)
![Organisation Created](./images/19-thehive-org-created.png)

2. Open the `Iffii-SOC` organisation and click **Add User**. Create two `analyst`-profile accounts:
   * **Analyst User:** `iffii@test.com` (for SOC analyst login)
   * **Service/Automation User:** `shuffle@test.com` (for Shuffle API integration)

![Click Add User](./images/20-thehive-add-user-btn.png)
![Create Analyst User](./images/21-thehive-create-analyst-user.png)
![Create SOAR Automation User](./images/22-thehive-create-soar-user.png)
![Users List in Iffii-SOC](./images/23-thehive-users-list.png)

3. Click the **eye icon** next to `SOAR` (`shuffle@test.com`), generate an **API Key**, and copy it.

![Open SOAR User Details](./images/24-thehive-soar-eye-icon.png)
![Generate and Copy TheHive API Key](./images/25-thehive-copy-api-key.png)

4. Back in Shuffle, drag **TheHive** onto the canvas, click `+` under **Authentication**, paste the API Key, enter `http://<THEHIVE_VM_IP>:9000`, and click **Submit**.

![Add TheHive Authentication in Shuffle](./images/26-shuffle-thehive-auth-btn.png)
![Submit TheHive Credentials](./images/27-shuffle-thehive-submit-auth.png)

5. Connect `Virustotal v3 1` to `TheHive 1`, change the action from `Get alert` to **Create alert**, switch to the **Advanced** body editor, and paste the JSON payload:
   ```json
   {
     "title": "Mimikatz Usage detected by rule $exec.rule_id",
     "description": "Sysmon rule $exec.rule_id triggered. Check the Wazuh dashboard for the full event details.",
     "type": "internal",
     "source": "wazuh",
     "sourceRef": "$exec.rule_id",
     "severity": 2,
     "tlp": 2,
     "pap": 2,
     "status": "New",
     "flag": false,
     "tags": ["T1003", "wazuh"]
   }
   ```

![Connect VirusTotal to TheHive](./images/28-connect-vt-to-thehive.png)
![Select Create Alert Action](./images/29-thehive-select-create-alert.png)
![Configure TheHive Alert JSON Payload](./images/30-thehive-advanced-json-body.png)

6. Save and execute the workflow to verify `TheHive 1` returns `"status": 201`.

![TheHive HTTP 201 Created](./images/31-thehive-status-201.png)

7. Set a login password for `iffii@test.com` in TheHive admin settings, sign in as `iffii@test.com`, and verify the `Mimikatz Usage detected by rule 100002` alert appears in the **Alerts** queue.

![Set Analyst Password](./images/32-thehive-set-analyst-password.png)
![Sign In as Analyst User](./images/33-thehive-analyst-login.png)
![Alert Created in TheHive Dashboard](./images/34-thehive-alert-dashboard.png)

---

## Step 6: Automated SOC Email Notification

1. Add the **Shuffle Email** node (`SOC-Emails`) connected in parallel from `Virustotal v3 1`.
2. Configure the recipient address, subject line, and structured triage body:
   * **Subject:** `[Wazuh Alert] $exec.title - Rule $exec.rule_id`
   * **Body:**
     ```text
     Hello SOC Team,

     A security alert was triggered by Wazuh and has been processed by Shuffle.

     ALERT DETAILS
     -------------
     Title:       $exec.title
     Rule ID:     $exec.rule_id
     Severity:    $exec.severity
     MITRE ID:    T1003 (Credential Dumping)

     FILE ANALYSIS
     -------------
     SHA256:      $exec.all_fields.full_log.win.eventdata.hashes

     CASE MANAGEMENT
     ---------------
     An alert has been created in TheHive for investigation.

     RECOMMENDED ACTIONS
     -------------------
     1. Review the alert in TheHive and confirm whether it is a true positive.
     2. Isolate the affected host if the file is confirmed malicious.
     3. Reset credentials for any accounts active on the host.
     4. Check the Wazuh dashboard for related events.

     This message was sent automatically by Shuffle.
     ```

![Configure Shuffle Email Node](./images/35-shuffle-email-node-config.png)

3. Trigger a final end-to-end test and verify receipt of the formatted alert email in your SOC inbox.

![SOC Alert Email Received](./images/36-soc-alert-email-received.png)
