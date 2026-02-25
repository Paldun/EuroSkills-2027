#### Szolgáltatások
- [[Syslog-ng]]
- [[Nftables]]
- [[crontab]]
- [[NGINX - SSL]]
- [[OpenSSL]]

---
### 1. Alap rendszerinformációk

**Cél:** rendszer állapotának gyors felmérése (versenyen első lépés)

```linux
hostnamectl  
uname -a  
cat /etc/os-release  
uptime  
whoami  
id
```

Magyarázat

- hostnamectl: hostnév és rendszer info
- uname -a: kernel verzió
- os-release: disztribúció verzió
- id: user UID, GID, csoportok (permission hibákhoz fontos)

---

### 2. Fájl- és könyvtárkezelés

```linux
pwd  
ls -lah  
cd  
tree  
cp -r  
mv  
rm -rf  
mkdir -p  
find / -name file.txt  
locate file.txt
```

Magyarázat

- ls -lah: jogosultságok + méret + rejtett fájlok
- mkdir -p: teljes útvonal létrehozása
- find: versenyen kritikus (config keresés)
- locate: gyors, de adatbázis kell (updatedb)

Példa
```linux
find /etc -name sshd_config
```

---

### 3. Jogosultságok és ownership

```linux
chmod 755 file  
chmod +x script.sh  
chown user:group file  
stat file  
umask
```

Magyarázat

- chmod: permission módosítás
- chown: tulajdonos csere
- stat: részletes metaadat (versenyen hibakeresés)

Példa

```linux
chmod 640 /etc/shadow
```

---

### 4. Szövegfeldolgozás (nagyon fontos versenyen)

```linux
cat  
less  
head  
tail -f  
grep  
cut  
awk  
sed  
sort  
uniq  
wc -l
```

Magyarázat

- grep: log elemzés alapja
- awk: mező feldolgozás
- sed: inline módosítás
- tail -f: log monitorozás

Példa

```linux
grep "Failed password" /var/log/auth.log
```

---

### 5. Csomagkezelés (APT)

```linux
apt update  
apt upgrade  
apt install nginx  
apt remove nginx  
apt purge nginx  
apt search nginx  
dpkg -l  
dpkg -i file.deb
```

Verseny tipp

- apt purge törli configot is
- dpkg -i offline telepítéshez

---

### 6. Szolgáltatások kezelése (systemd)

```linux
systemctl status nginx  
systemctl start nginx  
systemctl stop nginx  
systemctl restart nginx  
systemctl enable nginx  
systemctl disable nginx  
journalctl -xe  
journalctl -u nginx
```

Magyarázat

- journalctl: logok systemd szolgáltatásokhoz
- enable: bootkor indul

Verseny tipp

```linux
systemctl list-units --type=service
```

---

### 7. Felhasználó- és csoportkezelés

```linux
useradd user  
passwd user  
usermod -aG sudo user  
groupadd group  
deluser user
```

Fontos fájlok

```linux
/etc/passwd  
/etc/shadow  
/etc/group
```

Verseny tipp

- sudo jog ellenőrzés: groups user

---

### 8. Hálózatkezelés

```linux
ip a  
ip r  
ss -tulnp  
ping  
traceroute  
dig  
curl  
wget
```

Magyarázat

- ss: port ellenőrzés (netstat helyett)
- dig: DNS hibakeresés
- curl: API teszt

Példa

```linux
ss -tulnp | grep 80
```

---

### 9. Firewall (nftables / ufw)

Debian 12 alap: nftables

```linux
nft list ruleset  
nft add rule inet filter input tcp dport 22 accept
```

Egyszerűbb alternatíva

```linux
ufw allow 22  
ufw enable
```

---

### 10. Disk és filesystem kezelés

```linux
lsblk  
df -h  
du -sh  
mount  
umount  
blkid  
fdisk -l
```

Verseny tipp

- df -h: tárhely gyors ellenőrzés
- lsblk: partíciók áttekintése

---

### 11. Folyamatkezelés

```linux
ps aux  
top  
htop  
kill  
kill -9  
nice  
renice
```
Példa

```linux
ps aux | grep nginx
```

---

### 12. SSH és távoli elérés

```linux
ssh user@ip  
scp file user@ip:/tmp  
rsync -avz file user@ip:/tmp
```

Verseny tipp

- rsync gyors és inkrementális
- ssh key login fontos lehet

---

### 13. Logok (hibakeresés kulcsa)

Fontos log helyek

```linux
/var/log/syslog  
/var/log/auth.log  
/var/log/kern.log  
/var/log/nginx/
```

Példa

```linux
tail -f /var/log/syslog
```

---

### 14. Archívum és tömörítés

```linux
tar -czf file.tar.gz dir  
tar -xzf file.tar.gz  
zip -r file.zip dir  
unzip file.zip
```

---

### 15. Versenyen különösen hasznos parancsok

Gyors hibakeresés

```linux
history  
watch -n1 command  
time command
```

Permission audit

```linux
find / -perm -4000
```

Nagy fájlok keresése

```linux
find / -size +500M
```

Nyitott fájlok

```linux
lsof
```

Boot problémák

```linux
systemctl --failed  
dmesg
```

---

### 16. Bash és shell alapok (gyakori verseny feladat)

```linux
echo $PATH  
export VAR=value  
alias ll="ls -lah"
```

Egyszerű script példa

```linux
#!/bin/bash  
for i in {1..5}  
do  
 echo $i  
done
```

---

## Összegzés (verseny fókusz)

A Debian versenyen a legfontosabb készségek:

- gyors log elemzés
- systemd hibakeresés
- hálózati portok és szolgáltatások ellenőrzése
- permission hibák javítása
- csomagkezelés és config fájlok megtalálása
- shell és szövegfeldolgozás (grep, awk, sed)
