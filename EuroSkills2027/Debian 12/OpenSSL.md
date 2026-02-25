
Az OpenSSL egy olyan fantasztikus dolog amivel saját certificatet- lehet generálni. Na most ehez szükségünk van néhány parancsra. 

Elsőnek is ez kell: ***openssl genrsa -des3 -out domain.key 2048***

	openssl  --> Ez az alap parancs. Ez mindehez kell
	genrsa  --> Ezzel meghatározom hogy rsa kulcs kell. 
	-des3  --> Ezzel meg tudom határozni azt hogy jelszavas védelem legyen a .key
	-out domain.key  --> a kimeneti file neve/helye
	2048  --> ezzel a modolus-t adom ki. 512, 1024, 2048, 4096 stb stb

Ezzel csr-t generálok le: ***openssl req -key domain.key -new -out domain.csr***

*Az a fantasztikus parancs arra jó hogy meg tudjuk határozni a cégnek azaz Organization-nak az információit Ilyen a Company Name, Common Name stb stb.* 

	openssl  --> alap parancs
	req  --> request rövidítése (kérvényezem a cég adataival a hitelesítést)
	-key domain.key  --> A kulcs amit legeneráltam elsőnek
	-new  --> teljesen új scr-t hozok létre
	-out domain.csr  --> ez tartalmazza a cég adatait

Ezt le lehet egyszerűsíteni egy parancsra:
	***openssl req -newkey rsa:2048 -keyout domain.key -out domain.csr***

	openssl  --> Alap parancs
	req  --> request rövidítése (A .scr miatt)
	-newkey  --> Ezzel meghatározom hogy új kulcsot generáljon (privát)
	rsa:2048  --> A modolusz 2048
	-keyout domain.key --> Kimeneti file neve
	-out domain.csr  --> a scr file neve


Van még egy ugyan ilyen parancs ami arra szolgál hogy a 2 tanusítványt azt nem lejelszavazva generáljuk le!
	***openssl req -newkey rsa:2048 -noenc -keyout domain.key -out domain.csr***

	openssl  --> szoki parancs
	req  --> A szoki request rövidítés
	-newkey  --> új kulcs
	rsa:2048  --> modolusz mérete (2048)
	-noenc  --> Nem kell titkosítás (pass phase)
	-keyout domain.key  --> Kimeneti file neve (.key)
	-out domain.csr  --> Kimeneti kulcs neve (.csr)



==Certificate generálás==
Most hogy megvagyunk az előkészületekkel, lefuttathatjuk ezt a parancsot:
	***openssl x509 -signkey domain.key -in domain.csr -req -days 365 -out domain.crt***

	openssl  --> szoki parancs
	x509  --> A asszimetrikus titkosítás
	-singkey domain.key  --> a meglévő privátkulcs-csal titkosítunk
	-in domain.csr  --> a meglévő organization adatai
	-req  --> Kérvényezzük a cert-et
	-days 365  --> mennyi ideig érvényes a cert
	-out domain.crt  --> Kimeneti certificate neve (.crt)


Ehez a csert generáláshoz nem kell .csr file:
	***openssl req -key domain.key -new -x509 -days 365 -out domain.crt***

Ehez kell a privát kulcs is!

	openssl  --> szoki
	req  --> kérvényezünk
	-key domain.key  --> a legenerált privátkulcs
	-new  --> újat akarunk létrehozni
	-x509  --> miylen titkosítással (asszimetrikus)
	-days 365  --> Meddig érvényes
	-out domain.crt  --> a cert kiementi neve (.crt)


Ha nincsen sem privát sem pedig crt fileunk akkor ezzel a pranncsal le lehet generálni mindent:
	***openssl req -newkey rsa:2048 -keyout domain.key -x509 -days 365 -out domain.crt***

	openssl  --> szoki :D
	req  --> kérelmezés
	-newkey  --> létrehozunk egy teljesen új privát kulcsot
	rsa:2048  --> modolus
	-keyout domain.key  --> hová mentem az új kulcsot
	-x509  --> asszimetrikus titkosítás
	-days 365  --> meddig érvényes a cert
	-out domain.crt  --> a crt file neve


==CA generálás==
Ezzel a paranncsal tudunk CA tanusítványt generálni:
	***openssl req -x509 -sha256 -days 1825 -newkey rsa:2048 -keyout rootCA.key -out rootCA.crt***

	openssl  --> csak a szoki
	req  --> kérvényezés
	-x509  --> asszimetrikus titkusítás
	-sha256  --> szimterkus titkosítás a crt-hez
	-days 1825  --> CA érvényessége
	-newkay rsa:2048  --> key modolusa
	-keyout rootCA.key  --> kimeneti név (.key)
	-out rootCA.crt  --> kimeneti név (.crt)

