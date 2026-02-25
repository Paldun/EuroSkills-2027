Mi az az NGINX?
Ez egy HTTP/HTTPS protokollon működő www (World Wide Web) alapú weboldal szerver. Lényegében létrehozok valamilyen weboldalt akkor annak kell egy szerver amin keresztül nyilvánosságra tudom hozni a kreálmányomat!

Alapból a nginx-et feltelpítés után HTTP-n működik de ha publikusra akajuk megnyitni a wilág felé és a klienseink számára biztonságos elérést akarunk akkor nagyon fontos a HTTPS azaz a S --> security (SSL certificate használta)


Ahoz hogy legyen SSL sertificate ezt kell: [[OpenSSL]]


Miután legeneráltuk a számunkra szükséges fileokat feltelepíthetjük a nginx-et a következő paranccsal: 
```debian-12
apt install nginx -y
```


Ahoz hogy engedélyezzük a SSL-t ez kell a konfigurációs file-ba beírni:
```/etc/nginx/sites-available/default
server {
	listen               443 ssl;
	server_name          www.example.com;
	ssl_certificate      www.example.com.crt;
	ssl_certificate_key  www.example.com.key;
	ssl_protocols        TLSc1.2 TLSv1.3;
	ssl_ciphers          HIGH:!aNULL:!MD5;
}
```

