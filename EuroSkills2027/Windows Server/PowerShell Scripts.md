A PowerShell egy objektum alapú parancssor és scripting nyelv, amely Windows rendszerek automatizálásra és menedzselésére szolgál.

Magyarázat:
- Nem csak szöveget ad vissza (mine a CMD), hanem .NET objektumokat
- Automatizáció, adminisztráció, security monitoring -> fő használat
- Modern Windows admin alap eszköz

### Objektumok és pipeline

##### Lényeg:

PowerShell parancsok objektumokat adnak vissza, amelyeket a `|` (pipeline) segítségével tovább lehet feldolgozni!

##### Magyarázat:
- `Get-Process` -> process objektumok
- pipline = output -> input másik cmdletnek
- Hatékony adatfeldolgozás

##### Példa:
```powershell
Get-Process | Where-Object CPU -gt 100
```

---
### Cmdletek felépítése

Cmdlet formátum: **Verb-Noun**

##### Példa
```powershell
Get-Process
Set-ExecutionPolicy
New-Item
```

Ez a szabcány segít kitalálni a parancsok intuitívan!

---
### WMI os OS objektumok elérése
A PowerShell képes közvetlenül az operációs rendszer objektumjait WMI segítségével.

- WMI = OS belső adatbázisa
- Lekérdezések WQL nyelven
- Processek, szolgáltatások, hardware stb.

```powershell
Get-WmiObject Win32_Process
```

---

### Event-driven monitoring
Powershell nem pollongot használ, hanem **esemény alapú monitoringot**.

- Csak akkor fut ha esemény történik
- Hatékonyabb (nem terheli a CPU-t)
- Használható: file változás, login, process inulás

---

### Register-WmiEvent
Eseményre reagáló scriptet lehet regisztrálni

- Callback fut eseménykor
- Security monitoring alap

```powershell
Register-WmiEvent -Class Win32_ProcessStartTrace
```

---

### PowerShell seurity felhasználása
PowerShell alkalmas kisebb security mnitoring feladatokra.

- File monitoring
- User activity figyelés
- Process detection
- Incident response scriptelés

---
### Preocess monitoring script
```powershell
Register-WmiEvent -Class Win32_ProcessStartTrace -Action {
    $process = $Event.SourceEventArgs.NewEvent.ProcessName
    Write-Host "Új process indult: $process"
}
```

### File change detector
```powershell
$watcher = New-Object System.IO.FileSystemWatcher
$watcher.Path = "C:\Monitor"
$watcher.IncludeSubdirectories = $true
$watcher.EnableRaisingEvents = $true

Register-ObjectEvent $watcher Changed -Action {
    Write-Host "Fájl módosult: $($Event.SourceEventArgs.FullPath)"
}
```

### User login alert script
```powershell
Register-WmiEvent -Query "SELECT * FROM Win32_NTLogEvent WHERE EventCode = '4624'" -Action {
    Write-Host "User login történt!"
}
```

### AD user audit script
```powershell
Get-ADUser -Filter * -Properties LastLogonDate |
Select-Object Name, Enabled, LastLogonDate
```