A BGP Prefix Filtering az csak arról szol, hogy kontrolláljuk a BGP szomszédok közötti route forgalmat! Ki tudod választani hogy hírdessen (advertise), fogadjon (permit), vagy tagadjon (deny). A prefix-list, route-maps, és distribute-list alapján.
Miért is olyan fontos ez? Ugyebár a [[BGP]] Alapértelmezetten mindent fogad és továbbít! Csak akkor nem ha mi ezt meghatározzuk neki!

Miért használunk BGP Prefix Filtering-et?
- Megakadályozzuk a kéretlen route leak-eket
- Fejlesztjük a biztonságot és stabilitást építünk ki
- Az eszköz memódiáját és processzot-át csökkentjük azzal hogy a fölösleges routokat szűrjük

Hogyan működik a Prefix Filtering?
- Prefix-list: Specifikus IP tarományokat adunk meg
- Route-maps: Több feltételt és/vagy műveletet kombinálunk
- Distribute-list: Kicsit elavult módszer, az ACL-eken alapul

A leggyakrabban használt kombó a refix-list és a route-map kombinációja.


===A legfontosabb részben úgy működik mint az ACL, ez azt jelenti hogy a legvégén ott van a deny any!===

## Összehasonltás:

| **Szűrési módszer** | **Leírás**                                        | **Álltalános használat**               | **Pro**                        | **Kontra**                     |
| ------------------- | ------------------------------------------------- | -------------------------------------- | ------------------------------ | ------------------------------ |
| **Prefix-list**     | Matches prefixes with exact/mask length           | Filter exact routes during IN/OUT      | Lightweight, simple syntax     | Limited matching logic         |
| **Route-map**       | Applies logic to accept/deny prefixes using lists | More complex policy-based control      | Flexible, can set metrics/tags | Slightly complex configuration |
| **Distribute-list** | Legacy method using ACLs                          | Simple filtering in older IOS versions | Easy to understand             | Not as scalable                |
## Szükséges CLI parancsok (Cisco IOS)

| **Célja**                        | **Péda**                                                                         | **Leírás**                           |
| -------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------ |
| Create a Prefix-List             | `ip prefix-list BLOCK-BAD seq 5 deny 0.0.0.0/0`                                  | Deny default route                   |
| Permit Specific Prefix           | `ip prefix-list ALLOW-SUBNET seq 10 permit 192.168.10.0/24`                      | Allow one subnet                     |
| Apply Inbound Filter to Neighbor | `neighbor X.X.X.X prefix-list ALLOW-SUBNET in`                                   | Filters incoming prefixes            |
| Apply Outbound Filter            | `neighbor X.X.X.X prefix-list BLOCK-BAD out`                                     | Filters outgoing prefixes            |
| Route-Map Using Prefix-List      | `route-map RM-FILTER permit 10`  <br>`match ip address prefix-list ALLOW-SUBNET` | Match routes via prefix-list         |
| Apply Route-Map                  | `neighbor X.X.X.X route-map RM-FILTER in`                                        | Apply route-map to neighbor          |
| Show Prefix-List                 | `show ip prefix-list`                                                            | Displays all configured prefix-lists |
| Show BGP Advertised Routes       | `show ip bgp neighbors X.X.X.X advertised-routes`                                | Verifies outbound filtering          |
| Show BGP Received Routes         | `show ip bgp neighbors X.X.X.X received-routes`                                  | Verifies inbound filtering           |
| Debug BGP Filtering              | `debug ip bgp updates`                                                           | See real-time update activity        |
## Valós alkalmazása – Prefix Filtering a gyakorlatban

| **Forgatókönyv**                         | **Szűrés tipusa**       | **Leírás**                                                             |
| ---------------------------------------- | ----------------------- | ---------------------------------------------------------------------- |
| ISP Preventing Default Route Export      | Outbound Prefix-List    | Prevents sending 0.0.0.0/0 to customers                                |
| Enterprise Receiving Only Specific CIDRs | Inbound Prefix-List     | Accepts only 10.0.0.0/8 and 172.16.0.0/12 from the ISP                 |
| BGP Route Reflector Filtering Clients    | Route-Map               | Controls which prefixes are reflected to which clients                 |
| MPLS VPN Route Import Control            | Prefix-List + Route-Map | Matches and filters VPNv4 prefixes before importing into routing table |
| Cloud Network Gateway Filtering          | Inbound Filtering       | Accepts only defined public IPs from the cloud peer                    |

---

# Példa

![[Pasted image 20260224133914.png]]

A R1, R2, R3 [[eBGP]]-t használ

