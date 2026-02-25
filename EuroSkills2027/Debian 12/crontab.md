Mi az a Crontab?
A crontab egy nagyon fontos Linux automatizáció során!
Lényegében a crontab az egy alapszintű dolog. Amire a legtöbben használják hogy egy meglévő linux script futtatása bizonyos időközönként!

![[Pasted image 20260225000008.png]]

A syntax-isa:
```crontab
* * * * * <command>
  VAGY
* * * * * <a/script/elérési/útja>
```


|        | 1st    | 2nd   | 3rd      | 4th   | 5th      |
| ------ | ------ | ----- | -------- | ----- | -------- |
|        | *      | *     | *        | *     | *        |
| ID     | Minute | Hour  | Day-Date | Month | Day Name |
| Values | 0-59   | 0 -23 | 1-31     | 1-12  | 0-6      |

![[Pasted image 20260225000416.png]]