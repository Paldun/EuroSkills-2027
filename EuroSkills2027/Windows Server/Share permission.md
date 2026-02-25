Mi az a Share permission azaz a megosztási jogolsultságok! Ugybár egy sima Windows esetén is meg tudjuk osztani a fileokat vagy mappákat egy adott csoport/felhasználó számára hálózaton belül! Nem fontos de egy nagyobb válalat esetében ahol [[Windows Server]]-t használnak ott a [[Active Directory Domain Services]] segítségével.

![[Pasted image 20260224221030.png]]
![[Pasted image 20260224221107.png]]

Milyen Share permissionok vannak? Mint beszéltük a [[NTFS Permission]]-ben itt is hasonló jogosultságok vannak!
- Read --> A felhasználók látják a fileokat és almappákat, tudják olvasni a fileokat és futtatnai programokat. Alapértelmezetten ez mindenkinek meg van adva!
- Change --> Ezzel lényegében minden szerkesztési jogosultsága megvan a felhasználónak! Tud törölni, létrehozni mappákat létrehozni, futtatni, szerkeszteni fileok tartalmát! Ez nem alapértelmezett jogosultság
- Full Control --> Mindenre képes a felhasználó, ez magába foglalja a Read és Change jogosultságokat!

![[Pasted image 20260224221850.png]]
![[Pasted image 20260224221857.png]]
![[Pasted image 20260224221907.png]]
![[Pasted image 20260224221919.png]]

### Kulcsfontosságú külömbségek
| **Feature**                   | **Share Permissions**                              | **NTFS Permissions**                                  |
| ----------------------------- | -------------------------------------------------- | ----------------------------------------------------- |
| **Ease of Management**        | Easy to apple and manage                           | More granular control of folder and contents          |
| **File System Compatibility** | Works with both NTFS and FAT or FAT32 file systems | Available for NTFS file systems only                  |
| **Connection Restrictions**   | Can limit concurrent connections                   | Cannot limit connections                              |
| **Configuration Location**    | Advanced Sharing > Permissions                     | File/Folder Properties > Security tab                 |
| **Scope of Access Control**   | Regulates remote network access only               | Secures both local and remote access                  |
| **Local Access Impact**       | Does not affect local access                       | Controls local and remote access                      |
| **Security Coverage**         | Limited to networked environments                  | Secures both local and remote access                  |
| **Complementary Use**         | Requires NTFS permissions for full protection      | Functions independently but enhances overall security |
