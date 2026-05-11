# 🕵️‍♂️ Threat Intelligence Investigation: El Machete via MISP

## 📝 Project Overview
The objective of this project is to deploy a functional Threat Intelligence platform using **MISP (Malware Information Sharing Platform)** to aggregate real-world intelligence feeds. Using this infrastructure, I conducted a targeted threat intelligence investigation into the Advanced Persistent Threat (APT) group **El Machete** to detect Indicators of Compromise (IOCs) and advise on organizational defense strategies.

---

## ⚙️ Phase 1: MISP Infrastructure Setup & Feed Ingestion

### 1. Environment Preparation & Deployment
To ensure MISP could run correctly, I first needed to free up the required network ports and initialize the Docker container.
* **Port Availability Check:** Ran `sudo ss -tulpn | grep :80` to identify conflicting services.
* **Service Termination:** Stopped the conflicting Nginx service using `sudo systemctl stop nginx`.
* **MISP Initialization:** Deployed the MISP environment using `sudo docker compose up -d`.

<img width="799" height="404" alt="image" src="https://github.com/user-attachments/assets/69e6f9ff-dc9e-495e-96e0-612d4bb987b1" />
<img width="799" height="406" alt="image" src="https://github.com/user-attachments/assets/86b875a0-9370-4412-a707-08bbadb0ca1a" />

### 2. Enabling Default Intelligence Feeds
After logging into the MISP web interface, my next step was to populate the database with global threat data.
* Navigated to **Sync Actions > Feeds**.
* Selected the necessary OSINT feeds, enabled caching, and executed the fetch process to load all current events from the selected feeds into my local instance.

<img width="834" height="436" alt="image" src="https://github.com/user-attachments/assets/91babbf2-a7ca-4d75-b301-6a47fa06ed3c" />
<img width="839" height="438" alt="image" src="https://github.com/user-attachments/assets/ace891e1-c92a-4c1b-aa1f-57e183cb978a" />

### 3. Custom Feed Creation (FireHOL Blocklist)
To enhance the platform's detection capabilities, I integrated a custom feed containing known malicious IPs.
* Created a custom feed using the **FireHOL blocklist**.
* Created and attached a specific **Tag** to easily categorize and filter events originating from this feed.
* Clicked on the Event ID and copied the generated **UUID**.

<img width="780" height="409" alt="image" src="https://github.com/user-attachments/assets/eb4c5417-73b0-4cf2-9f10-00faa64c41aa" />
<img width="805" height="424" alt="image" src="https://github.com/user-attachments/assets/b7185184-ed55-442c-9415-b0d67cceb7e0" />
<img width="804" height="88" alt="image" src="https://github.com/user-attachments/assets/e1b8282c-d51a-4b7c-af8f-38c197770a1f" />
<img width="822" height="148" alt="image" src="https://github.com/user-attachments/assets/92c77f17-ce30-4329-af86-0cb66ac34801" />

### 4. Attribute Extraction
To verify the ingestion of the custom feed, I utilized the **Search Attributes** function under Event Actions. By pasting the copied UUID, I successfully retrieved a structured list of attributes, confirming the ingestion of malicious IP addresses and domains.

<img width="975" height="515" alt="image" src="https://github.com/user-attachments/assets/c0f62d07-7dac-46f7-8bc6-7da03011c19a" />

---

## 🔍 Phase 2: Threat Actor Investigation (Gathering IOCs)

With the MISP infrastructure fully operational, the second phase focused on extracting actionable intelligence related to the **El Machete** threat actor.

### 1. Querying the Threat Database
* Navigated to **Event Actions > List Events**.
* Utilized the keyword `machete` to filter the database for historical and active campaigns.
* Identified highly correlated events originating from **CIRCL** and **ESET** intelligence feeds (Specifically Event IDs: `1552`, `210`, and `1107`).
* Copied the UUIDs for these specific events and utilized the Search Attributes feature to extract raw IOCs.

<img width="747" height="391" alt="image" src="https://github.com/user-attachments/assets/7c6af2bc-79cd-437b-9fa9-42ba95d4e565" />

### 2. Extracted Indicators of Compromise (IOCs)

#### 🌐 Network Infrastructure (C2 & Delivery)
**IP Addresses (ip-dst):**
`185.224.137.63`, `156.67.222.88`, `158.69.9.209`, `142.44.236.215`, `199.79.63.188`, `109.61.164.33`, `176.9.3.184`, `213.239.232.149`, `69.64.43.33`, `181.50.98.50`

**Hostnames & Domains:**
The threat actor heavily utilizes dynamic DNS and free hosting providers to mask their Command & Control (C2) infrastructure.
* `u929489355.hostingerapp.com`
* `6e24a5fb.ngrok.io`
* `lawyersofficial.mipropia.com`
* `tokeiss.ddns.net`
* `tobabean.expert`

#### 📁 Payloads & Malicious Files
The actor utilizes social engineering with Spanish-language lures, often masquerading as military or government documents using double-extensions (e.g., `.docx.scr`).
* `Aniversario_de_cascos_azules_ecuatorianos.docx.scr`
* `Padrino_Lopez_Hay_un_golpe_de_Estado_en_desarrollo.scr`
* `GoogleUpdate.exe` (Masquerading as legitimate software)
* `chrome.sfx.exe`

#### 🔗 Delivery URLs
Payloads are frequently delivered via `.zip` or `.rar` archives hosted on compromised or cheap domains.
* `http://carolinaz25.esy[.]es/DECRETO_No_18_Duelo_Virgilio_Godoy_.rar`
* `http://cristianoo.esy[.]es/ROSARIO_EN_MULTINOTICIAS_13_ABRIL_2016.zip`

#### 🖥️ Host-Based Persistence Indicators
* `%AppData%\Desjr\jfxrt.exe`
* `%AppData%\unijr\kfxw.exe`
* `%AppData%\MicroDes\javaH.exe`

---

## 📊 Analyst Conclusion
Based on the IOCs gathered, El Machete operates a highly targeted Command and Control (C2) and phishing infrastructure. The IP addresses indicate active communication between compromised systems and the C2 servers. The identified URLs, Hostnames, Filenames, and Domains are actively used to facilitate spearphishing attacks. 

Once the socially engineered payload (often a `.scr` file inside a `.rar` archive) is delivered and installed, it establishes persistence in the `%AppData%` directory and begins beaconing to the C2 server for data exfiltration.
