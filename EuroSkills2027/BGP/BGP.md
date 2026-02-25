[[BFD Bidirectonal Forwarding Detection]]

A BGP azaz Border Gateway Protocol többnyire ISP oldalo forgalomirányító protokol. Ez hasonlít az OSPF-re, EIGRP-re, RIP-re, azonban sebesség helyett bővíthetőségre és stabilitásra törekszik!

A BGP úgynevezett AS-t azaz Autonomus Systemet használ a routerek meghaározása érdekében

BGP-nek kétféle használati módszere van:
- [[eBGP]]
- [[iBGP]]

A BGP-nek szomszédságai vannak amit peer-eknek hívunk. Ezek manuális konfigurálás után a routerek létreoznak TCP sessionokat a 179-es porton! 19 byte-nyi *keep alive* üzeneteket küldözgetnek 30 másodpercenként.


Amennyiben 2 vagy több router között ugyan azt az AS-t osztják meg [[iBGP]]-ről beszélünk (Interior Border Gateway Protocol). Amennyiben minden routeren más AS van akkor [[eBGP]]-ről beszélünk (Exterior Border Gateway Protocol)! Ugyebár a BGP AS alapján működik! Így cserélnek információkat egymás között! [[iBGP]]-t gyakran VPN tunnelek között használnak, például 2 telephely összekötésére!

Főbb külömbségek BGP alatt:
- Új routokat tanulnak [[eBGP]] peer-től akkor azt minden [[eBGP]]-nek és minden [[iBGP]]-nek továbbirányítja!
- Új routokat tanulnak egy [[iBGP]]-től akkor újrahírdeti minden [[eBGP]]-nek!