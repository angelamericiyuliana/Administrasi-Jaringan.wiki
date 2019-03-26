-> Secara Default SSH Sudah Terinstall di Ubuntu Server, Jika Belum Install Dengan Perintah

apt-get install openssh-server

-> Jika sudah selesai, cek status nya, pastikan aktif.

service ssh status

-> Jika anda ingin konfigurasi settingan SSH mulai dari port dll, bisa edit dengan perintah.

nano /etc/ssh/sshd_config