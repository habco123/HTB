# 04 – Network Services Enumeration

[⬅️ Späť na README](./README.md)

Rýchly index portov:

| Port(y) | Služba |
|---------|--------|
| 21 | FTP |
| 22 | SSH |
| 25 / 587 / 465 | SMTP |
| 53 | DNS → [samostatná sekcia](./03-dns-enumeration.md) |
| 110 / 995 | POP3 / POP3S |
| 111 / 2049 | NFS (rpcbind / nfs) |
| 135 | MSRPC / WMI |
| 137 / 138 / 139 / 445 | NetBIOS / SMB |
| 143 / 993 | IMAP / IMAPS |
| 161 / 162 | SNMP (UDP) |
| 512 / 513 / 514 | R-services (rexec / rlogin / rsh) |
| 623 | IPMI (UDP) |
| 873 | rsync |
| 1433 | MSSQL |
| 1521 | Oracle TNS |
| 3306 | MySQL |
| 3389 | RDP |
| 5985 / 5986 | WinRM (HTTP / HTTPS) |

---

## FTP (21)

- Časté **anonymous** prihlásenie (`anonymous:anonymous`) – dá sa sťahovať/uploadovať.

```bash
nc -nv <ip> 21                       # banner
ftp <ip>                             # get <file>, put <file>
wget -m --no-passive ftp://anonymous:anonymous@<ip>   # mirror celého FTP
tree .                               # prehľad stiahnutého
```

Nmap: `nmap <ip> -p21 -sC -sV --script=ftp-anon,ftp-syst`

---

## SSH (22)

```bash
ssh <user>@<ip>
ssh-audit <ip>                       # audit konfigurácie / algoritmov
```

Ak nájdeš súkromný kľúč: `chmod 600 id_rsa && ssh -i id_rsa <user>@<ip>`.

### Rsync (873)

```bash
rsync -av --list-only rsync://<ip>/          # zoznam modulov
rsync -av --list-only rsync://<ip>/dev       # obsah modulu
rsync -av rsync://<ip>/dev ./dev-loot        # stiahnutie
```

### R-services (512/513/514) – legacy, nešifrované

```bash
sudo nmap -sV -p 512,513,514 <ip>
rlogin <ip> -l <user>                # rlogin
rwho                                 # prihlásení používatelia
rusers -al <ip>                      # detailný zoznam
```

---

## SMTP (25 / 587 / 465)

```bash
telnet <ip> 25            # HELO / EHLO, VRFY <user>, RCPT TO
```

Return kódy: <https://serversmtp.com/smtp-error/> (250 = OK, 252/550 = user exist/neexist).

Cez web proxy sa dá tunelovať: `CONNECT <ip>:25 HTTP/1.0`.

```bash
# open relay
sudo nmap <ip> -p25 --script smtp-open-relay -v
# enumerácia userov (VRFY)
for user in $(cat /usr/share/seclists/Usernames/top-usernames-shortlist.txt); do
  result=$(printf "VRFY %s\r\nQUIT\r\n" "$user" | nc -w 2 <ip> 25 2>/dev/null | grep -E "25[0-2]")
  [ -n "$result" ] && echo "$user -> $result"
done
```

---

## IMAP (143/993) & POP3 (110/995)

```bash
curl -k 'imaps://<ip>' --user <user>:<pass> -v
openssl s_client -connect <ip>:993        # IMAPS (interaktívne, potom IMAP príkazy)
openssl s_client -connect <ip>:995        # POP3S
```

**IMAP príkazy:** `a LOGIN user pass`, `a LIST "" *`, `a SELECT INBOX`, `a FETCH <id> all`, `a LOGOUT`
**POP3 príkazy:** `USER x`, `PASS y`, `STAT`, `LIST`, `RETR <id>`, `DELE <id>`, `QUIT`

---

## SMB (137/138/139/445) – Windows

```bash
nmap <ip> -p139,445 -sV -sC
smbclient -N -L //<ip>                 # list share-ov (null session)
smbclient //<ip>/<share> -N            # pripojenie (null session)
smbclient //<ip>/<share> -U <user>     # s menom (vyzve na heslo)
smbmap -H <ip>                         # prehľad práv (READ/WRITE) na share-och
smbmap -H <ip> -u <user> -p <pass> -R  # rekurzívny výpis s creds
```

> Hromadné stiahnutie v `smbclient` session: `recurse ON`, `prompt OFF`, potom `mget *`.

### RPC

```bash
rpcclient -U "" -N <ip>
#   srvinfo, enumdomains, querydominfo, netshareenumall, netsharegetinfo <share>,
#   enumdomusers, queryuser <rid>
```

