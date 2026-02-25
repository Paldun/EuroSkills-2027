Mi is az az NTFS? Az NTFS azaz New Technology File System az mára egy sztandard forma a Microsoft Windows-nak. Lényegében lecseréltük a régi FAT-ot (File Allocation Table). Habár néhány helyen még használjuk a FAT32-őt például a pendriveok esetében!

Miért is jó nekünk az NTFS? Mivel mára már úgynevezett Master File Table-t (MFT) használ. Ez egy nagyon fontos dolug ugyanis ez az MFT kezeli a merevlemezen lévő összes File-t Mappát. Ez egy rendszergazdának azért fontos ugyanis így már részletesen meg tudjuk határozni milyen jogosultságokat adunk egy adott felhasználónak/felhasználóknak!

5 fontos dolgot tudunk beállítani:
- Full Control
- Modify
- Read & Execute
- Read
- Write

***Full Control*** --> A felhasználó hozzáadni, mozgatni, törölni, szerkeszteni tudja a fájlokat és mappákat.
***Modify*** --> A felhasználó a fájl vagy mappát tudja megtekinteni, szerkeszteni a fájl és fájl tulajdonságokat. Ezzel együtt tud hozzáadni, törölni.
***Read & Execute*** --> A felhasználó tudja futtatni a futtatható fájlokat, beleértve a szkripteket is!
***Read*** -->A felhasználó meg tudja nézni a fájl tartalmát és tudja kezelni a file tulajdonságait!
***Write*** -->A felhasználó tudja szerkeszteni a meglévő fileokat és akár hozzá tud ani újat is!