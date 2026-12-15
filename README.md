# HTB – Penetration Testing Notes / Poznámky

Osobné poznámky a cheat-sheet k enumerácii, footprintingu a základnej exploitácii
(HTB Academy + HTB labs). Príkazy sú v angličtine, komentáre a mnemotechniky ponechané
v slovenčine. Placeholdery: `<ip>`, `<target>`, `<url>`, `<user>`, `<pass>`.

> ⚠️ Len pre legálne testovanie (vlastné stroje, HTB, laby, systémy s povolením).

## 📑 Obsah

| # | Sekcia | Čo tam nájdeš |
|---|--------|---------------|
| 00 | [Metodológia](#-metodológia--workflow) | postup, aktívny vs. pasívny recon |
| 01 | [Host discovery & scanning](./01-host-discovery-and-scanning.md) | `nmap`, `netcat`, `masscan`, firewall evasion |
| 02 | [Web reconnaissance](./02-web-reconnaissance.md) | vhosts, crawling, fingerprinting, SSL/crt.sh, Google dorks, Wayback |
| 03 | [DNS enumeration](./03-dns-enumeration.md) | `dig`, zone transfer, subdomain brute-force |
| 04 | [Network services](./04-network-services.md) | FTP, SMB, NFS, SMTP, IMAP/POP3, SNMP, DB, IPMI, SSH, WinRM |
| 05 | [Exploitation & privesc](./05-exploitation-and-privesc.md) | reverse shelly, file transfer, searchsploit/msf, privesc |
| 06 | [File transfers](./06-file-transfers.md) | **Windows** (PowerShell, LOLBAS, SMB, FTP, base64, WebDAV) + **Linux** (wget/curl, /dev/tcp, scp, web servery) |
| 99 | [Resources](./99-resources.md) | cheat-sheety, frameworky, OSINT, wordlisty |

---

## 🧭 Metodológia / Workflow

Typický postup pri boxe:

1. **Scope / host discovery** – zisti živé hosty (`nmap -sn`).
2. **Port scan** – rýchly scan všetkých portov, potom hĺbkový `-sC -sV` na nájdené porty.
3. **Service enumeration** – pre každý otvorený port pozri [Network services](./04-network-services.md).
4. **Web** – ak je 80/443/iný HTTP: [Web reconnaissance](./02-web-reconnaissance.md).
5. **Exploitation** – `searchsploit`, zneužitie misconfigu, získanie shellu.
6. **Privilege escalation** – [privesc](./05-exploitation-and-privesc.md).
7. **Prenos nástrojov / lootu** – [file transfers](./06-file-transfers.md) (linpeas, nc, exfil).

**HTB tip:** veľa boxov používa vlastné domény (`*.htb`). Vždy pridaj do `/etc/hosts`:

```bash
echo "<ip> inlanefreight.htb" | sudo tee -a /etc/hosts
# viac vhostov na jednej IP:
echo "<ip> inlanefreight.htb web1337.inlanefreight.htb dev.web1337.inlanefreight.htb" | sudo tee -a /etc/hosts
```

### Aktívny recon (priamy kontakt s cieľom → vyššia šanca na detekciu)

| Technika | Príklad | Nástroje | Detekcia |
|----------|---------|----------|----------|
| Port Scanning | scan portov 80/443 | Nmap, Masscan, Unicornscan | Vysoká |
| Vulnerability Scanning | hľadanie SQLi/XSS/outdated SW | Nessus, OpenVAS, Nikto | Vysoká |
| Network Mapping | mapovanie topológie | Traceroute, Nmap | Stredná–vysoká |
| Banner Grabbing | čítanie HTTP/service bannerov | Netcat, curl | Nízka |
| OS Fingerprinting | detekcia OS (`-O`) | Nmap, Xprobe2 | Nízka |
| Service Enumeration | verzie služieb (`-sV`) | Nmap | Nízka |
| Web Spidering | crawling stránky | Burp/ZAP Spider, Scrapy | Nízka–stredná |

### Pasívny recon (bez priameho kontaktu → ťažko detekovateľné)

| Technika | Príklad | Nástroje | Detekcia |
|----------|---------|----------|----------|
| Search Engine Queries | `"<firma>" employees` | Google, DuckDuckGo, Shodan | Veľmi nízka |
| WHOIS Lookups | registrátor, kontakty, NS | `whois`, online WHOIS | Veľmi nízka |
| DNS | subdomény, mail servery | dig, nslookup, host, dnsenum, fierce, dnsrecon | Veľmi nízka |
| Web Archive | historické verzie stránky | Wayback Machine | Veľmi nízka |
| Social Media | role, zamestnanci (phishing) | LinkedIn, Twitter, OSINT | Veľmi nízka |
| Code Repositories | leaknuté creds/kľúče | GitHub, GitLab | Veľmi nízka |
