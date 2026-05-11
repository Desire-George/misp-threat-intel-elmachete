# 🗃️ Threat Actor Profile: El Machete (APT-C-43)

## 👤 Executive Summary
* **Primary Aliases:** El Machete, APT-C-43
* **Motivation:** Cyber Espionage & Information Theft 
* **Target Demographics:** Latin America (specifically targeting military, government, judicial, and telecommunications sectors).
* **Primary Language:** Spanish (used heavily in phishing lures and social engineering).

## 🔬 Tactics, Techniques, and Procedures (TTPs)
Based on the intelligence gathered from MISP (CIRCL and ESET feeds), El Machete's operational playbook heavily relies on social engineering, evasion through masquerading, and resilient Command & Control (C2) infrastructure.

### 1. Initial Access (Spearphishing & Social Engineering)
El Machete gains initial access by tricking victims into downloading malicious archives (`.rar`, `.zip`) hosted on cheap or compromised web domains (e.g., `.esy.es`, `.16mb.com`). 
The lures are highly targeted, Spanish-language documents masquerading as official judicial notifications, military orders, or political decrees to create a false sense of urgency.

### 2. Execution & Evasion (Masquerading & Double Extensions)
To bypass user suspicion and basic email filters, the threat actor utilizes the **Double Extension** technique. They append `.scr` or `.exe` to files that appear to be PDFs or Word documents. 
* **Examples of Lures:** `Notificacion_Judicial_No_121523_2016.scr`

Additionally, once the payload is dropped, it masquerades as legitimate software processes to avoid detection by endpoint security solutions.
* **Examples of Masquerading:** `GoogleUpdate.exe`, `Chrome.exe`, `javaH.exe`

### 3. Persistence Mechanisms
To maintain a foothold on the compromised machine, the malware drops executables into hidden subdirectories within the user's `%AppData%` folder. This is a common evasion technique since `%AppData%` is a trusted location for many legitimate applications.
* **Identified Paths:** * `%AppData%\Desjr\jfxrt.exe`
  * `%AppData%\unijr\kfxw.exe`
  * `%AppData%\MicroDes\javaH.exe`

### 4. Command & Control (C2)
El Machete utilizes dynamic DNS (DDNS) providers and free hosting platforms. This allows the group to quickly rotate their infrastructure and evade static IP blocking.
* **DDNS / Free Hosting observed:** `ngrok.io`, `hostingerapp.com`, `ddns.net`, `gotdns.ch`, `zapto.org`, `mipropia.com`.

---

## 🗄️ Analyzed Indicators of Compromise (IOCs)

**Command & Control IP Addresses:**
* 185.224.137.63
* 156.67.222.88
* 158.69.9.209
* 142.44.236.215
* 199.79.63.188
* 109.61.164.33
* 176.9.3.184
* 213.239.232.149
* 69.64.43.33
* 181.50.98.50

**Malicious Hashes (Payloads):**
* SHA256: `433d0ca49bf2d80f3d61dcf97cd5af0ee52be83d5f8a070560cbf26ff840a676`
* SHA1: `71f69f04307c8f5675dcadeaa80b8c2b95691b01`
* SHA1: `442e6cc28d118cfaf1a5482e2000c7dc00d9a7b9`
* MD5: `de8b61ae73f510eba526684f85b7cacb`
* MD5: `6370323a5960f06b77a61487b75aabe3`

---

## 🛡️ Defensive Recommendations (Actionable Intelligence)
Based on this profile, organizations should implement the following mitigations to detect and prevent El Machete activity:

1. **Email Gateway Filtering:** Block or quarantine incoming emails containing `.scr`, `.exe`, or `.bat` extensions, even if they are compressed within `.rar` or `.zip` files.
2. **Endpoint Detection & Response (EDR):** Create custom detection rules for any unauthorized or unsigned executables launching from the `%AppData%` directory.
3. **DNS Sinkholing:** Block outbound resolution to known abused dynamic DNS providers if there is no legitimate business justification for their use.
4. **Security Awareness Training:** Train employees to inspect file extensions carefully, specifically warning against "Double Extensions".
