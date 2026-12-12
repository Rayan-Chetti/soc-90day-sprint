# HTB CDSA — Module 1: Incident Handling Notes
**Author:** Rayan Chetti  
**Target:** Junior SOC Analyst / Incident Responder (EMEA & Global)  
**Timezone:** GMT+1 (CET / Full EU Workday Overlap)  

---

## 1. Foundations & Threat Frameworks

### Event vs. Incident
* **Event:** Any observable occurrence in a system, network, or environment (e.g., a user logging in, a DNS request, firewall connection, or a system restart). Events can be completely normal, anomalous, or suspicious, but do not inherently imply damage.
* **Incident:** An event or sequence of events that results in a negative, adverse impact on the confidentiality, integrity, availability, or operations of an organization's systems or business critical functions.
* **SOC Impact:** Distinguishing between events and true incidents prevents alert fatigue, reduces false positives, and allows analysts to focus urgency on genuine threats.

---

### The Cyber Kill Chain (Lockheed Martin)
A linear, 7-stage attack lifecycle explaining how adversaries operate from initial reconnaissance through to completing their goals. Breaking the chain at early stages prevents lateral propagation and minimizes operational damage.

![Cyber Kill Chain](assets/cyber-kill-chain.jpg)

1. **Reconnaissance:** Gathering target intelligence (OSINT, port scanning, identifying vulnerable assets).
2. **Weaponization:** Coupling exploits with malicious payloads (weaponized documents, script packages, or custom binaries).
3. **Delivery:** Transmitting payload to target (phishing attachments, malicious links, USB, web drive-bys).
4. **Exploitation:** Triggering exploit code to breach known vulnerabilities on software or systems.
5. **Installation:** Establishing persistence on the host (backdoors, downloader scripts, registry Run keys).
6. **Command & Control (C2):** Establishing remote, encrypted callback channels to attacker-controlled infrastructure.
7. **Actions on Objectives:** Fulfilling the mission (data exfiltration, ransomware deployment, or system destruction).

* **Note:** The chain is not strictly linear in reality—attackers may pivot, skip, or repeat phases depending on the target defense.

---

### MITRE ATT&CK® Framework
A structured matrix mapping adversary behavior, where **Tactics** are the columns (the attacker's goals) and **Techniques & Sub-Techniques** are the cells (the specific methods used).

![MITRE ATT&CK Matrix](assets/mitre-attack-matrix.jpg)

* **Tactics (Columns):** The adversary's immediate operational goal (e.g., Initial Access `TA0001`, Execution `TA0002`, Persistence `TA0003`, Defense Evasion `TA0005`, Exfiltration `TA0010`).
* **Techniques (Cells):** How an attacker achieves a tactic (e.g., Phishing `T1566` under Initial Access).
* **Sub-Techniques:** Specific variants or technical methods (e.g., OS Credential Dumping: LSASS Memory `T1003.001`).
* **SOC Application:** Used to standardize incident documentation, aggregate EDR/XDR telemetry, and construct custom detection rules (KQL/Sigma/SPL) mapped directly to behaviors.

---

### The Pyramid of Pain (David Bianco)
A model ranking Indicators of Compromise (IOCs) based on how much operational pain and cost changing that indicator inflicts on an attacker.

![Pyramid of Pain](assets/pyramid-of-pain.jpg)

* **Hash Values (Trivial - Green):** MD5/SHA256 hashes. Changing a single bit creates a new hash instantly at zero cost to the attacker.
* **IP Addresses (Easy - Teal):** C2 IPs, proxy servers. Attackers trivially hop to new compromised IPs or VPN endpoints.
* **Domain Names (Simple - Yellow):** C2/phishing domains. Requires registering new domains or utilizing dynamic DNS.
* **Network & Host Artifacts (Annoying - Gold):** C2 user-agents, registry keys, custom URI paths, specific file paths. Requires modifying malware implants and configuration.
* **Tools (Challenging - Orange):** Specific attack software (Mimikatz, Cobalt Strike, customized downloaders). Attacker must develop, source, or re-code an entire utility.
* **TTPs (Tough! - Crimson):** Tactics, Techniques & Procedures (overall behavioral tradecraft). Forcing an adversary to change how they act requires complete re-training, tool re-architecture, and operational overhauls.

---

## 2. Preparation & Defensive Controls

* **Independent Out-of-Band (OOB) Infrastructure:** During an active breach, primary corporate domains, email, and ticketing systems may be compromised or monitored by the attacker. Responders must utilize an isolated documentation repository and out-of-band communication channels (e.g., signal, disconnected Slack instance, offline Wiki) to prevent the attacker from monitoring response operations.
* **Jump Bags & Prepared Tooling:** Pre-staged, fully licensed forensic workstations, live-response scripts, memory capture utilities, and pre-authorized emergency procurement budgets to eliminate procurement delays during a critical incident.
* **Golden Images & Baselines:** Known-clean operating system baselines to quickly determine what has been modified, perform forensic diffs, and accelerate clean restorations.
* **Break-Glass Privileged Accounts:** High-privilege emergency credentials kept disabled by default, enabled only during active incidents, monitored continuously, and subject to mandatory password resets after closure.
* **Defensive Controls Testing:** Hardening controls such as DMARC/SPF/DKIM, blocking execution from user-writable folders (`%AppData%`, `Downloads`), and PowerShell Constrained Language Mode must be piloted in **audit/monitoring mode** before full enforcement to avoid breaking critical business scripts, installers, and administrative tooling.

---

## 3. Detection, IOCs & TheHive Triage

* **Normalizing Time Zones & Context Checks:** Before establishing an attack sequence, normalize all alerts across disparate systems to a unified time zone (UTC) and verify target asset role/criticality.
* **Chronological Timeline Ordering:** Order events chronologically based on true occurrence timestamps rather than alert ingestion time to uncover the true patient zero and lateral progression path.
* **Atomic IOCs vs. Behavioral Evidence:** Atomic IOCs (IPs, hashes) are ephemeral and easily rotated by attackers. Pivot to behavioral telemetry—such as process parent-child relationships, unauthorized registry modifications, anomalous network sockets, and scheduled task creation—to establish durable detections.
* **TheHive Triage Workflow:** Never close an incident ticket immediately upon applying a perimeter IP block. A perimeter block only interrupts a single connection; responders must pivot to host/endpoint forensics (EDR, process execution, persistence mechanisms, memory, active sockets) to ensure no footholds or backdoors remain.

---

## 4. Containment, Eradication, Recovery & Reporting

* **Coordinated Containment (Short-Term vs. Long-Term):** 
  * **Short-Term:** Isolate infected hosts on restricted VLANs, disable compromised user accounts, or sinkhole C2 DNS. Execute containment simultaneously across the entire identified scope to prevent the attacker from noticing partial containment and pivoting to uncontained systems.
  * **Long-Term:** Permanent network rules, system patching, credential revocation, and baseline hardening.
* **Eradication:** Completely eliminate root causes and persistent access—wiping and rebuilding compromised endpoints from known-clean golden images, removing scheduled tasks, rotating all AD/identity secrets, and patching exploitable vulnerabilities.
* **Recovery Verification & Heightened Monitoring:** Return verified assets to production in phased stages, validating business functionality and data integrity while placing restored hosts under intensive monitoring for anomalous logons, unexpected process spawning, or unexpected registry modifications.
* **Post-Incident Activity & Lessons Learned:** Conduct a multi-stakeholder Post-Incident Review within days of closure to perform root-cause analysis, update incident playbooks, refine detection rules, and generate a formalized Incident Report for management, compliance, and legal counsel.
