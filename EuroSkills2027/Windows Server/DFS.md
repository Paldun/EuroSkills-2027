Vállalati környezetben a fájlmegosztás és a központi tárolás egy kulcsfontosságú szolgáltatás. A Distributed File System (DFS) ezt teszi lehetővé több fájlkiszolgáló megosztásainak egyetlen logikai névtérbe szervezését, valamint a redundáns adatmásolatok fenntartását. A DFS két fő komponense
- Namespace: egységes elérési pont a megosztáshoz
- Replication: tartalomszinkronizáció több szerver között

Ezzel magas rendelkezésre állás és helyfüggetlen elérés biztosítható!

A gomumentum 2 szervergépet mutat be (DC01 és DC02). Ezek kerülnek felhasználásra DFS namespace és DFS replikáció konfigurálására!

---

### DFS szerepkör telepítése

A DFS Namespaces és DFS Replication szerepkörök telepítése mindkét szerveren!

1. Server Manager megnyitása
2. Add Roles and Frautes kiválasztása
3. Server Roles szakaszban jelöld be:
	- DFS Namespaces
	- DFS Replication
4. Add Features --> Next
5. Install --> telepítés befejezése

Ezt a folyamaot mind a DC01 és DC02 szerveren végre kell hajtani

---

### DFS Namespace konfigurálása
Egységes hálózati elérési pont létrehozása a fájlmegosztások számára.

1. DC01 szerveren:
	- Server Manager --> Tools --> DFS Managemant
2. Namespaces --> New Namespace
3. Host szerver kiválasztása: DC01
4. Namespace név megadása (pl: bread-makers DFS)
5. Fizikai mappa helyének megadása (alapértelmezett: C:\DFSRoots<név>)
6. Megosztási jogosultságok megadása:
	- Read/Write minden felhasználónak
	- vagy Read-only
7. Namespace típus: Stand-alone (alapértlemezett)
8. Create --> létrehozás

#### Ellenőrzés
- Lokális mappa: `C:\DFSRoots<Namespace>`
- Hálózati elérés: `\\domain\Namespace`

---
### Második Namespace szerver hozzáadása

Magas rendelkezésre állás biztosítása több namespace hosttal

1. DFS Managemant --> Namespace --> Add Namespace Server
2. Szerver megadása: DC02
3. Fizikai útvonal és jogosultságok megegyező beállítása
4. OK --> konfiguráció mentése

#### Ellenörzés
- Namespace lapon megjelenik a DC01 és DC02
- DFS tulajdonságokban mindkét szerver látható


---
### DFS Replication konfigurálása

A namespace mögötti tartalom automatikus szinkronizálása a szerverek között.

1. DFS Managemant --> Replication --> New Replication Group
2. Replikációs csoport neve (pl. bread-makers DFS replication)
3. Tagok hozzáadása: DC01 és DC02
4. Topológia: Full Mesh
5. Sávszélesség és ütemezés: alapértelmezett
6. Primary member: DC01
7. Prelikálandó mappa: `C:\DFSRoots<Namespace>`
8. ásik szerveren ugyan azon mappa útvonal beállítása
9. Create --> létrehozás

---
### Replikáció ellenörzése
- DFS Managemant --> Replication állapot
- Fájl létrehozása a megosztásban
- Aktív DFS szerver váltás (Referrals)
- Fájl megjelnésének ellelnörzése másik szerveren
- 