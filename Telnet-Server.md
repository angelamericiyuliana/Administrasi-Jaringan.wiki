-> Install Telnet

apt-get install -y xinetd telnetd

-> Edit Konfigurasi Telnet

nano /etc/inetd.conf

Lalu Tambahakam dibaris akhir seperti dibawah

telnet stream tcp nowait telnetd /usr/sbin/tcpd /usr/sbin/in.telnetd

-> Selanjutnya buka file konfigurasi xinetd dengan perintah

nano /etc/xinetd.conf

Tambahkan dibaris akhir seperti dibawah

#Simple configuration file for xinetd <br> #<br> #Some defaults, and include /etc/xinetd.d/ <br> defaults <br> { <br> #Please note that you need a log_type line to be able to use log_on_success <br> #and log_on_failure. The default is the following : <br> #log_type = SYSLOG daemon info <br> instances = 60 <br> log_type = SYSLOG authpriv <br> log_on_success = HOST PID <br> log_on_failure = HOST <br> cps = 25 30 <br> }

-> Start Telnet

/etc/init.d/xinetd restart

-> Test Telnet

ss -tnlp