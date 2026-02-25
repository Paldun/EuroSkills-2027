### 1. Mi az FSRM

A **File Server Resource Manager (FSRM)** egy Windows Server szerepkör, amely a fájlszervereken tárolt adatok kezelésére és ellenőrzésére szolgál. Segítségével kvóták állíthatók be, fájltípusok szűrhetők, riportok generálhatók, valamint fájlok automatikusan osztályozhatók és kezelhetők.

Egyszerűen:  
Az FSRM egy adminisztrátori eszköz, amely segít a tárhely kontrollálásában, a felhasználói viselkedés szabályozásában és az adatok elemzésében.

---

### 2. Előfeltételek

A használathoz általában szükséges:

- működő domain környezet
- fájlszerver és megosztott mappa
- adminisztrátori jogosultság

Ez azért fontos, mert az FSRM a fájlmegosztásokon és jogosultságokon keresztül működik.

---

### 3. Telepítés

Az FSRM alapból nincs telepítve.

Telepítés lépései:

1. Server Manager → Add Roles and Features
2. Role-based installation
3. File and Storage Services → File and iSCSI Services
4. File Server Resource Manager kiválasztása
5. Install

A telepítés általában újraindítás nélkül befejeződik.

Magyarázat:  
Az FSRM a File Server szerepkörhöz kapcsolódik, ezért a legtöbb környezetben együtt telepítik.

---

### 4. FSRM fő funkciói

Az FSRM konzol öt fő területet tartalmaz:

- Quota Management
- File Screening Management
- Storage Report Management
- Classification Management
- File Management Tasks

Magyarázat:  
Ez az öt modul lefedi a tárhely korlátozásától az automatizált fájlkezelésig a teljes életciklust.

---

## 5. Quota Management (kvótakezelés)

### Funkció

Kvóták segítségével mappák vagy meghajtók mérete korlátozható, valamint értesítések küldhetők küszöbértékeknél.

### Fogalmak

- Hard quota: tiltja a limit túllépését
- Soft quota: csak figyelmeztet

### Működés

1. Quota template létrehozása (pl. 4 GB limit)
2. Kvóta alkalmazása egy mappára
3. Küszöb értesítések (email, event log, script)

Magyarázat:  
A template alapú kvóta egységes szabályozást tesz lehetővé sok mappán.

---

## 6. File Screening (fájlszűrés)

### Funkció

Meghatározza, milyen fájltípusok tölthetők fel egy megosztásra.

### Példa

- .zip fájlok tiltása
- .exe fájlok blokkolása
- multimédia korlátozása céges share-en

### Működés

1. File screen template létrehozása
2. Aktív vagy passzív szűrés kiválasztása
3. Szabály alkalmazása mappára

Magyarázat:  
Ez biztonsági funkció is lehet (pl. ransomware elleni védelem).

---

## 7. Storage Reports (riportok)

### Funkció

Riportok generálása a tárhely használatáról és fájlstruktúráról.

### Példák

- kvóta használat
- fájltípus statisztika
- duplikált fájlok
- nagy fájlok listája

### Jellemzők

- valós idejű generálás
- ütemezett riportok
- HTML vagy egyéb formátum

Magyarázat:  
A riportok segítenek a kapacitás tervezésben és auditban.

---

## 8. Classification Management (osztályozás)

### Funkció

Fájlok kategorizálása tulajdonságok alapján.

### Példa

- bizalmas fájlok
- személyes adatok
- jelszó szót tartalmazó dokumentumok

### Működés

1. Classification property létrehozása
2. Classification rule definiálása
3. Szabály futtatása

Magyarázat:  
Ez DLP (Data Loss Prevention) és compliance szempontból fontos.

---

## 9. File Management Tasks (automatizált fájlkezelés)

### Funkció

Automatikus műveletek végrehajtása fájlokon (pl. archiválás vagy törlés).

### Példa

- régi fájlok törlése
- archiválás
- áthelyezés másik mappába
- expiration policy

### Működés

1. Scope meghatározása
2. Feltételek (pl. osztályozás)
3. Akció (pl. törlés)
4. Ütemezés

Magyarázat:  
Ez csökkenti a manuális adminisztrációt és hibákat.

---

## 10. Összegzés

Az FSRM egy komplex fájlszerver menedzsment eszköz, amely:

- tárhelyet korlátoz
- fájltípusokat szabályoz
- riportokat készít
- adatokat osztályoz
- automatizálja a fájlkezelést

Ennek eredményeként javul a biztonság, a tárhely kihasználtság és az adminisztráció hatékonysága.