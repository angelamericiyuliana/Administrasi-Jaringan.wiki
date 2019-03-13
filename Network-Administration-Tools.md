
# Network Administration Tools

ubuntu Server 16.04
Instalasi ubuntu server 16.04
Persyaratan Sistem untuk spesifikasi hardware yang dibutuhkan, Ubuntu 16.04 mendukung tiga arsitektur besar: Intel x86, AMD64 dan ARM. Tabel di bawah ini daftar direkomendasikan spesifikasi hardware. Tergantung pada kebutuhan Anda. semakin tinggi spesifikasinya semakin baik performnya.

# Langkah-langkah installasi Ubuntu Server 16.04

Langkah pertama adalah memasukan DVD installer Ubuntu Server 16.04 kedalam komputer. Ubah setting bios anda supaya prioritas device boot memilih DVD lebih dulu dibandingkan harddisk. Apabila anda menggunakan VM, anda bisa menggunakan file iso yang sudah anda unduh tanpa harus menuliskan terlebih dahulu ke DVD. Beberapa sistem virtualisasi memiliki opsi tambahan untuk mengaktifkan file ISO yang sudah anda pilih agar dimount oleh VM.

Pilihan Instalasi
Memilih Bahasa Menu Instalasi Setelah komputer anda boot ke DVD installer Ubuntu Server menu pertama yang akan muncul adalah pilihan bahasa menu instalasi. Kita akan menggunakan bahasa Inggris untuk tutorial ini.
Pilihan Lokasi Menu selanjutnya adalah pemilihan lokasi. Karena Indonesia tidak ada di daftar utama saya akan memilih Other - Asia - indonesia
Locale Pilihan berikutnya adalah Locale. Saya akan menggunakan locale English (US).
Konfigurasi Keyboard Menu berikutnya meminta kita untuk mengkonfigurasi keyboard. Kita meminta installer Ubuntu untuk tidak mendeteksi Keyboard yang kita gunakan dengan memilih No. 6.Deteksi Hardware Installer ubuntu melakukan deteksi hardware
Konfigurasi Hostname Sekarang kita akan mengkonfigurasi hostname untuk server Ubuntu kita. Anda bisa memasukkan nama yang akan anda gunakan untuk server ini.
Memasukkan Informasi User Sekarang kita akan memasukkan informasi user pertama di server Ubuntu kita. User pertama ini adalah akan memiliki akses setara root lewat sudo. User ini bisa melakukan command apapun lewat sudo. 9. Nama Lengkap Pengguna
Username
Password Masukkan username yang akan anda gunakan. Anda bisa menggunakan username admin / administrator atau user lain.
Konfirmasi Password
Enkripsi Direktori Home
Konfigurasi Timezone
Partisi Untuk partisi disk kita akan menggunakan seluruh disk yang dibantu oleh installer (guided) dan menggunakan LVM. Pilih Guided – Use entire disk and set up LVM -Pilih disk yang akan dipartisi.-yes-Masukkan space disk yang ingin anda gunakan untuk instalasi ini, saya menggunakan seluruh disk. Anda bisa memilih untuk menggunakan ukuran lebih kecil dari ukuran total disk anda jika dibutuhkan.- Yes
Konfigurasi Proxy
Log instalasi
Konfigurasi Update
Memilih Software Yang Akan Di Install Anda bisa memilih berbagai macam group paket server untuk di install di server ini. Di tutorial ini kita hanya akan melakukan instalasi standard system utilities dan OpenSSH Server
Instalasi Boot Loader
Instalasi Selesai Instalasi selesai, keluarkan DVD installer Ubuntu Server atau unmount ISO dari VM Ubuntu Server anda. Pilih continue. installer akan melakukan kegiatan bersih-bersih file installer sebelum reboot.
Menu Boot Loader Komputer akan boot dari harddisk setelah DVD / iso kita unmount. Anda bisa membiarkan menu boot loader untuk memilih opsi default.
Login Prompt Ubuntu Server 16.04
Updating installasi dan Pemeriksaan service
Untuk Update package gunakan printah apt-get update

 Pages 4
