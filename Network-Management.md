Here’s a **clean, GitHub-ready Tech Journal entry** you can paste directly into a **GitHub Wiki page or Markdown file**. It’s **detailed**, but still **notes-style**, and clearly meets **Deliverable 5**.

---

# SYS265 – Tech Journal

## Deliverable 5: SNMP Notes

### Overview

This week focused on configuring and testing SNMP in a mixed Windows and Linux environment. The lab demonstrated how SNMP operates at the network level, how insecure community strings are, and how SNMP traffic can be monitored and intercepted. Configuration involved firewall rules, service installation, access restrictions, and packet capture.

---

## SNMP Architecture Notes

* SNMP uses a **manager / agent model**

  * **Manager:** nmon01
  * **Agents:** ad01, web01
* Communication occurs primarily over **UDP port 161**
* SNMP queries return structured data organized by **Object Identifiers (OIDs)**
* SNMPv2c relies on **community strings** for authentication
* Community strings are sent in **clear text**

---

## SNMP Configuration Summary

### Linux Systems (nmon01 / web01)

* Installed:

  * `net-snmp`
  * `net-snmp-utils`
* SNMP daemon:

  * `snmpd`
* Config file:

  * `/etc/snmp/snmpd.conf`
* Example configuration:

  ```conf
  rocommunity SYS265 10.0.5.11
  ```
* Firewall:

  ```bash
  firewall-cmd --add-service=snmp --permanent
  firewall-cmd --reload
  ```

### Windows Server (ad01)

* Installed **SNMP Service** and **SNMP WMI Provider**
* Configured SNMP Security:

  * Community string: `SYS265`
  * Permission: Read-Only
  * Accepted packets only from `nmon01`
* Restarted SNMP service after changes

---

## SNMP Querying

* Full SNMP tree query:

  ```bash
  snmpwalk -v2c -c SYS265 ad01
  ```
* System-only query:

  ```bash
  snmpwalk -v2c -c SYS265 ad01 system
  ```
* Large amount of data returned (~11,800 lines), showing how much system information SNMP exposes by default

---

## Packet Capture and Security Implications

* Used `tcpdump` on web01:

  ```bash
  tcpdump -i eth0 port 161 -c 10 -A
  ```
* Captured SNMP packets while querying from nmon01
* Community string `SYS265` was visible in clear text
* Demonstrated that:

  * SNMPv2c provides **no encryption**
  * Anyone with network access can intercept SNMP credentials
  * SNMP should be tightly restricted or replaced with SNMPv3

---

## Topics I Was Unfamiliar With (Research Notes)

### 1. SNMP OIDs and MIB Structure

**What I learned:**

* SNMP data is organized hierarchically using OIDs
* OIDs map to values defined in **Management Information Bases (MIBs)**
* Each subtree corresponds to hardware, OS, interfaces, or processes

**Why it matters:**

* Understanding OIDs helps filter queries and limit exposure
* Full tree walks expose far more data than necessary

---

### 2. SNMPv2c vs SNMPv3

**What I learned:**

* SNMPv2c:

  * Uses plaintext community strings
  * No encryption or integrity protection
* SNMPv3:

  * Supports authentication and encryption
  * Uses user-based security instead of shared strings

**Why it matters:**

* SNMPv2c is insecure by design
* SNMPv3 is preferred in production environments

---

### 3. Firewall and Host-Based SNMP Restrictions

**What I learned:**

* SNMP should never be globally accessible
* Restricting allowed hosts in `snmpd.conf` and Windows SNMP properties significantly reduces risk
* Firewalls alone are not sufficient if SNMP accepts packets from any source

**Why it matters:**

* Defense-in-depth is critical for monitoring services
* Misconfigured SNMP is a common enumeration vector

---

## Key Takeaways

* SNMP exposes extensive system information
* SNMPv2c is inherently insecure
* Community strings must be protected and restricted
* Packet captures clearly demonstrate SNMP weaknesses
* Proper firewall rules and host restrictions are mandatory

---

## Administrative Note

If this GitHub repository or wiki is private, the instructor’s GitHub account has been added as a collaborator to ensure access to this journal entry.

---

If you want, I can:

* Tighten this further to **match an exact rubric**
* Add **command output blocks**
* Convert this to **GitHub Wiki formatting**
* Write a **one-paragraph submission explanation**

Just tell me.
