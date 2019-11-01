# Update Nginx
* Check version
```bash
> sudo nginx -V
```
* create a backup
```bash
> sudo mkdir /etc/nginx-backup/
> sudo cp -r /etc/nginx/* /etc/nginx-backup/
```
* requested packet
```bash
> sudo apt-get install software-properties-common
```
* setup environment variable and install the ppa
```bash
> nginx=stable
> sudo add-apt-repository ppa:nginx/$nginx
```
* Update and upgrade 
```bash
> sudo apt-get update
> sudo apt-get full-upgrade
```
* check version
```bash
> sudo nginx -v
```
* restart the service
```bash
> sudo service nginx restart
```