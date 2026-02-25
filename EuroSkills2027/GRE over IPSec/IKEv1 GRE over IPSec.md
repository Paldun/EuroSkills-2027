
[[GRE tunneling]]

Miért is jó nekünk a IPSec?
	Data authentication  --> Adat titkosítást végez
	Data integrity  --> Amit elküldünk az megérkezik
	Data confidentialy  --> Csak a foadó tudja decyp-tleni az üzenetet
	Replay Protection  --> Biztosítja hogy nincsen upla üzenet

Lépések amiket meg kell valósítani:
	1. lépés: határozzunk meg egy ISAKMP policy-t
	2. lépés: hozzunk létre egy előre megosztott kulcsot
	3. lépés: konfiguráljunk egy transform-set-et ami titkosítja az adatokat
	4. lépés: hozzunk létre egy IPSec profilt
	5. lépés: Adjuk hozzá a GRE tunnelhez

![[Pasted image 20260223123141.png]]

R1 (Hawaii):
	Hawaii(config)#***crypto isakmp policy 10***  <-- A 10-es helyett lehet bármi
		Hawaii(config-isakmp)#***encryption aes***  <-- Lehet még DES, 3DES, AES
		Hawaii(config-isakmp)#***authentication pre-share***  <-- Mi alapján hielesítünk
	Hawaii(config)#***crypto isakmp key 0 testjelszo address 20.20.20.6***
	Hawaii(config)#***crypto ipsec transform-set TRANS_IPSEC_GRE esp-aes esp-sha-hmac***
	Hawaii(config)#crypto ipsec profile IPSEC_GRE
		Hawaii(ipsec-profile)#set transform-set TRANS_IPSEC_GRE
		Hawaii(ipsec-profile)#exit
	Hawaii(config)#int tunnel 1
		Hawaii(config-if)#tunnel prtection ipsec profile IPSEC_GRE


R2 (San_Diego):
	San_Diego(config)#***crypto isakmp policy 10***  <-- A 10-es helyett lehet bármi
		San_Diego(config-isakmp)#***encryption aes***  <-- Lehet még DES, 3DES, AES
		San_Diego(config-isakmp)#***authentication pre-share***  <-- Mi alapján hielesítünk
	San_Diego(config)#***crypto isakmp key 0 testjelszo address 20.20.20.1***
	San_Diego(config)#***crypto ipsec transform-set TRANS_IPSEC_GRE esp-aes esp-sha-hmac***
	San_Diego(config)#***crypto ipsec profile IPSEC_GRE***
		San_Diego(ipsec-profile)#***set transform-set TRANS_IPSEC_GRE***
		San_Diego(ipsec-profile)#***exit***
	San_Diego(config)#***int tunnel 1***
		San_Diego(config-if)#***tunnel prtection ipsec profile IPSEC_GRE***

Egyéb parancsok:
	Hawaii#show crypto ipsec sa peet 20.20.20.6
			#pkts encaps: 29
			#pkts decaps: 29



---



Küldött tananyag:
1. Configure the PSK Keyring
2. Configure the ISAKMP Policy
3. Configure the ISAKMP Profile
4. Configure the IPSec Proposal
5. Configure the IPSec Profile
6. Configure the VTI tunnel using GRE over IPSec encapsulation
7. Configure routing via the tunnel

PSK keyring:
	crypto  keyring <keyring-name>
		pre-shared-key address <ip> key <psk>

ISAKMP Policy:
	crypto isakmp policy <priority-number>
		authentication pre-shared
		encryption <encryption-algorithm>
		hash <integrity-algorithm>
		group <dh-group>
		lifetime <seconds>

ISAKMP Profile:
	crypto isakmp profile <isakmp-profile-name>
		match identity address <ip>
		keyring <keyring-name>

IPSec Proposal (IPSEC Transform Set):
	crypto ipsec transform-set <ts-name> <encryption-algorithm> <integrity-algorihm>
		mode transport

IPSEC Profile:
	crypto ipsec profile <ipsec-profile-name>
		set transform-set <ts-name>
		set security-association lifetime seconds <seconds>
		set isakmp-profile <isakmp-profile-name>

Tunnel apply IPSec:
	interface Tunnel <id>
		tunnel mode gre ip
		tunnel source <wan-interface>
		tunnel destination <remote-peer-ip>
		tunnel protection profile ipsec <ipsec-profile-name>
		ip address <ip> <mask>
		no shutdown


Routing (EIGRP):
	router eigrp <as-number>
		no auto-summary
		network <tunnel-subnet> <tunnel-mask>
		nework <lan-subnet> <lan-mask>

Routing (OSPF):
	router ospf <process-id>

	interface tunnel <id>
		ip ospf  <process-id> area <area-id>
		ip ospf network point-to-point