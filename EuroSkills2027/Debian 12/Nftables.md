## Mi az nftables

Az nftables a Linux kernel modern tűzfal keretrendszere, amely leváltja az iptables, ip6tables, arptables és ebtables eszközöket egy egységes megoldással. Egyetlen szintaxis segítségével kezelhető IPv4, IPv6, ARP és Ethernet forgalom is.  
Fő célja a teljesítmény javítása, az egyszerűbb konfiguráció és a rugalmas szabálykezelés.

### Előnyök

Egységes eszköz minden protokollhoz  
Hatékonyabb szabályfeldolgozás  
Beépített sets és maps (ipset helyett)  
Tranzakciós (atomikus) konfiguráció  
Fejlettebb debugging és tracing

---

## Architektúra (hierarchia)

nftables  
→ Tables (táblák)  
→ Chains (láncok)  
→ Rules (szabályok)  
→ Expressions (feltételek)

Kiegészítő elemek:  
Sets – több IP/port hatékony kezelése  
Maps – kulcs-érték alapú döntések

Ez a hierarchia határozza meg, hogyan halad át a csomag a tűzfalon.

---

## Address families

ip – IPv4  
ip6 – IPv6  
inet – IPv4 + IPv6 együtt (leggyakoribb)  
arp – ARP  
bridge – L2 forgalom  
netdev – korai packet feldolgozás

Az inet family előnye, hogy nem kell külön IPv4 és IPv6 ruleset.

---

## Alap parancsok
```nftables
nft list ruleset  
nft add table ip filter  
nft add chain ip filter input  
nft add rule ip filter input tcp dport 22 accept
```

Parancs struktúra:

`nft <family> <table> <chain> <rule>`

---

## Tables (táblák)

A table a chains és rules konténerje.

Példa:

```nftables
nft add table inet filter  
nft list tables  
nft delete table inet filter
```

---

## Chains (láncok)

A chain határozza meg a forgalom feldolgozásának pontját.

Legfontosabb chain típusok:  
input – bejövő forgalom  
forward – továbbított forgalom  
output – kimenő forgalom  
prerouting / postrouting – NAT műveletek

Példa chain:

```nftables
chain input {  
 type filter hook input priority 0; policy drop;  
}
```

Policy: mi történjen, ha nincs match (pl. drop)

---

## Rules (szabályok)

A rule feltételeket és akciókat tartalmaz.

Szintaxis:

```nftables
nft add rule inet filter input tcp dport 22 accept
```

### Gyakori akciók

accept – enged  
drop – eldob  
reject – visszautasít  
log – naplózás  
snat / dnat – NAT  
limit – rate limit

---

## Példa – alap firewall

```nftables
#!/usr/bin/nft -f  
flush ruleset  
  
table inet filter {  
 chain input {  
  type filter hook input priority 0; policy drop;  
  
  iif lo accept  
  ct state established,related accept  
  tcp dport 22 accept  
 }  
  
 chain forward {  
  type filter hook forward priority 0; policy drop;  
 }  
  
 chain output {  
  type filter hook output priority 0; policy accept;  
 }  
}
```

Magyarázat:  
Loopback engedélyezése  
Established kapcsolatok engedése  
SSH engedélyezése  
Minden más tiltva

---

## Connection tracking

ct state new – új kapcsolat  
ct state established – meglévő  
ct state related – kapcsolódó  
ct state invalid – hibás

Példa:

`ct state established,related accept`

Ez a legtöbb firewall alapja.

---

## Sets

A sets több IP vagy port hatékony kezelése egy szabályban.

Példa:

```nftables
set blacklist {  
 type ipv4_addr  
 elements = { 192.168.1.100, 192.168.1.101 }  
}  
  
ip saddr @blacklist drop
```
Előny:  
Gyorsabb szabályok  
Dinamikus módosítás reload nélkül

---

## Rate limiting

Segít brute force és DoS ellen.

Példa:

`tcp dport 22 limit rate 3/minute accept`

Burst kezelés:

`limit rate 100/second burst 200 packets`

---

## NAT példa

HTTP → HTTPS redirect

```nftables
table ip nat {  
 chain prerouting {  
  type nat hook prerouting priority -100;  
  tcp dport 80 redirect to :443  
 }  
}
```

---

## Haladó funkciók

DDoS védelem (meter, rate limit)  
Port scan detektálás  
JSON logolás  
QoS és traffic shaping  
IDS integráció  
Dinamikus IP listák timeout-tal

---

# Gyors összefoglaló

Az nftables a modern Linux tűzfal, amely egységes, hatékony és rugalmas szabálykezelést biztosít. A table → chain → rule modell logikus felépítést ad, míg a sets, maps és connection tracking fejlett biztonsági megoldásokat tesznek lehetővé.