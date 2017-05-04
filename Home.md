== edit repo ==

mv sources.list sources.list.old
nano sources.list
deb http://kambing.ui.ac.id/ubuntu/ trusty main restricted universe multiverse
deb http://kambing.ui.ac.id/ubuntu/ trusty-updates main restricted universe multiverse
deb http://kambing.ui.ac.id/ubuntu/ trusty-security main restricted universe multiverse
deb http://kambing.ui.ac.id/ubuntu/ trusty-backports main restricted universe multiverse
deb http://kambing.ui.ac.id/ubuntu/ trusty-proposed main restricted universe multiverse
apt-get update

== install paket yg diperlukan ==

apt-get install mc nmap shorewall chkrootkit rkhunter build-essential libpcre3-dev libxslt1-dev libgd2-xpm-dev libgeoip-dev libssl-dev alien sysv-rc-conf


== tuning ssh ==

nano /etc/ssh/sshd_config

AddressFamily inet # IPv4 only
PermitRootLogin no
MaxAuthTries 3

/etc/init.d/ssh restart


== install nodejs ==

curl -sL https://deb.nodesource.com/setup_6.x -o nodesource_setup.sh
chmod 0755 nodesource_setup.sh
./nodesource_setup.sh
apt-get install nodejs
node -v
npm -v
npm install pm2 -g
npm list -g --depth=0

== autostart service ==

update-rc.d -f <service> remove
service --status-all

apt-get install sysv-rc-conf
sysv-rc-conf --list
sysv-rc-conf <nama service> off

== install & configure mongo 3.4 ==

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6
echo "deb [ arch=amd64 ] http://repo.mongodb.org/apt/ubuntu trusty/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list
sudo apt-get update

sudo apt-get install -y mongodb-org
nano /etc/mongod.conf

#bindIp: 127.0.0.1

sudo service mongod restart

== install & configure mysql ==

apt-cache search percona
apt-get install percona-xtradb-cluster-server-5.5

nano /etc/mysql/my.cnf

#bind-address           = 127.0.0.1
skip-name-resolve

mysql_secure_installation

ip : 192.168.13.40
root : $$skdh2h$$
heru : developer

== install & configure nginx ==

apt-get install nginx nginx-naxsi
nginx -v

edit nginx.conf

http {

        # Adjust client timeouts

        client_max_body_size 50M;
        client_body_buffer_size 1m;
        client_body_timeout 15;
        client_header_timeout 15;
        keepalive_timeout 2 2;
        send_timeout 15;
        sendfile on;
        tcp_nopush on;
        tcp_nodelay on;
        types_hash_max_size 2048;
        server_tokens off;
        server_name_in_redirect off;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        access_log off;
        error_log /var/log/nginx/error.log warn;

        gzip on;
        gzip_disable "msie6";
        gzip_vary on;
        gzip_proxied any;
        gzip_comp_level 6;
        gzip_buffers 16 8k;
        gzip_http_version 1.1;
        gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript;

        open_file_cache max=2000 inactive=20s;
        open_file_cache_valid 60s;
        open_file_cache_min_uses 5;
        open_file_cache_errors off;

        include /etc/nginx/naxsi_core.rules;
        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;

        # Adjust output buffers
        fastcgi_buffers 256 16k;
        fastcgi_buffer_size 128k;
        fastcgi_connect_timeout 3s;
        fastcgi_send_timeout 120s;
        fastcgi_read_timeout 120s;
        fastcgi_busy_buffers_size 256k;
        fastcgi_temp_file_write_size 256k;
        reset_timedout_connection on;
        server_names_hash_bucket_size 100;
}


== install & configure php5-fpm ==

apt-get install php5-fpm php5-mysql php5-gd mcrypt php5-mcrypt php-pear php5-dev php5-curl 
php -r "phpinfo();" | grep mcrypt

nano  /etc/php5/fpm/pool.d/www.conf
#listen = /var/run/php5-fpm.sock
listen = 127.0.0.1:9000

service php5-fpm restart

pecl install mongo
extension=mongo.so

pecl install mongodb
extension=mongodb.so

== configure shorewall ==

cat interfaces
#ZONE           INTERFACE               OPTIONS
loc             eth0

cat policy
#SOURCE DEST    POLICY          LOG     LIMIT:          CONNLIMIT:
#                               LEVEL   BURST           MASK
fw      all     ACCEPT
loc     all     ACCEPT
all     all     DROP

cat zones
#ZONE   TYPE            OPTIONS         IN                      OUT
#                                       OPTIONS                 OPTIONS
fw      firewall
loc     ipv4

cat rules
#ACTION         SOURCE          DEST            PROTO   DEST    SOURCE          ORIGINAL        RATE            USER/   MARK    CONNLIMIT       TIME         HEADERS         SWITCH
#                                                       PORT    PORT(S)         DEST            LIMIT           GROUP
#SECTION ALL
#SECTION ESTABLISHED
#SECTION RELATED
SECTION NEW

#open port
ACCEPT          loc             fw              tcp     80,443,22,3306,27017

#rule block
ACCEPT          all             fw              icmp
DROP            all             fw              tcp
DROP            all             fw              udp

