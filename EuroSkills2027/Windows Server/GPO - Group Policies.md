
WorldSkills 2027 - GPO követelmények

# 1. Meghajtók automatikus csatolása (Drive Maps)

Ez **Group Policy Preferences → Drive Maps**, nem klasszikus policy.

## Előfeltétel (FONTOS)

A mappák legyenek megosztva:

```
C:\Fileserver\HR  
C:\Fileserver\IT  
C:\Team1
```

Megosztási példák:

```
\\SHA-FS-1\HR  
\\SHA-FS-1\IT  
\\SHA-FS-1\Team1
```

Jogosultság:

- Share: adott csoport
- NTFS: adott csoport

---

## GPO létrehozása

```
GPMC → Create GPO → "GPO-DriveMaps"
```
Linkeld arra az OU-ra, ahol a userek vannak.

---

## HR meghajtó

```
User Configuration  
 → Preferences  
   → Windows Settings  
     → Drive Maps
```

New → Mapped Drive

**General**

```
Action: Create  
Location: \\SHA-FS-1\HR  
Label: HR  
Drive letter: H:
```
**Common → Item-level targeting**

```
New Item → Security Group  
Group: brp_hr
```

---

## IT meghajtó

```
Location: \\SHA-FS-1\IT  
Drive: I:  
Targeting: brp_it
```

---

## Team1 meghajtó

```
Location: \\SHA-FS-1\Team1  
Drive: T:  
Targeting: brp_team1
```

---

# Vizsgatrükk

Item-level targeting kötelező → különben mindenki megkapja.

---

# 2. Háttérkép beállítása

## Fontos

A wallpaper legyen **megosztva**:

```
\\SHA-DC-1\Wallpapers\wall.jpg
```

Ne lokális path legyen → GPO nem fog működni.

---

## Policy

```
User Configuration  
 → Policies  
   → Administrative Templates  
     → Desktop  
       → Desktop  
         → Desktop Wallpaper
```

Beállítás:

```
Enabled  
Wallpaper name: \\SHA-DC-1\Wallpapers\wall.jpg  
Wallpaper style: Fill
```

---

# 3. Domain userek belépésének engedélyezése a DC-re

Ez **User Rights Assignment**.

Alapból csak:

- Administrators
- Domain Admins

---

## Policy

```
Computer Configuration  
 → Policies  
   → Windows Settings  
     → Security Settings  
       → Local Policies  
         → User Rights Assignment
```

Nyisd meg:

```
Allow log on locally
```

Add hozzá:

```
Domain Users
```

---

# Fontos WorldSkills megjegyzés

Sokszor a feladat inkább ezt akarja:

```
Allow log on through Remote Desktop Services
```

Ezért ellenőrizd a feladatot:

- ha fizikai login → Allow log on locally
- ha RDP → Allow log on through RDS

---

# Gyors ellenőrzés (vizsgán kötelező)

Kliensen:

```
gpupdate /force
```

Majd:

```
gpresult /r
```

Drive:

```
net use
```