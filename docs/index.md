# Setup DNS over HTTPS (DoH) - MikroTik Router

Login to MikroTik Router, Open the Terminal, and execute the following commands.

Sebagai contoh, panduan ini menggunakan layanan DoH dari Google (8.8.8.8).

### 1. Download dan Import Root CA Bundle
Agar MikroTik bisa memverifikasi keamanan HTTPS, kita wajib mengunduh sertifikat *Root CA* terlebih dahulu dan mengimpornya ke dalam sistem.

```routeros
/tool fetch url=https://curl.se/ca/cacert.pem
/certificate import file-name=cacert.pem passphrase=""
```


### 2. Konfigurasi DNS over HTTPS

```routeros
/ip dns set servers=8.8.8.8
/ip dns set use-doh-server=https://8.8.8.8/dns-query verify-doh-cert=yes
```