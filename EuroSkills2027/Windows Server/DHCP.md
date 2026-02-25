[[Windows Server]]. Már megint itt! Ugye mire jó nekünk a Windows Server? Hát sokmindenre. Hogyha egyszerűsíteni akajuk az életünket akkor nem teljesen csak ha nem értünk a [[Debian 12]]-höz vagy az Ubuntuhoz. 


Mire van szükségem:
- Elsősoban (habár ez opcionális) egy LAN hálókártya felcímezve egy IPv4-es címmel
- DHCP szolgáltatás telepítése 
	- `Install-WindowsFeatire DHCP -IncludeManagementTools`
- DHCP Scope-ra
```powershell
	Add-DhcpServerv4Scope -Name "<ScopeNeve>" -StartRange <kezdő ip cím>
	-EndRange <végző ip cím> -SubnetMask <alhálózati cím> -State Active
```
- DHCP Router, DNS konfig
```powershell
	Set-DhcpServerv4OptionValue -ScopeId <hálózati cím>
	-Router <alapértelmezett átjáró címe> -DnsServer <dns server címe>
	-DnsDomain <dns domain neve>
```
- Lekérdezés
```powershell
	Get-DhcpServerv4Scope
	Get-DhcpServerv4OptionValue
```