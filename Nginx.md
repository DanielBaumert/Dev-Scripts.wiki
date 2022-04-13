# Update Nginx
* Check version
```bash
sudo nginx -V
```
* create a backup
```bash
sudo mkdir /etc/nginx-backup/
sudo cp -r /etc/nginx/* /etc/nginx-backup/
```
* requested packet
```bash
sudo apt-get install software-properties-common
```
* setup environment variable and install the ppa
```bash
nginx=stable
sudo add-apt-repository ppa:nginx/$nginx
```
* Update and upgrade 
```bash
sudo apt-get update
sudo apt-get full-upgrade
```
* check version
```bash
sudo nginx -v
```
* restart the service
```bash
sudo service nginx restart
```
# Certbot and Nginx
## Installing Certbot
``` bash
sudo apt install certbot python3-certbot-nginx
```
## Confirming Nginx’s Configuration
```bash
sudo nano /etc/nginx/sites-available/<example.com>
```
* <example.com> - file
```nginx
...
server_name <example.com> www.<example.com>;
...
```
* check syntax 
```bash
sudo nginx -t
```
* restart nginx service
```bash
sudo systemctl reload nginx
```
## Allowing HTTPS Through the Firewall
* check status
```bash
sudo ufw status
```
* is **not** `Nginx Full` displayed
```bash 
sudo ufw allow 'Nginx Full'
```
* disable `Nginx HTTP`
```bash
sudo ufw delete allow 'Nginx HTTP'
```
## Obtaining an SSL Certificate
```bash
sudo certbot --nginx -d <example.com> -d www.<example.com>
```
## Verifying Certbot Auto-Renewal
```bash
sudo systemctl status certbot.timer
```
# Self sign ssl 
## Creating the SSL Certificate
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/<example.com>.key -out /etc/ssl/certs/<example.com>.crt
sudo openssl dhparam -out /etc/nginx/<example.com>.pem 4096
```
## Configuring SSL
```bash
sudo nano /etc/nginx/snippets/<example.com>.conf
```
* <example.com>.conf - file
```conf
ssl_certificate /etc/ssl/certs/<example.com>.crt;
ssl_certificate_key /etc/ssl/private/<example.com>.key;
```
```bash
sudo nano /etc/nginx/snippets/<example.com>.conf
```
```conf
ssl_protocols TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_dhparam /etc/nginx/<example.com>.pem; 
ssl_ciphers EECDH+AESGCM:EDH+AESGCM;
ssl_ecdh_curve secp384r1;
ssl_session_timeout  10m;
ssl_session_cache shared:SSL:10m;
ssl_session_tickets off;
ssl_stapling on;
ssl_stapling_verify on;
resolver 8.8.8.8 8.8.4.4 valid=300s;
resolver_timeout 5s;
# Disable strict transport security for now. You can uncomment the following
# line if you understand the implications.
#add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload";
add_header X-Frame-Options DENY;
add_header X-Content-Type-Options nosniff;
add_header X-XSS-Protection "1; mode=block";
```
## Config Nginx to Use
```bash
sudo nano /etc/nginx/sites-available/<example.com>
```
```
server {
    listen 80;
    listen [::]:80;
    server_name <example.com> www.<example.com>;
    return 301 https://$server_name$request_uri;
}

server {
    
    listen 443 ssl;
    listen [::]:443 ssl;
    include snippets/<example.com>.conf;
    include snippets/<example.com>.conf;
    ... 
    server_name <example.com> www.<example.com>;
    ... 
}
```