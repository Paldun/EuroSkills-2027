A redistribution a arra képes, hogy van 2 külömböző forgalomirányító protokol de mégis ismeri mind a kettő mindennek az útvonalát. elsőnek az [[EIGRP]] <-> BGP-re fogjuk megnézni



![[Pasted image 20260223191834.png]]
Ha van 3 router amin külömböző forgalomirányító protokoll van akkor a középső (R8) képes arra hogy mind az EIGRP és mind a BGP rajta legyen! Ehez van egy-egy parancs amit ki kell adni! 

R8(config)#router eigrp 100
	R8(config-router)#**redistribute bgp 1000 metric 100 1 255 1 1500**

R8(config)#router bgp 1000
	R8(config-router)#**redistribute eigrp 100**

Ezt úgy határozzuk meg hogy van egy bizonyos forgalomirányító protokol pl OSPF. Ha mi azt EIGRP-re akarjuk átirányítani akkor azt kell kiadnunk hogy:

R8(config)#router ospf 1000
	R8(config-router)#**redistribute eigrp 100**

R8(config)#router eigrp 1000
	R8(config-router)#**redistribute ospf 100**

Minden forgalomirányításnál így működik!


---

A metriket kérhetik bizonyos esetben!
	EIGRP esetében:
	`metric <bandwidth> <delay> <reliability> <load> <mtu>`
	OSPF esetében:
	`redistribute bgp 100 metric <cost> metric-type <metric-type>`
	RIP esetében:
	`redistribute bgp 100 metric <hop-count>`


| Paraméter       | Érték | Jelentés                                                 |
| --------------- | ----- | -------------------------------------------------------- |
| ==EIGRP==       |       |                                                          |
| **Bandwidth**   | 100   | Minimum sávszélesség (kbps-ben értelmezve logikailag)    |
| **Delay**       | 1     | Késleltetés (tízes mikrosec egységekben)                 |
| **Reliability** | 255   | Megbízhatóság (255 = 100%)                               |
| **Load**        | 1     | Terhelés (1 = minimális)                                 |
| **MTU**         | 1500  | Maximális MTU (nem számít bele a metrikába, de átadódik) |
| ==OSPF==        |       |                                                          |
| **Cost**        | 20    | Az OSPF cost (minél kisebb, annál jobb útvonal)          |
| **Metric-Type** | 1     | Külső route típusa (E1 vagy E2)                          |
| ==RIP==         |       |                                                          |
| **Hop-count**   | 2     | Hány routeren megy át az út (max érték 16)               |

|Típus|Jelentés|Viselkedés|
|---|---|---|
|**E1 (metric-type 1)**|External Type 1|Belső OSPF cost + external cost összeadódik|
|**E2 (metric-type 2)**|External Type 2|Csak external cost számít (default)|
