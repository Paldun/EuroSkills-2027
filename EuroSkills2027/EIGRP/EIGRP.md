## 1. EIGRP alapok

Az EIGRP (Enhanced Interior Gateway Routing Protocol) Cisco IGP, amely hibrid (advanced distance vector) protokoll. A DUAL algoritmust használja útvonalválasztásra, ezért gyors konvergenciát biztosít.

Fontos fogalmak:

- AS (Autonomous System): azonos EIGRP processz azonosító, minden routeren egyeznie kell
- Neighbor kapcsolat: routerek szomszédságot alakítanak ki Hello üzenetekkel
- Topology table: minden tanult útvonal és alternatíva
- Routing table: csak a legjobb útvonal (successor)

---

## 2. Alap konfiguráció

EIGRP konfigurációja hasonló a RIP-hez. Először elindítjuk a routing processzt, majd megadjuk a hirdetett hálózatokat.

Példa:

```cisco
R1(config)#router eigrp 1  
R1(config-router)#no auto-summary  
R1(config-router)#network 192.168.13.0
```

Magyarázat:

- router eigrp 1 → EIGRP process indítása (AS=1)
- no auto-summary → osztályalapú összegzés kikapcsolása (ma már alapértelmezett IOS 15-től)
- network → EIGRP aktiválása az adott interfészen és hálózat hirdetése

---

## 3. Neighbor ellenőrzés

Ha a konfiguráció helyes, a routerek neighbor kapcsolatot hoznak létre.

Ellenőrzés:

```cisco
show ip eigrp neighbors
```

Ez megmutatja:

- neighbor IP
- interfész
- uptime
- időzítők

Ez igazolja a működő EIGRP adjacency-t.

---

## 4. Hálózatok hirdetése

Minden routeren meg kell adni az összes lokális hálózatot.

Példa:

```cisco
R2(config)#router eigrp 1  
R2(config-router)#network 192.168.12.0  
R2(config-router)#network 192.168.24.0
```

Ezzel:

- EIGRP aktív lesz az adott interfészeken
- a hálózat bekerül a routing domainbe

---

## 5. Routing table értelmezése

EIGRP útvonalak jelölése a routing táblában:

- D betű → DUAL algoritmus

Példa:

```
D 4.4.4.0 [90/158720] via 192.168.13.3
```

Magyarázat:

- 4.4.4.0 → célhálózat
- 90 → administrative distance (EIGRP)
- 158720 → metric (feasible distance)
- via → next hop

---

## 6. Topology table és útvonalválasztás

Fontos parancs:

```
show ip eigrp topology
```

Kulcs fogalmak:

- Successor: legjobb útvonal (routing table-ben is)
- Feasible successor: tartalék útvonal (topology table-ben)
- Feasible distance (FD): teljes útvonal metric
- Advertised distance (AD): neighbor által jelentett metric

Feasible successor feltétel:  
AD < successor FD

Ez biztosítja a loop-mentes backup útvonalat.

---

## 7. Load balancing (variance)

EIGRP képes unequal load balancingre.

Konfiguráció:

```
router eigrp 1  
variance 3
```

Működés:

- backup útvonal akkor kerül routing table-be, ha FD < successor FD × variance
- így több útvonal használható párhuzamosan

---

## 8. Tipikus ellenőrző parancsok

```
show ip eigrp neighbors  
show ip route eigrp  
show ip eigrp topology
```

Ezekkel:

- neighbor kapcsolat
- tanult útvonalak
- DUAL döntési folyamat ellenőrizhető