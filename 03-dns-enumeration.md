# 03 – DNS Enumeration

[⬅️ Späť na README](./README.md)

DNS beží na porte **53** (UDP pre dotazy, TCP pre zone transfer / veľké odpovede).

## `dig` cheat-sheet

| Príkaz | Čo robí |
|--------|---------|
| `dig domain.com` | default A record lookup |
| `dig domain.com A` | IPv4 (A record) |
| `dig domain.com AAAA` | IPv6 (AAAA record) |
| `dig domain.com MX` | mail servery (MX) |
| `dig domain.com NS` | authoritative name servery |
| `dig domain.com TXT` | TXT záznamy (SPF, verifikácie, občas leaky) |
| `dig domain.com CNAME` | canonical name |
| `dig domain.com SOA` | start of authority |
| `dig @1.1.1.1 domain.com` | dotaz na konkrétny name server |
| `dig +trace domain.com` | celá cesta DNS resolúcie |
| `dig -x 192.168.1.1` | reverse lookup (PTR) |
| `dig +short domain.com` | len stručná odpoveď |
| `dig +noall +answer domain.com` | len answer sekcia |
| `dig domain.com ANY` | všetky záznamy (veľa serverov ANY ignoruje – [RFC 8482](https://www.rfc-editor.org/rfc/rfc8482)) |

## Footprinting DNS

```bash
dig ns <domena> @<ip>              # name servery
dig CH TXT version.bind @<ip>      # verzia DNS servera (BIND) – pozor na @
dig any <domena> @<ip>             # všetky záznamy
```

## ⚠️ Zone transfer (AXFR) – pozor na poradie argumentov

**Správne:** `@<server>` je DNS server, bez `@` je zóna (doména).

```bash
dig axfr <domena> @<ip>
dig axfr internal.<domena> @<ip>   # skús aj interné zóny
```

> ❌ Častá chyba: `dig axfr @inlanefreight.htb <ip>` → `dig` berie `@inlanefreight.htb`
> ako **server**, snaží sa ho resolvnúť a padne na „couldn't get address".
> Doménu dávaj **bez** `@`, server **s** `@`.

Ak AXFR zlyhá (`Transfer failed`), server to má správne zakázané → treba inú cestu.

## Subdomain brute-force

```bash
# cez dig (loop)
for sub in $(cat /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt); do
  dig $sub.<domena> @<ip> | grep -v ';\|SOA' | sed -r '/^\s*$/d' | grep $sub | tee -a subdomains.txt
done

# cez dnsenum
dnsenum --dnsserver <ip> --enum -p 0 -s 0 \
  -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt <domena>

# cez gobuster (DNS mód)
gobuster dns -d <domena> -r <ip> \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt
```

> 💡 **Virtual hosty** (rôzne stránky na tej istej IP) sa brute-forcujú cez **Host hlavičku**,
> nie cez DNS – viď [Web reconnaissance → Virtual hosts](./02-web-reconnaissance.md#virtual-host-vhost-discovery).
> Ak subdoména nie je vo wordliste, brute-force ju **nenájde** – vtedy pomôže crawling,
> `crt.sh`, alebo OSINT.

## DNS nástroje

| Nástroj | Silná stránka |
|---------|---------------|
| `dig` | manuálne dotazy, zone transfer, detailný výstup |
| `nslookup` | jednoduché A/AAAA/MX lookupy |
| `host` | stručný lookup A/AAAA/MX |
| `dnsenum` | automatická enumerácia, brute-force, zone transfer |
| `fierce` | subdomény, wildcard detekcia, rekurzia |
| `dnsrecon` | kombinuje techniky, viac output formátov |
| `theHarvester` | OSINT – e-maily, subdomény z verejných zdrojov |
