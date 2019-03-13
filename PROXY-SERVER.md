-> Instalasi Squid Proxy

apt-get install squid 3

-> Konfigurasi Squid Proxy

nano /etc/squid/squid.conf

Lalu tekan ctrl+w lalu ketikan cache_mgr lalu ubah cache_mgr namadomain

Lalu tekan ctrl+w lalu ketikan visible_hostname lalu uabh visible_hostname namadomain

Lalu tekan ctrl+w lalu ketikan cache_dir ufs /var lalu hapus tanda #

Lalu tekan ctrl+w lalu ketikan cache_mem lalu ubah cache_mem 512 mb

Lalu tekan ctrl+w lalu ketikan http_access deny all lalu hapus tanda #

Lalu tekan ctrl+w lalu ketikan acl CONNECT lalu tambhakan dibawahnya

acl local src 192.168.5.0/24 -> (sesuaikan dengan IP Server Network Anda)

acl blokir dstdomain "/etc/squid3/blokir"

acl blokkey url_regex -i "/etc/squid3/kata.txt"

http_access deny blokir

http_access deny blokkey

http_access allow local

Sesudah itu save konfigurasinya dengan ctrl+x y Enter

-> Lalu Masuk Kedirektori Home Buat Sebuah File Text Untuk Membuat List Situs Yang Ingin Diblokir

nano /home/user/

nano kata.txt

Lalu isikan situs yang ingin diblokir

www.google.com

www.facebook.com

www.detik.com

Sesudah itu save konfigurasinya dengan ctrl+x y Enter

-> Restart Service Squid Proxy

/etc/init.d/squid restart

-> Setting Browser

Buka browsernya lalu ke setting Proxy -> pilih yang manual configuration lalu masukan IP Server dan Port Squid Proxy nya

Contoh IP Server 192.168.5.5 Port 3128

Sesudah disetting coba buka situs yang tadi telah diblokir diserver apakah terblokir atau tidak.

 Pages 8
Find a Page…
Home
DNS Server
FTP Server
Network Administration Tools
Proxy Server
SFTP Server
SSH Server
Telnet Server
Clone this wiki locally
