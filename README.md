┌──────────────────────────────────────────────┐
│              MY SECURITY ARSENAL │ H3X@
└──────────────────────────────────────────────┘

# 🛡️ OSINT Email & Network Arsenal

## Email & Phone OSINT

### 1. [Epieos](https://epieos.com/?r=1)
- Reverse email & phone lookup  
- Maps digital footprint across platforms  
- Links emails to social accounts and profiles  

### 2. [MXToolbox](https://mxtoolbox.com/Public/Tools/EmailHeaders.aspx?huid=72dd08de-9f07-40b6-a938-d352c8f2e43c) - Email Header Analysis
- Analyze email headers  
- Trace email routes and origin  
- Detect spoofing, DKIM, SPF issues  

### 3. [Hunter.io](https://hunter.io) - Email Discovery
- Find professional email addresses  
- Domain-based email search  
- Email verification  

### 4. [Have I Been Pwned](https://haveibeenpwned.com) - Breach Check
- Check if email appears in breaches  
- Identify compromised data exposure  

### 5. [Holehe](https://github.com/megadose/holehe) - Email OSINT
- Check where an email is registered  
- Identify linked services/accounts  

---

## Network & Infrastructure Recon

### 6. [BGP Toolkit](https://bgp.he.net/AS39351#_prefixes) - ASN Intelligence
- Analyze Autonomous Systems (ASN)  
- View IP prefixes and ownership  
- Infrastructure and network mapping  

### 7. [theHarvester](https://github.com/laramies/theHarvester) - Recon Tool
- Gather emails, subdomains, hosts  
- Passive reconnaissance  

### 8. [Amass](https://github.com/owasp-amass/amass) - Network Mapping
- Advanced subdomain enumeration  
- Attack surface mapping  

### 9. [Shodan](https://www.shodan.io) - Device Search Engine
- Discover exposed devices/services  
- Identify open ports and vulnerabilities  

---

## Username & Social OSINT

### 10. [Sherlock](https://github.com/sherlock-project/sherlock) - Username OSINT
- Find usernames across platforms  
- Social media footprint tracking  

### 11. [WhatsMyName](https://whatsmyname.app) - Username Enumeration
- Check username availability across sites  

---

## Analysis & Automation Tools

### 12. [Maltego](https://www.maltego.com) - Link Analysis
- Visual link analysis  
- Entity relationship mapping  

### 13. [SpiderFoot](https://www.spiderfoot.net) - Automation OSINT
- Automated OSINT collection  
- Correlates multiple data sources  

### 14. [Recon-ng](https://github.com/lanmaster53/recon-ng) - OSINT Framework
- Modular reconnaissance framework  
- Data gathering and reporting  

---

## Metadata & Geolocation

### 15. [ExifTool](https://exiftool.org) - Metadata Analysis
- Extract image/file metadata  
- Reveal hidden information  

### 16. [Google Earth](https://earth.google.com) - Geolocation
- Location analysis and mapping  

### 17. [SunCalc](https://suncalc.org) - Shadow Analysis
- Analyze sun position  
- Estimate time/location from images  

---

## Example Workflow

