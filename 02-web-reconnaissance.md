# 02 – Web Reconnaissance

[⬅️ Späť na README](./README.md)

## Rýchly štart na HTTP službe

```bash
curl -I http://<target>:<port>/          # hlavičky (Server:, X-Powered-By:, redirecty)
curl -s http://<target>:<port>/ | head   # obsah indexu (pozri aj HTML komentáre!)
whatweb http://<target>:<port>           # fingerprint technológií
curl -s http://<target>:<port>/robots.txt
curl -s http://<target>:<port>/sitemap.xml
```

> Vždy skontroluj **zdroj stránky** (`curl -s ... ` / F12) – API kľúče a cesty bývajú
> schované v HTML komentároch a v JS súboroch.

---

## Technology fingerprinting

| Nástroj | Popis |
|---------|-------|
| **Wappalyzer** | rozšírenie/online – CMS, frameworky, analytics |
| **BuiltWith** | detailný tech-stack report |
| **WhatWeb** | CLI fingerprinting podľa signatúr |
| **Nmap** (`-sV`, NSE `http-*`) | verzie + špecializované skripty |
| **Netcraft** | hosting, história, security posture |
| **wafw00f** | detekcia Web Application Firewallu (typ WAF) |

```bash
whatweb -a 3 http://<target>              # agresívnejší fingerprint
wafw00f http://<target>                   # je tam WAF? aký?
nikto -h http://<target>                  # rýchly scan technológií + known issues (hlučné)
```

### Zistenie CMS

Hľadaj indície v hlavičkách/cestách:

| Cesta / indícia | CMS |
|-----------------|-----|
| `/wp-login.php`, `/wp-content/` | WordPress |
| `/administrator/`, `Joomla` meta | Joomla |
| `/user/login`, `CHANGELOG.txt`, `X-Generator: Drupal` | Drupal |
| `/typo3/` | TYPO3 |

---

## Virtual host (vhost) discovery

Rôzne stránky na **tej istej IP**, rozlíšené cez **Host hlavičku**. Najprv pridaj doménu
do `/etc/hosts`, potom fuzzuj Host.

| Nástroj | Poznámka |
|---------|----------|
| `gobuster vhost` | rýchly, viac metód, vlastné wordlisty |
| `feroxbuster` | Rust, rekurzia, wildcard detekcia, filtre |
| `ffuf` | fuzzovanie `Host:` hlavičky, bohaté filtre |

```bash
# gobuster – URL musí obsahovať DOMÉNU (nie IP), lebo --append-domain pripája to z URL
gobuster vhost -u http://inlanefreight.htb:<port> \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt \
  --append-domain

# ffuf – najčistejšie na filtrovanie podľa veľkosti odpovede
# 1) zisti veľkosť catch-all odpovede pre neexistujúci vhost:
curl -s -H "Host: nope.inlanefreight.htb" http://<ip>:<port>/ | wc -c
# 2) fuzzni a odfiltruj tú veľkosť (-fs):
ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt \
  -u http://<ip>:<port>/ -H "Host: FUZZ.inlanefreight.htb" -fs <catch-all-size>
```

> ⚠️ **Lekcia:** brute-force nájde len mená, ktoré **sú vo wordliste**. Neštandardné vhosty
> (napr. `web1337`, `dev.web1337`) v `subdomains-top1million` nie sú → ffuf/gobuster ich minie.
> Overenie, či konkrétny vhost existuje (iná veľkosť než catch-all = existuje):
> ```bash
> curl -s -H "Host: web1337.inlanefreight.htb" http://<ip>:<port>/ | wc -c
> ```
> Keď brute-force zlyhá, skús: crawling, `crt.sh`, OSINT, väčší/custom wordlist, alebo
> `robots.txt` na už nájdenom vhoste (odkazuje na ďalšie cesty/hosty).

---

## Directory / file brute-force

```bash
gobuster dir -u http://<target>:<port> \
  -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -x php,html,txt -t 50

feroxbuster -u http://<target>:<port> \
  -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -t 100
```

- `gobuster dir` + **Web-Content** wordlist → hľadá `/cesty`
- `gobuster vhost` + **DNS/subdomains** wordlist → hľadá `sub.domena`
- `301 Moved Permanently` na `/dir` znamená, že adresár existuje → skús s `/` na konci
  (`curl -s .../dir/` alebo `curl -L`).