Find a Page…

#PRINSIP KERJA DNS
Prinsip kerja DNS adalah dengan pendelegasian setiap name server. Setiap name server mengikuti hierarki penamaan DNS tersebut.Misalnya untuk alamat station.arc.itb.ac.id kurang lebih langkah yang dilakukan adalah seperti ini:

Diperlukan nameserver, untuk root server, top level domain (.id), name server academic (.ac.id), name server itb(.itb.ac.id) dan name server arc (.arc.itb.ac.id). Untuk menemukan alamat IP dari station.arc.itb.ac.id ,

Pertama-tama komputer client akan menanyakan pada local name servernya.
Pada local name server akan menanyakan station.arc.itb.ac.id pada root server, biasanya tipe alamat server ini sudah diketahui name server. Karena alamatnya memang cenderung sudah fixed, maka disebut tipe hint (cache). Pada instalasi program name sever biasanya langsung didapatkan data root server ini (kalau tidak salah ada 13 root server di dunia).
Root server akan menjawab bahwa, domain .id sudah ia delegasikan pada name server .id
Local name server akan menanyakan pada name server .id,
name server .id manjawab, bahwa domain .ac.id, sudah ia delegasikan pada name server academic .ac.id
Local name server menanyakan pada name server academic .ac.id
Name server academic .ac.id, menjawab, bahwa domain .itb.ac.id sudah ia delagasikan pada name server itb .itb.ac.id
Local name server menanyakan pada name server itb .itb.ac.id
Name server academic .ac.id, menjawab, bahwa domain arc.itb.ac.id sudah ia delegasikan pada name server arc .arc.itb.ac.id
Local name server menanyakan pada name server arc .arc.itb.ac.id
Name server .arc.itb.ac.id melookup databasenya, dan ternyata station.arc.itb.ac.id memang berada pada zonenya dan dalam database zone
Name server ARC, .arc.itb.ac.id, menjawab ke local domain name server berupa alamat station.arc.itb.ac.id, selanjutnya local name sever meneruskan jawaban ke komputer client
Akhirnya komputer client mengetahui alamat IP station.arc.itb.ac.id, sehingga ia dapat memulai koneksi TCP/IP le station.arc.itb.ac.id

#Instalasi dan Konfigurasi DNS Server Pada Ubuntu Server 16
-> Konfigurasi Ip Address

nano /etc/network/interfaces

Isikan konfigurasi Ip Address seperti dibawah

The primary network interface

auto enp0s3

iface enp0s3 inet static <- Alamat Ip Server

`address 192.168.5.5`

`netmask 255.255.255.0`

`network 192.168.5.0`

`dns-nameservers 192.168.5.5`

`dns-search bem.poltektedc.org`
auto enp0s8

iface enp0s8 inet dhcp <- Alamat Ip ISP Untuk Koneksi ke Internet

->Install DNS Server

apt-get install bind9

->Masuk ke Direktori Bind9

cd /etc/bind

->konfigurasi File named.conf.local

nano named.conf.local

Isikan konfigurasi Seperti Dibawah

zone "bem.poltektedc.org" {

type master;

file "/etc/bind/db.1";

};

zone "5.168.192.in-addr.arpa" {

type master;

file "/etc/bind/db.2";

};

Sesudah itu save konfigurasinya dengan ctrl+x y Enter

->Copykan file db.local ke db.1 dan db.127 ke db.2

cp db.local db.1

cp db.127 db.2

-> Lalu Konfigurasi File db.1

nano db.1

Lalu Sesuaikan konfigurasi seperti dibawah

;

; BIND data file for local loopback interface

;

$TTL 604800

@ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (

                      `2         ; Serial`

                 `604800         ; Refresh`

                  `86400         ; Retry`

                `2419200         ; Expire`

                 `604800 )       ; Negative Cache TTL`
;

@ IN NS bem.poltektedc.org.

IN A 192.168.5.5

IN A 192.168.5.5

www IN A 192.168.5.5

Sesudah Itu Save Konfigurasinya Tekan ctrl+X y enter

-> Lalu Konfigurasi File db.2

;

; BIND reverse data file for local loopback interface

;

$TTL 604800

@ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (

                      `1         ; Serial`

                 `604800         ; Refresh`

                  `86400         ; Retry`

                `2419200         ; Expire`

                 `604800 )       ; Negative Cache TTL`
;

@ IN NS bem.poltektedc.org.

5 IN PTR bem.poltektedc.org.

Sesudah Itu Save Konfigurasinya Tekan ctrl+X y enter

-> Lalu Konfigurasi Hosts Server

Lalu Sesuaikan Konfigurasinya Seperti Dibawah

127.0.0.1 localhost

192.168.5.5 bem.poltektedc.org

#The following lines are desirable for IPv6 capable hosts

::1 localhost ip6-localhost ip6-loopback

ff02::1 ip6-allnodes

ff02::2 ip6-allrouters

Sesudah Itu Save Konfigurasinya Tekan ctrl+X y enter

-> Sesudah Semuanya Selesai Restart Service Bind9 dan Network Interfaces

/etc/init.d/bind9 restart

/etc/init.d/networking restart

-> Lalu Coba DNS Server Yang Telah Dibuat Dengan Perintah nslookup

Kalau Berhasil Maka Hasilnya Seperti Dibawah

nslookup bem.poltektedc.org

Server: 192.168.5.5

Address: 192.168.5.5#53

Name: bem.poltektedc.org

Address: 192.168.5.5

-> Coba nslookup Lagi Dengan Menggunakan Ip Server

nslookup 192.168.5.5

Kalau Berhasil Maka Hasilnya Akan Sama Seperti Dibawah

Server: 192.168.5.5

Address: 192.168.5.5#53

5.5.168.192.in-addr.arpa name = bem.poltektedc.org.

# Prinsip Kerja Proxy

Proxy merupakan pihak ketiga yang berdiri ditengah-tengah antara kedua pihak yang saling berhubungan dan berfungsi sebagai perantara Secara prinsip pihak pertama dan pihak kedua tidak secara langsung berhubungan, akan tetapi masing-masing berhubungan dengan perantara, yaitu proxy Dalam kehidupan di sekolah, fungsi proxy server dapat dianalogikan sebagai berikut. Seorang siswa meminjam buku di perpustakaan, kadang si siswa tidak diperbolehkan langsung mencari dan mengambil sendiri buku yang diinginkan. dari rak, tetapi ia meminta buku tersebut kepada petugas, tentu saja dengan memberikan nomor atau kode bukunya, dan kemudian petugas tersebut yang akan mencarikan dan mengambilkan bukunya. Dalam kasus ini, petugas perpustakaan tersebut telah bertindak sebagai perantara atau Proxy. Petugas tersebut juga bisa memastikan dan menjaga misalnya, agar siswa hanya bisa meminjam buku untuk siswa, sedangkan guru boleh meminjam buku semua buku, atau masyarakat umum hanya boleh meminjam buku tertentu Mungkin proses tersebut menjadi lebih lama dibandingkan bila kita langsung mencari dan mengambil sendiri buku yang kita inginkan. Namun bila saja setiap kali petugas mencari dan mengambil buku untuk seseorang, si petugas juga membuat beberapa salinan dari buku tersebut sebelum memberikan bukunya kepada orang yang meminta, dan menyimpannya di atas meja pelayanan, maka bila ada orang lain yang meminta buku tertentu, sangat besar kemungkinan buku yang diminta sudah tersedia salinannya diatas meja, dan si petugas tinggal memberikannya langsung. Hasilnya adalah layanan yang lebih cepat dan sekaligus keamanan yang baik

# Instalasi dan konfigurasi DNS Server
Install aplikasi Squid3
Mengubah alamat IP Ketikkan perintah berikut di terminal: “nano /etc/network/interfaces”, Lalu masukkan alamat IP yang akan digunakan untuk proxy server
Restart network Langkah selanjutnya merestart jaringan agar IP pada Ubuntu berubah, ketikan perintah “/etc/init.d/networking restart” pada terminal untuk merestart jaringan.
Mengkonfigurasi file squid Masuklah pada direktori squid lalu buka file konfigurasi squid dengan mengetikan perintah “nano squid.conf”.
Membuat file “urlblok.txt” pada direktori squid Langkah selanjutnya membuat file urlblok.txt pada direktori squid untuk memblok situs-situs yang kita inginkan.
Mengkonfigurasi jaringan browser Bukalah browser anda, Open menu-Preferences-Advanced-Network-Setting dan lakukan konfigurasi
Buka situs yang kita setting pada urlblok.txt Bukalah situs yang kita blokir dan tampilan situs yang kita buka
Menambahkan Authentication kita bisa menambahkan authentication atau hak akses berupa Username dan Password dengan menginstall “Apache2-utils” dengan mengetikkan perintah “apt-get install apache2-utils” pada terminal.
Mengubah isi konfigurasi squid Buka kembali kofigurasi squid dan edit isi file squid.conf
Membuat hak akses Ketikkan perintah “htpasswd –c /etc/squid.users [nama user]” pada terminal untuk membuat hak akses.
Buka situs yang kita blokir Buka kembali situs yang telah kita blokir dan proxy akan meminta hak akses untuk membuka situs.


# Konsep Remot Connetion
Server Remote adalah sebuah server yang didedikasikan untuk menangani pengguna yang tidak pada LAN tapi membutuhkan akses jarak jauh untuk itu. Remote akses server memungkinkan pengguna untuk mendapatkan akses ke file dan layanan cetak di LAN dari lokasi terpencil. Sebagai contoh, pengguna yang memanggil ke jaringan dari rumah menggunakan modem analog atau koneksi ISDN akan mendial ke server akses remote. Setelah pengguna dikonfirmasi ia dapat mengakses drive dan printer bersama seolah-olah ia secara fisik terhubung ke LAN kantor.

# Contoh Remot Connetion
Pengguna yang memanggil ke jaringan dari rumah menggunakan modem analog atau koneksi ISDN akan mendial ke server akses remote. Setelah pengguna dikonfirmasi ia dapat mengakses drive dan printer bersama seolah-olah ia secara fisik terhubung ke LAN kantor.

FTP Server ini merupakan server yang bertindak sebagai protokol pada internet untuk memungkinkan setiap pengguna agar bisa melakukan transfer dan pertukaran file dengan sebuah server dalam jaringan internet.

# Instalasi dan konfigurasi Telnet
#sudo apt-get update #sudo apt-get -y install telnetd Jika installasi sudah selesai, kita sudah bisa meremote server dari client. Untuk meremote server, kita bisa menggunakan terminal jika sistem operasi client yang digunakan adalah linux. Namun jika sistem operasi client yang digunakan adalahwindows, kita bisa memanfaatkan aplikasi putty (silahkan download dari internet). Berikut pengujian saat menggunakan client linux ubuntu.

# Testing Telnet
sudo /etc/init.d/xinetd status telnet serverip telnet 29/tcp sudo /etc/init.d/xinetd restart

#Konsep FTP Server
Pada FTP terdapat sebuah model FTP, model FTP adalah standar yang mampu mendeskripsikan sebuah operasi sederhana. Model FTP memiliki tugas mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut. Sesuai namanya yaitu file transfer protocol (FTP) yang berarti segala prosesnya masuk dalam protokol client dan server. Client FTP disebut sebagai user, dimana para pengguna FTP melakukan perintah dan proses dari mesin yang disebut client. Proses ini berupa serangkaian operasi pada perangkat lunak FTP. Sedangkan pengertian File transfer protocol server atau FTP server adalah tempat dimana FTP client terhubung dan melakukan proses yang berlangsung.

Konsep FTP Server
Pada FTP terdapat sebuah model FTP, model FTP adalah standar yang mampu mendeskripsikan sebuah operasi sederhana. Model FTP memiliki tugas mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut. Sesuai namanya yaitu file transfer protocol (FTP) yang berarti segala prosesnya masuk dalam protokol client dan server. Client FTP disebut sebagai user, dimana para pengguna FTP melakukan perintah dan proses dari mesin yang disebut client. Proses ini berupa serangkaian operasi pada perangkat lunak FTP. Sedangkan pengertian File transfer protocol server atau FTP server adalah tempat dimana FTP client terhubung dan melakukan proses yang berlangsung.

Instalasi dan konfigurasi FTP Server
Masuklah sebagai root dengan perintah sudo su, lalu install aplikasi vsftpd dengan perintah “apt-get install vsftpd”. Instal aplikasi NFS dengan perintah “apt-get install nfs-kernel-server”.

Testing FTP Server
Buka web browser anda lalu ketikkan “ftp://domain_anda atau ftp://no_IP Masukkan username dan password user yang telah dibuat sebelumnya, jika berhasil maka anda bisa masuk ke dalam home user tersebut.

Konsep SSH
Jika saat ini Anda menggunakan Linux atau Mac, maka bukan perkara yang sulit saat menggunakan SSH. Bilamana Anda menggunakan Windows, maka Anda perlu memiliki SSH client untuk membuka koneksi SSH. SSH client yang paling banyak digunakan adalah PuTTY. Informasi selengkapnya bisa Anda baca di sini. Untuk pengguna Mac dan Linux, buka program terminal dan kemudian ikuti prosedurnya di bawah ini: SSH command terdiri atas 3 bagian berbeda: ssh {user}@{host}

Command SSH key memberi perintah pada sistem Anda bahwa Anda ingin membuka Koneksi Secure Shell yang dienkripsi. {user} merujuk pada akun yang ingin Anda akses. Misalnya, Anda ingin mengakses pengguna root, yang pada dasarnya sama untuk administrator sistem dengan hak lengkap untuk memodifikasi apa pun pada sistem. {host} merujuk pada komputer yang ingin Anda akses. Bisa jadi ini adalah alamat IP (misalnya, 244.235.23.19) atau nama domain (misalnya, www.xyzdomain.com).

Konsep SFTP
SFTP (Secure File Transfer Protocol), SFTP ini sama seperti FTP yaitu sebagai metode yang digunakan untuk mentransfer file atau berbagai data melalui sebuah jaringan. Hanya saja SFTP ini mentransfer file melalui SSH dan tentunya menggunakan port dari ssh yaitu 22. Sesuai dengan nama nya yaitu SFTP (Secure File Transfer Protocol) dikarenakan protocol ini dirancang untuk melakukan manajemen file, transfer file dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP. Jika kalian tahu, SFTP ini adalah kombinasi dari FTP dan SCP, sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP.

Ini suatu pembaruan yang sangat bagus dari pendahulunya yaitu FTP (File Transfer Protocol), yang digunakan hanya untuk melakukan transfer file atau data saja. Dan dibandingkan dengan protocol sebelumnya yaitu SCP, SFTP ini memungkinkan kita dapat melakukan remote file atau dapat dikatakan protocol transfer file jarak jauh dengan metode ssh.

Install SFTPD
sudo apt-get install proftpd

Pilih “stand alone” ketika muncul pilihan saat installasi.

Setelah terinstall, pastikan kita sudah masuk sebagai akun root, edit file /etc/proftpd/proftpd.conf

nano /etc/proftpd/proftpd.conf

Ubah ServerName dengan domain atau IP server.

ServerName "domain/IP"

Hilangkan # pada DefaultRoot

Save konfigurasinya

Configure SFTP Access with ProFTPd
Buat file konfigurasi untuk dapat mengaktifkan SFTP pada folder conf.d/ :

nano /etc/proftpd/conf.d/sftp.conf

Konfigurasinya hampir sama dengan Apache, kalau sudah terbiasa mengkonfigurasi Apache maka ini akan jadi sangat mudah, kalau belum pernah pun juga akan mudah.