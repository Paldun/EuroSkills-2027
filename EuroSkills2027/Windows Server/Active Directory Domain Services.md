Mi az az Active Directory DS? Ez egy eléggé hasznos cucc a [[Windows Server]]-ben. Egy mondattal: Az ADDS-ben lehetőségünk van arra, hogy egy adott cégben lévő személyeket és gépeket, illetve egyéb szolgáltatásokat egy helyen kezeljük.
Ezenkívül van lehetőségünk GPO-kat azaz Group Policy-kat kezelni ezzel meg tudjuk határozni hogy egy adott felhasználó(k)nak vagy csoport(ok)nak mihez legyen engedélyük vagy mihez nem! Pl: telepíthet e alkalmazásokat vagy sem. 

### Fő feladatok

- Hitelesítés (Authentication)
- Jogosultságkezelés (Authorization)
- Objektumkezelés
- Csoportházirendek alkalmazása
- Központi adminisztráció

---

## 2️⃣ AD DS alapfogalmak

### 🔹 Directory (címtár)

Hierarchikus adatbázis, amely objektumokat tárol.

### 🔹 Objektum

Bármely AD-ben tárolt elem:

- User
- Computer
- Group
- Printer
- OU stb.

Minden objektum:

- attribútumokkal rendelkezik (pl. név, SID, email)
- egyedi azonosítója van

---

## 3️⃣ Felhasználók, csoportok, számítógépek

## 👤 User

- személy vagy szolgáltatás identitása
- bejelentkezésre használják
- rendelkezik SID-del és attribútumokkal

**Típusok:**

- normál user
- service account
- admin account

---

## 👥 Group

Cél: **jogosultságok egyszerű kezelése**

### Group scope-ok

- **Domain Local** → erőforrásokhoz jog adása
- **Global** → felhasználók gyűjtése
- **Universal** → több domain között

👉 Best practice: **AGDLP modell**

- Accounts → Global → Domain Local → Permissions

---

## 💻 Computer

- minden domainhez csatlakoztatott gép objektum
- hitelesítéshez gépfiók tartozik
- házirendek alkalmazhatók rá

---

## 4️⃣ Forest és Domain

## 🌲 Forest

- az AD legfelső logikai határa
- közös schema és global catalog
- implicit trust a domainek között

👉 Forest = teljes AD környezet

---

## 🏢 Domain

- adminisztratív és biztonsági határ
- saját adatbázis
- DNS névvel azonosított (pl. corp.local)

### Domain szerepe

- hitelesítés
- replikáció
- házirendek
- erőforrás kezelés

---

## 5️⃣ Organizational Unit (OU)

Az **OU** egy konténer:

- objektumok csoportosítására
- delegációra
- GPO-k célzására

👉 Nem biztonsági határ, hanem **adminisztratív logikai egység**

### OU használat

- részlegek elkülönítése
- admin jog delegálása
- GPO célzás

---

## 6️⃣ Objektumkezelés AD-ben

### Fő műveletek

- Create
- Modify
- Delete
- Move
- Reset password
- Disable/Enable

### Kezelő eszközök

- Active Directory Users and Computers (ADUC)
- PowerShell
- Active Directory Administrative Center

---

## 7️⃣ Replikáció és Global Catalog (röviden)

### 🔄 Replikáció

- Domain Controller-ek között történik
- multi-master modell
- biztosítja a konzisztenciát

### 🌍 Global Catalog

- részleges adatbázis minden objektumról
- gyors keresést és bejelentkezést segít
- forest szintű funkció

---

## 8️⃣ Domain Controller szerepe

A Domain Controller:

- AD adatbázist tárol
- hitelesít
- replikál
- GPO-t szolgáltat

👉 Több DC = magas rendelkezésre állás

---

# ⭐ Vizsgára fontos kulcspontok

✔ AD DS = központi hitelesítés és menedzsment  
✔ Forest = legfelső logikai határ  
✔ Domain = biztonsági és admin határ  
✔ OU = delegáció és GPO célzás  
✔ Group scope különbségek (Domain Local, Global, Universal)  
✔ Replikáció multi-master  
✔ DC = AD motorja

---

# 🧠 Gyors memorizáló tipp (EuroSkills)

**Forest → Domain → OU → Objektum**

👉 Ez az AD hierarchia

