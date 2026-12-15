# 01 – Host Discovery & Scanning

[⬅️ Späť na README](./README.md)

Prvý krok na každom boxe: zisti živé hosty a otvorené porty. Typický postup –
rýchly scan všetkých portov (`-p-`), potom hĺbkový `-sC -sV` len na nájdené porty.

## Nmap

### Host discovery (zisti živé hosty)

```bash
sudo nmap -sn <ip>/24            # ping scan, bez port scanu (-sn = disable port scan)
sudo nmap -sn -iL hosts.txt      # scan cieľov zo súboru
```

| Prepínač | Význam |
|----------|--------|
| `-sn` | vypne port scanning (len host discovery) |
| `-iL <file>` | načíta ciele zo súboru |
| `-oA <file>` | uloží výstup do všetkých formátov |
| `-PE` | ping scan cez ICMP echo request |
| `-Pn` | preskočí host discovery (ber cieľ ako živý – obchádza blokovaný ICMP) |
| `-n` | vypne DNS resolution (rýchlejšie) |
| `--packet-trace` | zobrazí všetky odoslané/prijaté pakety |
| `--reason` | prečo je port v danom stave |
| `--disable-arp-ping` | nepoužívať ARP ping (v lokálnej sieti) |

### Stavy portov

| Stav | Význam |
|------|--------|
| `open` | služba odpovedá |
| `closed` | port dostupný, ale nič nepočúva (RST) |
| `filtered` | nmap nedostal odpoveď – **firewall/IDS** paket zahodil |
| `open\|filtered` | nmap nevie rozlíšiť (typické pre UDP – žiadna odpoveď) |
| `closed\|filtered` | len pri IP ID idle scane |

> Default: nmap skenuje **top 1000 portov**. Ako root robí **SYN scan (`-sS`)**, inak **TCP connect scan (`-sT`)**.

### Výber portov

```bash
nmap <ip> -p 22,80,443     # konkrétne porty
nmap <ip> -p-              # všetkých 65535 portov
nmap <ip> -F               # top 100 portov (fast)
nmap <ip> --top-ports=10   # top 10 podľa nmap databázy
```

### Typy skenov

| Prepínač | Sken |
|----------|------|
| `-sS` | TCP SYN (half-open, default ako root) |
| `-sT` | TCP connect (plný handshake) |
| `-sU` | UDP scan |
| `-sA` | TCP ACK – mapovanie firewall pravidiel (viď nižšie) |
| `-sV` | detekcia verzií služieb |
| `-O` | detekcia OS |
| `-sC` | default NSE skripty (= `--script=default`) |
| `-A` | `-sV -O -sC --traceroute` naraz |

Príklad hĺbkového skenu na nájdené porty:

```bash
sudo nmap <ip> -p 22,80,443 -sC -sV -oA scans/deep
# len jeden port s packet-trace:
sudo nmap <ip> -p 443 --packet-trace --disable-arp-ping -Pn -n --reason -sT
```

### Output formáty

| Prepínač | Súbor | Poznámka |
|----------|-------|----------|
| `-oN` | `.nmap` | normal (čitateľný) |
| `-oG` | `.gnmap` | grepable |
| `-oX` | `.xml` | XML → HTML: `xsltproc file.xml -o file.html` |
| `-oA` | všetky | odporúčané |

### Nmap Scripting Engine (NSE)

```bash
nmap <ip> -sC                       # default skripty
nmap <ip> --script <category>       # napr. safe, vuln, discovery, auth
nmap <ip> --script <script-name>    # konkrétny skript, napr. http-title
nmap <ip> --script "smb-*"          # wildcard
```

### Timing & performance

```bash
nmap <ip> -T<0-5>                   # 0 = najpomalšie/najtichšie ... 5 = najrýchlejšie/najhlučnejšie
nmap <ip> --initial-rtt-timeout 50ms
nmap <ip> --max-retries 1
nmap <ip> --min-rate 300            # min. paketov/s
```

| `-T` | Názov | Použitie |
|------|-------|----------|
| `-T0` | paranoid | IDS evasion, extrémne pomalé |
| `-T1` | sneaky | tiché, pomalé |
| `-T2` | polite | šetrí šírku pásma |
| `-T3` | normal | **default** |
| `-T4` | aggressive | bežne na HTB / rýchle laby |
| `-T5` | insane | najrýchlejšie, môže strácať pakety (hlučné) |

> Mnemotechnika: `-T0` = paranoid (pomalé, tiché), `-T5` = insane (rýchle, hlučné).

### Firewall / IDS / IPS evasion

| Prepínač | Efekt |
|----------|-------|
| `-sA` | **ACK scan** – rozlíši `filtered` (stateful FW) vs `unfiltered`; nezistí open/closed, ale zmapuje pravidlá FW |
| `-D RND:5` | 5 náhodných decoy IP; naša reálna IP je náhodne pomedzi ne |
| `-S <ip>` | spoofne zdrojovú IP (treba aj `-e <interface>`) |
| `-e <interface>` | vyberie sieťový interface |
| `--source-port 53` | sken zo zdrojového portu 53 (DNS) – zle nastavený FW to môže pustiť |
| `-f` / `--mtu` | fragmentácia paketov |

Po náleze zle nastaveného FW cez `--source-port` sa dá skúsiť aj pripojiť z toho portu:

```bash
ncat -nv --source-port 53 <ip> <port>
```

---

## Rýchle skenery (alternatíva k `nmap -p-`)

```bash
# masscan – veľmi rýchly, dobrý na "všetky porty", potom detaily nmapom
sudo masscan -p1-65535 <ip> --rate=1000 -e tun0

# rustscan – rýchly objav portov, výstup rovno predá nmapu
rustscan -a <ip> -- -sC -sV
```

---

## Netcat / Ncat

```bash
nc -nv <ip> <port>              # pripojenie + banner grabbing
nc -lvnp 4444                   # listener (napr. na reverse shell)
nc -nv -u <ip> <port>           # UDP

# banner grabbing
nc -nv <ip> 80
# potom: GET / HTTP/1.0  (dvakrát Enter)
```

`-n` bez DNS, `-v` verbose, `-l` listen, `-p` port, `-u` UDP.
