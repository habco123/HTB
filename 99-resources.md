# 99 – Resources

[⬅️ Späť na README](./README.md)

## Cheat-sheety

- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) – reverse shelly, privesc, injekcie
- [GTFOBins](https://gtfobins.github.io/) – Linux binárky na privesc / bypass
- [LOLBAS](https://lolbas-project.github.io/) – to isté pre Windows
- [HackTricks](https://book.hacktricks.xyz/) – kompletná metodológia
- [HTB cheat sheets](https://www.hackthebox.com/resources/cheat-sheets)

## OSINT / Recon frameworky

- [FinalRecon](https://github.com/thewhiteh4t/FinalRecon)
- [recon-ng](https://github.com/lanmaster53/recon-ng)
- [theHarvester](https://github.com/laramies/theHarvester)
- [SpiderFoot](https://github.com/smicallef/spiderfoot)
- [OSINT Framework](https://osintframework.com/)

## Wordlisty (SecLists)

> Na Kali býva SecLists na `/usr/share/seclists/` **aj** `/usr/share/wordlists/seclists/`.
> Ak príkaz hlási „does not exist", over cestu:
> ```bash
> find / -iname "directory-list-2.3-medium*" 2>/dev/null
> ```

| Účel | Cesta |
|------|-------|
| Subdomény / vhosty | `Discovery/DNS/subdomains-top1million-110000.txt` |
| Adresáre (malý) | `Discovery/Web-Content/directory-list-2.3-small.txt` |
| Adresáre (stredný) | `Discovery/Web-Content/directory-list-2.3-medium.txt` |
| Raft adresáre | `Discovery/Web-Content/raft-medium-directories.txt` |
| Default dirb | `/usr/share/wordlists/dirb/common.txt` |
| Používatelia | `Usernames/top-usernames-shortlist.txt` |
| Heslá (rockyou) | `/usr/share/wordlists/rockyou.txt` (`.gz` → `gunzip`) |

## SMTP / return kódy

- <https://serversmtp.com/smtp-error/>

## Google Hacking DB

- <https://www.exploit-db.com/google-hacking-database>

## Inštalácia Python nástrojov na Kali (PEP 668)

Kali blokuje systémové `pip install` (`externally-managed-environment`). Možnosti:

```bash
sudo apt install python3-<balik>         # 1) ak je v apt (najčistejšie)
pipx install <nastroj>                   # 2) CLI nástroj v izolovanom venv
python3 -m venv venv && source venv/bin/activate && pip install <balik>   # 3) venv
pip install --break-system-packages <balik>   # 4) override (len throwaway VM)
```
