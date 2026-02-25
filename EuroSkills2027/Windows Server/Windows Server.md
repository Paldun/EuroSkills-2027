## Mi az a Windows Server?

**Lényeg:**  
A Windows Server egy szerver operációs rendszer, amely központilag kezeli a felhasználókat, erőforrásokat, hálózatot és biztonságot.

**Magyarázat:**  
Otthoni Windows = kliens  
Windows Server = infrastruktúra (domain, DHCP, file share, policy)

**Példa:**

```
- Felhasználók AD-ben
- IP cím DHCP-ből
- Fájlok szerveren share-en
```

---

#  [[Active Directory Domain Services]]

##  Lényeg

Központi címtár, amely kezeli:

- felhasználók
- gépek
- csoportok
- policy-k

## Magyarázat

Az AD egy **hierarchikus adatbázis**, amely LDAP alapú.  
A domain controller hitelesít és engedélyez.

Kulcs elemek:

- Domain
- OU
- Group Policy
- Kerberos auth

## Példa

```
corp.local  
 ├── Users  
 ├── Servers  
 └── Workstations

➡ Felhasználó belép → DC hitelesít → hozzáférések eldőlnek
```

---

# [[DHCP]]

## Lényeg

Automatikus IP kiosztás klienseknek.

## Magyarázat

A DHCP 4 lépés:

1. Discover
2. Offer
3. Request
4. Ack

Lease alapú IP kiosztás

## Példa

```
Scope: 192.168.1.0/24  
Gateway: 192.168.1.1  
DNS: 192.168.1.10

Reservation = fix IP MAC alapján
```

---

# [[DHCPv6]]

## Lényeg

IPv6 címek kiosztása DHCP segítségével.

## Magyarázat

Két mód:

- Stateful → DHCP ad teljes címet
- Stateless → DHCP csak kiegészítő adatot ad (DNS)

Gyakran RA + DHCPv6 együtt

## Példa
```
Prefix: 2001:db8:1::/64  
DNS: 2001:db8:1::10
```

---

# [[NTFS Permission]]

## Lényeg

Fájl- és mappa szintű jogosultság a diszken.

## Magyarázat

Öröklődik  
Allow + Deny logika  
Deny erősebb

Legfontosabb:

- Read
- Modify
- Full Control

## Példa

```
HR mappa  
 HR group → Modify  
 Everyone → nincs hozzáférés
```

---

# [[Share permission]]

## Lényeg

Hálózati megosztás jogosultsága.

## Magyarázat

Csak SMB elérésre hat  
NTFS + Share = **legszigorúbb érvényesül**

Gyakorlat:  
Share → lazább  
NTFS → szigorú

## Példa

```
Share: Everyone Read  
NTFS: HR Modify  
  
➡ HR = Modify  
➡ Mások = Read
```

---

# [[PowerShell Scripts]]

## Lényeg

Windows automatizációs és adminisztrációs shell.

## Magyarázat

Object alapú  
Cmdletek: Verb-Noun

Admin feladatok:

- AD user létrehozás
- DHCP config
- Share létrehozás

## Példa

```powershell
New-ADUser -Name "Test User"  
Get-DhcpServerv4Scope  
New-SmbShare -Name HR -Path C:\HR
```