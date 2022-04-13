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
