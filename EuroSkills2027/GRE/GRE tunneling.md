A GRE (Generic Routig Encapculation) lényegében 2 router között egy alagútat hoz létre ahol a 2 felhasználó (P2P) vagy 2 hálózat (S2S) tud komunikálni!

A konfiguráció nagyon egyszerű!

```cisco-router-R1
R1(config)# interface Tunnel1
R1(config-if)# ip address <ip> <mask>
R1(config-if)#tunnel source <kimenő/publikus interfész vagy ip cím>
R1(config-if)#tunnel desination <másik router publikus ip címe>
```


```cisco-router-R2
R2(config)# interface Tunnel1
R2(config-if)# ip address <ip> <mask>
R2(config-if)#tunnel source <kimenő/publikus interfész vagy ip cím>
R2(config-if)#tunnel desination <másik router publikus ip címe>
```


Nagyon fontos! Ezzel nem egy full titkosított alagútat hoztunk létre! Ahoz hogy titkosított legyen ez az eggyik lehetőség: [[IKEv1 GRE over IPSec]]![[IKEv1 GRE over IPSec]]
