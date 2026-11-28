# Kibana Event Logs Investigation Report (`event-logs`)

**Investigator:** Avinash J | RedTeam – Velachery, Chennai  
**Index:** `event-logs` | **Dataset Window:** May 14, 2019

---

## Overview
This report documents the step-by-step investigation of Windows/Sysmon network activity in Kibana **Discover** (`event-logs` index, timestamped around **May 14, 2019**) to identify multi-port destination activity, count distinct SMB file-sharing targets, and resolve the IP address associated with `DEV_SERVER`.

---

## Quick Answer Summary

| Question | Answer | Key Evidence in Kibana |
| :--- | :--- | :--- |
| **1. Machine listening on two different ports** | **`10.59.4.11`** | Appears with `EventData.DestinationPort` on **`445`** (`microsoft-ds`) and **`389`** (`ldap`) |
| **2. Distinct file-sharing servers connected by the host** | **`7`** | Unique `EventData.DestinationIp` values on port **`445`** from `10.59.4.20` (`10.59.4.11`, `10.59.4.12`, `10.59.4.21`–`10.59.4.25`) |
| **3. IP address of hostname `DEV_SERVER`** | **`10.59.4.12`** | `EventData.DestinationHostname: DEV_SERVER` paired with `EventData.DestinationIp: 10.59.4.12` on port **`445`** |

---

## Step-by-Step Investigation

### Step 1: Identify the IP Address Appearing on Two Different Ports
1. Open Kibana **Discover** on the `event-logs` index pattern.
2. Clear any incomplete filter chips under **Filters** and leave the **KQL** search bar as `*`.
3. Set the time range to `May 14, 2019 @ 12:00:00.000` to `May 15, 2019 @ 17:30:00.000` and click **Refresh**.
4. Inspect `EventData.DestinationIp` alongside `EventData.DestinationPort`:
   * **`10.59.4.11`** appears on **two different destination ports**: port **`445`** (`microsoft-ds`) at `22:47:38.000` and port **`389`** (`ldap`) at `22:47:26.000`.
   * All other destination IPs (`10.59.4.12`, `10.59.4.21`–`10.59.4.25`) appear only on port **`445`**.

* **Result:** **`10.59.4.11`**

![Multi-Port Activity on 10.59.4.11](Screenshot%202026-11-28%20152732.png)

---

### Step 2: Count Distinct File-Sharing Servers Connected by the Host
1. Filter for SMB file-sharing traffic on port `445` in the **KQL** search bar:
   ```kql
   EventData.DestinationPort: 445