---

## robots.txt / sitemap / .well-known

```bash
curl -s http://<target>/robots.txt       # Disallow: často odhalí skryté admin cesty
curl -s http://<target>/sitemap.xml
```

`/.well-known/` – štandardizované metadáta:
`security.txt`, `change-password`, `openid-configuration`, `assetlinks.json`, `mta-sts.txt`.

> ⚠️ `robots.txt` môže byť aj **bait** – nie vždy vedie k cieľu. Over response kód a obsah.

---

## Crawling / spidering

| Nástroj | Poznámka |
|---------|----------|
| `katana` | moderný, rýchly, vie JS (headless) |
| `hakrawler` | rýchla extrakcia URL/endpointov, dobré na pipe |
| `gospider` | parsuje robots.txt, sitemap, JS |
| Burp Suite Spider / OWASP ZAP | GUI, cez proxy |
| `scrapy` → **ReconSpider** | HTB Academy nástroj, výstup do `results.json` |
| Apache Nutch | veľký scale crawler |

```bash
katana -u http://<target>
echo http://<target> | hakrawler
gospider -s http://<target>

# ReconSpider (HTB) – zbiera e-maily, linky, JS, komentáre, (verzie) API kľúče
python3 ReconSpider.py http://<target>:<port>
jq '.emails, .comments, .api_keys' results.json
# všetky e-maily z výstupu:
grep -Eo '[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}' results.json
```

> Crawler nájde len to, na čo vedie odkaz. Prázdna/statická stránka bez linkov → prázdny
> `results.json`. Skryté adresáre (bez odkazu) treba **brute-forcovať**, nie crawlovať.

> ⚠️ ReconSpider/scrapy defaultne **rešpektuje robots.txt** (`ROBOTSTXT_OBEY = True`) a cesty
> pod `Disallow` preskočí. Pre recon to vypni (`-s ROBOTSTXT_OBEY=False`). Väčšina CLI
> crawlerov (katana, hakrawler, gospider) robots.txt defaultne **ignoruje**.

---

## SSL certifikáty (subdomény zadarmo)

```bash
# crt.sh – certifikáty + subdomény
curl -s "https://crt.sh/?q=<domena.com>&output=json" | jq .
curl -s "https://crt.sh/?q=<domena.com>&output=json" \
  | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u > subdomainlist

# certspotter
curl -s "https://api.certspotter.com/v1/issuances?domain=<domena.com>&include_subdomains=true&expand=dns_names" \
  | jq -r '.[].dns_names[]' | sort -u
```

Online: **crt.sh**, **Censys**, **Shodan**.

Mapovanie subdomén na IP a následne do Shodanu:

```bash
for i in $(cat subdomainlist); do
  host $i | grep "has address" | grep <domena.com> | cut -d" " -f4 >> ip-addresses.txt
done
for i in $(cat ip-addresses.txt); do shodan host $i; done
```

---

## Web Archive (Wayback Machine)

Historické verzie stránky – staré cesty, komentáre, endpointy, leaky.

- Web: <https://web.archive.org/> → `http://web.archive.org/web/<RRRRMMDD>/http://<domena>/`
- Všetky zachytené URL cez CDX API:

```bash
curl -s "http://web.archive.org/cdx/search/cdx?url=<domena>/*&output=text&fl=original&collapse=urlkey"
```

---

## Google Dorking

```text
site:<domena>                  # všetko indexované z domény
intext:"<firma>" inurl:amazonaws.com          # AWS S3
intext:"<firma>" inurl:blob.core.windows.net  # Azure blob
filetype:pdf site:<domena>
intitle:"index of" site:<domena>              # directory listing
```

Databáza dorkov: <https://www.exploit-db.com/google-hacking-database>

---

## Cloud assets

- <https://domain.glass/> – prehľad o doméne
- <https://buckets.grayhatwarfare.com/> – verejné S3/Azure buckety (občas aj kľúče)
- Google dorks vyššie na `amazonaws.com` / `blob.core.windows.net`.

---

## Generovanie wordlistu zo stránky

```bash
cewl -d 3 -m 5 -w custom-wordlist.txt http://<target>    # slová zo stránky firmy
```