### Brute-force RID → používatelia

```bash
for i in $(seq 500 1100); do
  rpcclient -N -U "" <ip> -c "queryuser 0x$(printf '%x\n' $i)" \
    | grep "User Name\|user_rid\|group_rid" && echo ""
done
```

### Ďalšie SMB nástroje

```bash
samrdump.py <ip>
crackmapexec smb <ip> --shares -u '' -p ''     # (dnes aj: netexec / nxc)
# enum4linux-ng
git clone https://github.com/cddmp/enum4linux-ng.git
cd enum4linux-ng && pip3 install -r requirements.txt
./enum4linux-ng.py <ip> -A
```

---

## NFS (111 / 2049) – Linux

```bash
sudo nmap <ip> -p111,2049 --script nfs*
showmount -e <ip>                      # exportované share-y

mkdir target-NFS
sudo mount -t nfs <ip>:/ ./target-NFS/ -o nolock
cd target-NFS && tree .
```

> Pozor na **root/no_root_squash** misconfig → dá sa zneužiť na privesc (UID mapping).

---

## SNMP (161/162 UDP)

```bash
snmpwalk -v2c -c public <ip>                   # footprint s community stringom "public"
onesixtyone -c community-strings.txt <ip>      # brute community stringov
snmpbulkwalk -v2c -c public <ip>
braa <community>@<ip>:.1.3.6.*                 # rýchly walk
```

---

## Databázy

### MySQL (3306)

```bash
mysql -h <ip> -u <user> -p
nmap <ip> -p3306 --script mysql-info,mysql-empty-password,mysql-databases
```

### MSSQL (1433)

> Pri inštalácii MSSQL beží služba typicky ako `NT SERVICE\MSSQLSERVER`.

```bash
sudo nmap --script ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell,ms-sql-config,\
ms-sql-ntlm-info,ms-sql-tables,ms-sql-hasdbaccess,ms-sql-dac,ms-sql-dump-hashes \
--script-args mssql.instance-port=1433,mssql.username=sa,mssql.password=,\
mssql.instance-name=MSSQLSERVER -sV -p 1433 <ip>

# pripojenie (impacket)
mssqlclient.py <user>:<pass>@<ip>
mssqlclient.py <user>:<pass>@<ip> -windows-auth
```

Metasploit: `auxiliary/scanner/mssql/mssql_ping`.

### Oracle TNS (1521)

```bash
sqlplus <user>/<pass>@<ip>/<SID>
sqlplus <user>/<pass>@<ip>/<SID> as sysdba
```

Default web root (na file upload cez `odat`):
- Linux: `/var/www/html`
- Windows: `C:\inetpub\wwwroot`

```bash
echo "Oracle File Upload Test" > testing.txt
./odat.py utlfile -s <ip> -d XE -U scott -P tiger --sysdba \
  --putFile C:\\inetpub\\wwwroot testing.txt ./testing.txt
curl -X GET http://<ip>/testing.txt            # overenie
```

---

## IPMI (623 UDP)

```bash
nmap -sU --script ipmi-version -p 623 <ip>
# metasploit: use auxiliary/scanner/ipmi/ipmi_version
```

Default heslá:

| Produkt | User | Heslo |
|---------|------|-------|
| Dell iDRAC | root | calvin |
| HP iLO | Administrator | náhodný 8-znakový reťazec (veľké písmená + čísla) |
| Supermicro IPMI | ADMIN | ADMIN |

> Cez IPMI 2.0 RAKP sa dajú dumpnúť **hashe hesiel** → crack cez `hashcat -m 7300`.

---

## Windows Remote Management

### RDP (3389 TCP/UDP)

```bash
# zisti podporu NLA / konfiguráciu
git clone https://github.com/CiscoCXSecurity/rdp-sec-check
./rdp-sec-check.pl <ip>
# pripojenie
xfreerdp /v:<ip> /u:<user> /p:<pass>      # alebo rdesktop / Remmina
```

### WinRM (5985 / 5986 HTTPS)

```bash
evil-winrm -i <ip> -u <user> -p <pass>
```

### WMI (135 TCP)

```bash
/usr/share/doc/python3-impacket/examples/wmiexec.py <user>:'<pass>'@<ip> "hostname"
```

---

## NetExec / nxc (bývalé CrackMapExec)

Keď máš creds a chceš zistiť, kde sa dajú použiť:

```bash
nxc <protocol> <target> -u <user> -p <pass>     # protocol: smb, winrm, ssh, mssql, ...
nxc smb <ip> -u <user> -p <pass> --shares
```