#### R1 konfig
```
interface lo0
	ip address 10.1.1.1 255.255.255.255

router bgp 65001
	network 10.1.1.1 mask 255.255.255.255
	neighbor 192.168.12.2 remote-as 65002
```
#### R2 konfig
```
ip prefix-list BLOCK-DEFAULT seq 5 deny 0.0.0.0/0
ip prefix-list BLOCK-DEFAULT seq 10 permit 10.0.0.0/8
ip prefix-list BLOCK-DEFAULT seq 20 permit 30.1.1.1/32

router bgp 65002
	neighbor 192.168.12.1 remote-as 65001
	neighbor 192.168.23.3 remote-as 65003
	neighbor 192.168.12.1 prefix-list BLOCK-DEFAULT in
	neighbor 192.168.23.3 prefix-list BLOCK-DEFAULT out
```
#### R3 konfig
```
interface lo0
	ip address 30.1.1.1 255.255.255.255
	
router bgp 65003
	network 30.1.1.1 mask 255.255.255.255
	neighbor 192.168.23.2 remote-as 65002
```

---

## Hibaelhárítási tippek

| **Probléma**                              | **Lehetséges oka**               | **Hibaelhárítási lépések**                            |
| ----------------------------------------- | -------------------------------- | ----------------------------------------------------- |
| Route not appearing in BGP table          | Prefix-list blocking the route   | Use `show ip prefix-list`, check `seq deny/permit`    |
| Advertised route missing at peer          | Outbound filter applied          | Verify with `show ip bgp neighbors advertised-routes` |
| Prefix-list not matching as expected      | Mask length mismatch             | Check `le` or `ge` options in prefix-list             |
| Full internet table received unexpectedly | No inbound filter                | Apply prefix-list inbound on neighbor                 |
| Filtering not working                     | Prefix-list not applied properly | Use `show run                                         |

---

# Egyszerű példák

Csak a 192.168.10.0/24-es hálózat engedélyezése:
```
ip prefix-list FILTER-OUT seq 5 permit 192.168.10.0/24
```
Minden más tiltása
```
ip prefix-list FILTER-OUT seq 10 deny 0.0.0.0/0 le 32
```

A prefix-list alkalmazása egy BGP szomszédra
```
router bgp 65001
	neighbor 10.1.1.2 prefix-list FILTER-OUT out
```

in - A bejövő routeok szűrése
out - A kimenő routeok szűrése

Egy prefix-list használata több alhálózathoz
```
ip prefix-list FILTER-IN seq 5 permit 10.0.0.0/8 ge 16 le 24
```

qe - greater or equal then *x*
le - less or equal then *x*

---

### Külömbség a prefix-list és a route-map között
| **Feature**     | **Prefix-list**                | **Route-map**                                 |
| --------------- | ------------------------------ | --------------------------------------------- |
| Purpose         | Match prefixes and masks       | Policy control using various match conditions |
| Granularity     | Limited (prefix + mask)        | High (can match AS-path, communities, etc.)   |
| Use With        | `neighbor x.x.x.x prefix-list` | `neighbor x.x.x.x route-map`                  |
| Common Use Case | Prefix filtering               | Conditional routing and advanced policies     |


---

### Autonomus System alapú tiltás és/vagy engedélyezés

```
ip as-path access-list 10 permit ^65002#
route-map FILTER-AS-PATH deny 10
	match as-path 10
```

##### Szomszédra való alkalmazás
```
router bgp 65001
	neighbor 192.0.2.2 route-map FILTER-AS-PATH in
```


---

### Ellenörzés

```
show ip prefix-list
show ip bgp neighbors x.x.x.x advertised-routes
show ip bgp neighbors x.x.x.x received-routes
```



Kis rövid videó: [https://www.youtube.com/watch?v=0cUkVM9dNPA](https://www.youtube.com/watch?v=0cUkVM9dNPA)



---

# Régebbi tananyag:

No de mi is az a prefix-list?
A prefix-list egy olyan szűrő mechanizmus, amely IP hálózatokat (prefixeket) vizsgál, és eldönti:
	elfogadjuk
	elutasítjuk

Tehát: **route filtering prefix + prefix length alapján**
Ez egy **deterministic matcher**, nem wildcardos mint egy ACL.

Prefix vs IP cím (kulcs különbség)

| Fogalom | Jelentés           |
| ------- | ------------------ |
| IP cím  | egy host           |
| prefix  | egy teljes hálózat |

Prefix = _network + mask_  
	`192.168.1.0/24`

Ez **nem egy IP**, hanem egy route.


### Prefix-list működési logika
Pontosan ACL logika, de prefixekre:

1. Top-down feldolgozás
2. Első egyezés számít
3. Ha nincs match → implicit deny
4. Sequence number határozza meg a sorrendet

Cisco syntax:
	`ip prefix-list <name> seq <num> permit|deny <prefix> [ge X] [le Y]`
Pontosan csak /24:
	`ip prefix-list TEST seq 10 permit 192.168.1.0/24`
	ge --> greater or equal
	le  --> less or equal


