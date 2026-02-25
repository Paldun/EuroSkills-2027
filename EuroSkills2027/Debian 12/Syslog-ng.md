Mi is az a SYSLOG? A Systlog az egy olyan fantasztikus protokol ami az adott hálózati vagy szervernek a logjait gyüjti össze amik akár konzol vonalon vagy akár fileban kötnének ki!


Na most mivel EuroSkills-ről van szó, így nem választhatunk operációs rendszert! CSAK [[Debian 12]] lesz elérhető számunkra.


Na most alapból a Syslog-ng elepítése nagyon egyszerű
```
──(paldun㉿kali)-[~]
└─$ sudo apt install syslog-ng
```

Nyilván mint minden linux alapú OS-en itt is rendszergazdai jogosultságokra van szükség! 
A legfontosabb dolgok. A konfig fileok!
- /etc/syslog-ng/syslog-ng.conf

20.sor a syslog-ng.conf-ban 
```syslog-ng.conf
source s_src {
	system();
	internal();
};
```


A system();  minden ami a /dev/log-ban köt ki azt kezeli a system()
A internal(); minden amit a syslog-ng generál le azt kezeli az internal()


a 132. sorban van a log{};
```syslog-ng.conf
log {
	source(s_src);
	filter(f_syslog3);
	destination(d_syslog); };
```


A f_syslog3 a 112. sorban van
```syslog-ng.conf
filter f_syslof3 {
	not facility(auth, authpriv, mail) and not filter(f_debug);
};
```

A filter-ben meg tudjuk határozni hogy mik azok amikre öszpontosítson a syslog-ng. A facility()-ben tudjuk megadni mi az amire odafigyel. Ezenkívül van egy level() aminek 0-tól 7-ig adhatunk meg értéket! Ez arra szolgál hogy milyen tipusú logot figyeljen! Csak DEBUG, vagy csak ERROR. De akár kombinálhatjuk hogy minden mást mentsen le ami NEM DEBUG, INFO,NOTICE.

Filteren belül ezeket lehet még megadni:
![[Pasted image 20260224172540.png]]

| Érték | Jelentés     | Kulcsszó |
| ----- | ------------ | -------- |
| 0     | Emergency    | emerg    |
| 1     | Alert        | alert    |
| 2     | Critical     | crit     |
| 3     | Error        | err      |
| 4     | Warning      | warn     |
| 5     | Notice       | notice   |
| 6     | Informaional | info     |
| 7     | Debug        | debug    |


A desination(d_syslog)-al határozzuk meg a file helyét! A 42. sorban van ez:
```syslog-ng.conf
destination d_syslog { file("/var/log/syslog"); };
```

. Egy nagyon fontos parancs a tesztlés során: `sudo tail -f /var/log/syslog` ezzel folyamatosan nézzük a logfile tartalmát!
Teszteléshez van még a `logger -p local0.info "My message"`

| **Numerical Code** | **Facility name** | **Facility**                             |
| ------------------ | ----------------- | ---------------------------------------- |
| 0                  | kern              | kernel messages                          |
| 1                  | user              | user-level messages                      |
| 2                  | mail              | mail system                              |
| 3                  | daemon            | system daemons                           |
| 4                  | auth              | security/authorization messages          |
| 5                  | syslog            | messages generated internally by syslogd |
| 6                  | lpr               | line printer subsystem                   |
| 7                  | news              | network news subsystem                   |
| 8                  | uucp              | UUCP subsystem                           |
| 9                  | cron              | clock daemon                             |
| 10                 | authpriv          | security/authorization messages          |
| 11                 | ftp               | FTP daemon                               |
| 12                 | ntp               | NTP subsystem                            |
| 13                 | security          | log audit                                |
| 14                 | console           | log alert                                |
| 15                 | solaris-cron      | clock daemon                             |
| 16-23              | local0..local7    | locally used facilities (local0-local7)  |

Syslog-ng újraindítás: `systemctl restart syslog-ng`

