[[BFD Bidirectonal Forwarding Detection]] [[BGP]]


Akkor beszélünk iBGP-ről hogyha ugyan azt az Autonomus System azonosítót osztják meg a routerek egymás között! Úgy tudunk az iBGP-re tekinteni mint egy Autópálya. Olyan helyezt biztosít a csomagok számára, hogy gyorsan elérhesség a céljukat! A legfontosabb iBGP alatt hogyha feltételezzük van 3 router. A, B és C. Akkor az A router a B router felé továbbküldheti azt az információt amit az A router ad. DE a B router az az információt nem küldhet tovább a C routernek!


Az iBGP-nek van egy nagyon fontos szabálya! Ez a iBGP split-horizon
	Egy iBGP router nem hirdet tovább iBGP-n tanult route-ot más iBGP peernek.

Ez azt jelenti hogy egy AS-en belül full-mesh kéne! Ez azt jelenti hogy minden router minden routerrel kéne peerel-ni. 

3 router --> 3 peer
10 router --> 45 peer
100 router --> 4950 peer

Emögött a matek az ez: n(n-1)/2


Ennek van megoldása! Van 2 módszer a RR (Route Reflector) illetve a Confideration
	RR (Route Reflection):
		Van egy RR
		RR kliensek fel reflektálja az iBGP routo-kat
		Nem kell full mesh
			*RR forgalmak:
				Route Reflector
				RR client
				Cluster ID
				Originator ID*
	Confederation nagy ISP hálózatoknál
		AS kisebb al-AS-ekre bontva
		Belső eBGP-szerű működés
		Kifelé csak egy AS látszódik

Alap iBGP peer
	R1(config)#router bgp 100
		neigbor 1.1.1.2 remote-as 100
	R2(config)#router bgp 100
		neigbor 2.2.2.2 remote-as 100
		neigbor 2.2.2.2 update-source loopback0
		neigbor 2.2.2.2 next-hop-self

Hasznos show parancsok:
	show ip bgp summary
	show ip bgp
	show ip bgp neigbors
	show ip route bgp
	show ip bgp 10.0.0.0