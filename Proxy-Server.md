-> Instalasi Squid Proxy

apt-get install squid

-> Konfigurasi Squid Proxy

nano /etc/squid/squid.conf

Lalu tekan ctrl+w terus ketikan cache_mgr lalu ubah cache_mgr menjadi nama domain Lalu tekan ctrl+w terus ketikan visible_hostname lalu ubah visible_hostname menjadi nama domain`

Lalu tekan ctrl+w terus ketikan cache_dir ufs /var lalu hapus tanda #

Lalu tekan ctrl+w terus ketikan cache_mem lalu ubah cache_mem 512 mb

Lalu tekan ctrl+w terus ketikan http_access deny all lalu hapus tanda #

Lalu tekan ctrl+w terus ketikan acl CONNECT lalu tambhakan dibawahnya

acl local src 192.168.5.0/24 -> (sesuaikan dengan IP Server Network Anda)

      `acl blokir dstdomain "/etc/squid/blokir"`

      `acl blokkey url_regex -i "/etc/squid/kata.txt"`

      `http_access deny blokir`

      `http_access deny blokkey`

      `http_access allow local`
Sesudah itu save konfigurasinya dengan ctrl+x y Enter

-> Lalu Masuk Ke direktori Home Buat Sebuah File Text Untuk Membuat List Situs Yang Ingin Diblokir

nano /home/namauser/

Lalu Buat File Dengan Perintah nano kata.txt

Lalu isikan situs yang ingin diblokir

www.google.com

      `www.facebook.com`

      `www.detik.com`
Sesudah itu save konfigurasinya dengan ctrl+x y Enter

-> Restart Service Squid Proxy

/etc/init.d/squid restart

-> Setting Browser

Buka browsernya lalu ke setting Proxy -> pilih yang manual configuration lalu masukan IP Server dan Port Squid Proxy nya

Contoh IP Server 192.168.5.5 Port 3128

Sesudah disetting coba buka situs yang tadi telah diblokir diserver apakah terblokir atau tidak.