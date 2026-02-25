Az egész [[BGP]] itt!
Ez [[eBGP]]-t itt találod!
Az [[iBGP]]-t itt találod!


Mire is jó a BFD?
	A BFD azaz Bidirectonal Forwarding Detection az egy olyan protokol ami folyamatosan küldözgeti a hello üzeneteket a routerek között (konfigurációtól függ). Na most a BFD-t leht használni OSPF-ben is és BGP-ben is. Ennek az az előnye hogy az OSPF-nek kb 40 másodperc kell ahoz hogy rájöjjön hogy nem lézetik az az utvonal (mert meghalt a kábel) de ha implementáljuk a BFD-t akkor küldözgetni fog kis üzeneteket oda-vissza. Ezt tudjuk kezelni milyen gyakorisággal küldözgesse. Illetve meg tudjuk határozni az OSPF-nek hogy támaszkodjuk a BFD protokollra. Szóval ha a BFD kapcsolat megszünik akkor tudja tájékoztatni az OSPF-et hogy nem kell várakoznia mert nem él a kapcsolat és keressen új utvonalat. És nem csak OSPF, GBP-n lehet használni hanem STATIC routra, HSRP, EIGRP-re is.


---

![[Pasted image 20260223132417.png]]

---

![[Pasted image 20260223144106.png]]

R1#***sh ip ospf neigbor***

| Neigbor ID | Pri | State    | Ded Time | Address  | Interface          |
| ---------- | --- | -------- | -------- | -------- | ------------------ |
| 2.2.2.2    | 1   | FULL/BDR | 00:00:34 | 10.1.1.2 | GigabitEthernet0/0 |

R1#***sh ip ospf int***
...
	Timer intervals configured, Hello 10, **Dead 40**, Wait 40, Retransmit 5
---

R2(config)#***int g0/0***
	R2(config-if)#***shutdown***


Ezzel mimikáljuk hogy mi van akkor ha megszakad a kapcsolat. Na most kell várnunk 40 mp-t hogy észrevegye a R1 hogy nem él már az a kapcsolat.

R2(config)#***int g0/0***
	R2(config-if)#***no shutdown***


---


R1(config)#***int g0/0***
	R1(config-if)#***bfd interval <50-9999> min_rx <50-9999> multiplier <3-50>***
		50-9999 --> Millisecounds

R2#**show bfd neigbors**
	Üresnek kell lennie mivel nem adtunk meg neigbor-t

R1(config)#***router ospf 1***
	R1(config-router)#***bfd all-interfaces***  <-- Minden interfészre engedélyezem!
R1#***show bfd neigbors***

| NeighAddr | LD/RD | RH/RS | State | Int   |
| --------- | ----- | ----- | ----- | ----- |
| 10.1.1.2  | 0/0   | Down  | Down  | Gi0/0 |

R1(config)#***int g0/2***
	R1(config-if)#***ip ospf bfd disable***  <-- Ezzek kikapcsolom az adott interfészen a bfd-t


R2(config)#***int g0/0***
	R1(config-if)#***ip ospf bfd*** <-- Speciffikusan megadom melyin terfészen legyen bfd
R2#***show bfd neigbors***

| NeighAddr | LD/RD | RH/RS | State | Int   |
| --------- | ----- | ----- | ----- | ----- |
| 10.1.1.1  | 1/1   | UP    | UP    | Gi0/0 |


---

# GBP

R1(config)#router gbp <AS>
	R1(config-router)#neigbor <ip-address> fall-over bfd

R1(config)#int g0/0
	R1(config-if)#bfd interval <50-9999> min_rx <50-9999> multiplier <3-50>