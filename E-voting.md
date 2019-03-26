Syarat yang harus terpenuhi adalah :

Web server apache2 harus sudah terinstall.
Database server sudah terinstall.
DNS Server sudah terinstall.
FTP Server sudah terinstall.
PHPMyAdmin sudah terinstall.
Jika syarat diatas belum terpenuhi, lihat wiki saya yang lain untuk install persyaratan nya.
Langkah - Langkah
Ekstrak project Evoting terlebih dahulu di komputer lokal, dan lakukan konfigurasi aplikasi web nya sesuai dengan konfigurasi masing-masing. Mulai dari database, install vendor dll. Saya anggap anda sudah berhasil untuk setting web evoting nya. Remote server menggunakan filezilla atau winSCP. Buat folder dengan nama bem di /var/www/html/. Folder ini untuk project Evoting. Upload dari komputer lokal ke server, project Evoting yang sudah diekstrak tadi ke dalam folder bem yang sudah dibuat di langkah 3. Setelah selesai diupload, buat database evoting nya menggunakan PHPMyAdmin dan import database yang sudah jadi nya. Setelah semua langkah diatas selesai, sekarang tinggal setting domain nya

Setting Virtual Host

touch /etc/apache2/sites-available/bem.conf

Edit file bem.conf

nano /etc/apache2/sites-available/bem.conf

Isi dengan data sebagai berikut.

<VirtualHost *:80> ServerName bem.poltektedc.org ServerALias poltektedc.org ServerAdmin webmaster@poltektedc.org DocumentRoot /var/www/html/bem/public ErrorLog ${APACHE_LOG_DIR}/error.log CustomLog ${APACHE_LOG_DIR}/access.log combined </ VirtualHost> <Directory "var/www/html/bem/public"> AllowOverride All Order allow,deny allow from all </ Directory>

Aktifkan Virtual Host

a2ensite bem.conf

Restart Web server

service apache2 restart

-- Selesai --