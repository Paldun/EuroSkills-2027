[[BFD Bidirectonal Forwarding Detection]] [[BGP]]


Akkor beszélünk eBGP-ről hogyha az adott routerek külömböző Autonomus System-ben vannak! Abban az esetben a konfiguráció így néz ki:

**eBGP konfig**
	R1(config)#***router bgp 100***
		R1(config-router)#***network <helyi hálózat> mask <helyi hálózat maszkja>***
		R1(config-router)#***neigbor <távoli-next-hop-cím> remote-as <távoli AS azonosító>***

Ebben az esetben nincsen olyan hogy a nem ismert next-hop címet kell megadni. Ilyen csak iBGP-ben van! 


Az external BGP (eBGP) az a bővithetőségre illetve a stabilistára összpontosít! 