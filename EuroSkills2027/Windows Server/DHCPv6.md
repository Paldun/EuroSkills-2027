A DHCPv6-nál nagyon egyszerű a konfig GUI-ban!

Ugybár 3 féle DHCPv6-raól tudunk:
- EUI64-es
- Stateless
- Statfull

A Statlessnél csak annyi a dolgunk, hogy beállítsuk Globális konfigban a DNS szervert:

![[Pasted image 20260224212552.png]]

![[Pasted image 20260224212602.png]]

Igazából csak ennyi!

---

#### Habár Statless-nél 3 kattintás volt a dolgunk attól még a Statefull-ban nem nehezebb.


Elsőnek is mint IPv4 alatt egy Sop-ot hozunk létre!
![[Pasted image 20260224212805.png]]


Elsőnek egy nevet kell megadni
![[Pasted image 20260224212929.png]]


Utána egy Scopre Prefix-et adunk meg!
![[Pasted image 20260224213015.png]]


Majd egy tiltási listát (Excluded Address)
![[Pasted image 20260224213033.png]]


Majd a legvégén ha megvagyunk mindennel akkor a végére is értünk
![[Pasted image 20260224213054.png]]
