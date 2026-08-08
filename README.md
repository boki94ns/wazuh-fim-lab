# Wazuh File Integrity Monitoring (FIM) Lab – Windows Endpoint

## Overview

This project demonstrates how I configured and tested **File Integrity Monitoring (FIM)** on a Windows 11 endpoint using Wazuh.

The objective was to monitor a dedicated directory in real time and verify that Wazuh can detect three common file-system events:

- File creation
- File modification
- File deletion

All actions were intentionally performed in a controlled home lab. The purpose of the exercise was to practice endpoint monitoring, Wazuh alert analysis, and SOC-style interpretation of FIM events.

## Lab Environment

- **Endpoint:** Windows 11
- **Wazuh agent:** `Bojan94ns`
- **Agent ID:** `005`
- **Agent IP:** `192.168.1.82`
- **Wazuh manager:** Kali Linux
- **Monitored directory:** `C:\SOC_LAB`
- **Monitoring mode:** Real-time

## FIM Configuration

The following directory was added inside the existing `<syscheck>` section of the Windows Wazuh agent configuration:

```xml
<directories check_all="yes" realtime="yes">C:\SOC_LAB</directories>
```

After saving the configuration, I restarted the Wazuh service so the agent would reload the FIM settings:

```powershell
Restart-Service WazuhSvc
```

---

## Step 1 – Creating the monitored directory

![SOC_LAB monitored directory](<Slika 1(3).png>)

I created a dedicated test directory:

```text
C:\SOC_LAB
```

This directory was used as the monitored location for the FIM lab.

---

## Step 2 – Creating the test file

![Test file created](<Slika 2(3).png>)

Inside the monitored directory, I created the following test file:

```text
C:\SOC_LAB\test fim.txt
```

This action was used to verify whether Wazuh could detect a new file being added to the monitored directory.

---

## Step 3 – Adding content to the file

![Test file content](<Slika 3(3).png>)

I added the following text to the file and saved it:

```text
CyberSecurity
```

This produced a modification event after the initial file creation event.

---

# Detection Results

## File Creation – Rule 554

![File creation event](<Slika 4(3).png>)

Wazuh detected the creation of `test fim.txt` in real time.

**Key alert information:**

- **Path:** `C:\SOC_LAB\test fim.txt`
- **Action:** `added`
- **Rule description:** `File added to the system.`
- **Rule ID:** `554`
- **Rule level:** `5`

### Expanded creation event

![Expanded file creation event](<Slika 5(2).png>)

The expanded event shows the endpoint and detection context:

- **Agent ID:** `005`
- **Agent IP:** `192.168.1.82`
- **Agent name:** `Bojan94ns`
- **Decoder:** `syscheck_new_entry`
- **Location:** `syscheck`
- **Manager:** `kali`
- **FIM event:** `added`
- **Mode:** `realtime`

![Creation event metadata](<Slika 6(2).png>)

Wazuh also recorded useful file metadata, including:

- MD5 hash
- SHA-1 hash
- SHA-256 hash
- File modification time
- File path
- Windows user/SID information
- File permissions

The creation event was generated when the file first appeared in the monitored directory. A separate modification alert was generated after content was written to the file.

---

## File Modification – Rule 550

![File modification event](<Slika 7(2).png>)

After editing and saving the file, Wazuh detected a modification.

**Key alert information:**

- **Path:** `C:\SOC_LAB\test fim.txt`
- **Action:** `modified`
- **Rule description:** `Integrity checksum changed.`
- **Rule ID:** `550`
- **Rule level:** `7`

### Expanded modification event

![Expanded file modification event](<Slika 8(1).png>)

The expanded event contains additional investigation context:

- **Decoder:** `syscheck_integrity_changed`
- **FIM event:** `modified`
- **Monitoring mode:** `realtime`
- **Changed attribute:** `mtime`
- **MITRE ATT&CK ID:** `T1565.001`
- **MITRE tactic:** `Impact`
- **MITRE technique:** `Stored Data Manipulation`

The MITRE ATT&CK mapping provides security context for the detected behavior. It does **not** automatically mean that the activity was malicious. In this lab, the modification was expected and manually performed.

![Modification metadata and hashes](<Slika 9(1).png>)

The event also contains useful forensic and triage information:

- Modification time before and after the change
- File size after modification
- MD5, SHA-1, and SHA-256 hashes
- Windows SID
- Username
- File permissions

These fields help a SOC analyst determine what changed and compare the current file state against the previously observed baseline.

---

## File Deletion – Rule 553

![File deletion event](<Slika 10.png>)

Finally, I deleted `test fim.txt` from the monitored directory. Wazuh detected the deletion in real time.

**Key alert information:**

- **Path:** `C:\SOC_LAB\test fim.txt`
- **Action:** `deleted`
- **Rule description:** `File deleted.`
- **Rule ID:** `553`
- **Rule level:** `7`

### Expanded deletion event

![Expanded file deletion event](<Slika 11.png>)

The detailed deletion event shows:

- **Decoder:** `syscheck_deleted`
- **FIM event:** `deleted`
- **Rule ID:** `553`
- **Rule level:** `7`
- **Monitoring mode:** `realtime`
- Previous file hashes and metadata
- Endpoint user information
- MITRE ATT&CK context related to file deletion and data destruction

The deletion was intentionally performed as part of the lab and was therefore benign.

---

# SOC Analysis

This lab demonstrates the following FIM monitoring workflow:

```text
Windows endpoint
      ↓
Monitored directory (C:\SOC_LAB)
      ↓
File created / modified / deleted
      ↓
Wazuh Agent (Syscheck / FIM)
      ↓
Wazuh Manager
      ↓
Alert + metadata + hashes + user context
      ↓
SOC analyst investigation
```

From a SOC analyst perspective, a FIM alert should not automatically be classified as malicious. The analyst should investigate the surrounding context and answer questions such as:

- Was the file change expected?
- Which endpoint generated the event?
- Which user was associated with the file?
- Which file or directory was affected?
- Was the file created, modified, or deleted?
- Did its hash or size change?
- Is the monitored path security-sensitive?
- Does the activity match an approved change or normal user behavior?
- Are there related process, network, authentication, or EDR events?

In this lab, all three alerts were expected because I intentionally performed each action as part of the test.

---

## Results

| Action | Wazuh Rule ID | Rule Level | Result |
|---|---:|---:|---|
| File created | 554 | 5 | Detected |
| File modified | 550 | 7 | Detected |
| File deleted | 553 | 7 | Detected |

---

## Key Takeaways

- Wazuh FIM can monitor a Windows directory in real time.
- File creation, modification, and deletion generate different Syscheck/FIM events.
- Wazuh provides investigation data such as file hashes, paths, timestamps, user/SID information, permissions, and rule metadata.
- A higher rule level does not automatically mean an event is malicious.
- MITRE ATT&CK mappings provide useful context, but the analyst still needs endpoint and business context before making a final verdict.
- FIM is useful for detecting unexpected changes to sensitive files and directories and can support broader endpoint detection and incident-response workflows.

---

## Skills Practiced

- Wazuh agent configuration
- File Integrity Monitoring (FIM)
- Windows endpoint monitoring
- Real-time Syscheck events
- Alert triage
- File hash and metadata analysis
- MITRE ATT&CK interpretation
- SOC investigation workflow