```text
Email → Epieos / Holehe / Have I Been Pwned
        ↓
Social → Sherlock / WhatsMyName
        ↓
Headers → MXToolbox
        ↓
Domain → theHarvester / Amass
        ↓
Infra → BGP HE / Shodan
        ↓
Analysis → Maltego / SpiderFoot

──────────────────────────────────────────────

# 🔓 Privilege Escalation Arsenal (Linux)

## Enumeration Tools

### 1. [LinPEAS](https://github.com/carlospolop/privilege-escalation-awesome-scripts-suite/tree/master/linPEAS)
- Automated privilege escalation enumeration  
- Highlights misconfigurations, SUID files, cron jobs, credentials  
- Color-coded output for easy analysis  

### 2. [LinEnum](https://github.com/rebootuser/LinEnum)
- Scripted local enumeration  
- Identifies common privilege escalation vectors  
- Lightweight and widely used  

### 3. [Linux Smart Enumeration (LSE)](https://github.com/diego-treitos/linux-smart-enumeration)
- Gradual enumeration levels (fast → detailed)  
- Cleaner and more structured output  
- Good balance between speed and depth  

### 4. [Linux Priv Checker](https://github.com/linted/linuxprivchecker)
- Python-based enumeration tool  
- Identifies weak permissions and misconfigurations  
- Useful for older systems and quick checks  

---

## Exploit Suggestion Tools

### 5. [Linux Exploit Suggester (LES)](https://github.com/mzet-/linux-exploit-suggester)
- Suggests kernel exploits based on system info  
- Matches kernel version to known vulnerabilities  
- Useful for identifying potential privilege escalation paths  

---

## Manual Checks (Important)

### 🔍 Key Areas to Always Inspect:
- SUID/SGID files  
- Cron jobs and scheduled tasks  
- Writable files and directories  
- Environment variables (PATH abuse)  
- Running services and processes  
- Credentials in config files  
- Kernel version and known exploits  

---

## Example Workflow

```text
Initial Access
     ↓
Run LinPEAS / LinEnum / LSE
     ↓
Identify misconfigurations (SUID, cron, permissions)
     ↓
Check kernel → Linux Exploit Suggester
     ↓
Validate exploit / misconfig
     ↓
Privilege Escalation (root)

──────────────────────────────────────────────

# 🌐 Web Application Testing Arsenal

## Recon & Discovery

### 1. [Sublist3r](https://github.com/aboul3la/Sublist3r)
- Subdomain enumeration  
- Uses multiple search engines  

### 2. [Amass](https://github.com/owasp-amass/amass)
- Advanced asset discovery  
- Maps attack surface  

### 3. [Dirsearch](https://github.com/maurosoria/dirsearch)
- Directory & file brute-forcing  
- Finds hidden endpoints  

### 4. [Gobuster](https://github.com/OJ/gobuster)
- Fast directory and DNS brute-force  
- Useful for discovering hidden resources  

---

## Scanning & Analysis

### 5. [Nmap](https://nmap.org)
- Network and port scanning  
- Service and version detection  

### 6. [WhatWeb](https://github.com/urbanadventurer/WhatWeb)
- Identifies technologies used by web apps  
- Detects CMS, frameworks, servers  

### 7. [Wappalyzer](https://www.wappalyzer.com/)
- Browser-based tech detection  
- Quick stack identification  

---

## Interception & Testing

### 8. [Burp Suite](https://portswigger.net/burp)
- Intercept and modify HTTP requests  
- Manual testing and vulnerability discovery  

### 9. [OWASP ZAP](https://www.zaproxy.org/)
- Automated web vulnerability scanner  
- Proxy + fuzzing capabilities  

---

## Vulnerability Testing

### 10. [SQLMap](https://github.com/sqlmapproject/sqlmap)
- Automated SQL injection testing  
- Database extraction  

### 11. [XSStrike](https://github.com/s0md3v/XSStrike)
- Advanced XSS detection  
- Payload generation  

### 12. [Nikto](https://github.com/sullo/nikto)
- Web server vulnerability scanner  
- Detects outdated software and misconfigs  

---

## Authentication & Brute Force

### 13. [Hydra](https://github.com/vanhauser-thc/thc-hydra)
- Password brute-forcing tool  
- Supports multiple protocols  

---

## Example Workflow

```text
Target → Subdomain Enum (Amass/Sublist3r)
        ↓
     Directory Discovery (Dirsearch/Gobuster)
        ↓
     Scan Services (Nmap)
        ↓
     Identify Stack (WhatWeb/Wappalyzer)
        ↓
     Intercept (Burp Suite)
        ↓
     Test Vulns (SQLi, XSS, Auth)
        ↓
     Exploit → Gain Access