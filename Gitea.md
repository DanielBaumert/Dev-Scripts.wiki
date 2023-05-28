# Install (binary)
```bash
> sudo -i
> apt install nginx mysql-server 
> mysql_secure_installation
> mysql
```
```mysql
mysql> CREATE USER 'git'@'localhost' IDENTIFIED BY '[password]';
mysql> CREATE DATABASE giteadb CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_unicode_ci';
mysql> GRANT ALL PRIVILEGES ON giteadb.* to 'git'@'localhost';
mysql> FLUSH PRIVILEGES;
```
```bash
> wget -O gitea https://dl.gitea.io/gitea/1.12.2/gitea-1.12.2-linux-amd64
> cp gitea /usr/local/bin/gitea
> cd /usr/local/bin
> chmod +x gitea
> adduser \
   --system \
   --shell /bin/bash \
   --gecos 'Git Version Control' \
   --group \
   --disabled-password \
   --home /home/git \
   git
> mkdir -p /var/lib/gitea/{custom,data,log}
> chown -R git:git /var/lib/gitea/
> chmod -R 750 /var/lib/gitea/
> mkdir /etc/gitea
> chown root:git /etc/gitea
> chmod 770 /etc/gitea
> wget https://raw.githubusercontent.com/go-gitea/gitea/master/contrib/systemd/gitea.service
> cp gitea.service /etc/systemd/system/gitea.service
> systemctl enable gitea
> systemctl daemon-reload
> systemctl start gitea
> rm /etc/nginx/sites-enabled/default  
> nano /etc/nginx/sites-enabled/git
```
```nano
server {
    listen 80;
    server_name git.example.com;

    location / {
        proxy_pass http://localhost:3000;
    }
}
```
```bash
> service nginx restart
```
Now view the web page: ```http:\\[ip]

# Config file page
``/usr/local/bin/custom/conf/app.ini``

# Create user by commandline
```bash
gitea admin create-user --name [name] --password [password] --email [email]
```
# Update user to admin
```bash
UPDATE user set is_admin = 1 where name = '[name]';
```

# Update Gitea
Create a bash file named like ``update-gitea``
open the file and copy inside 
```bash
#!/bin/bash

bp=/usr/local/bin/gitea
service gitea stop

curl https://api.github.com/repos/go-gitea/gitea/releases/latest |
grep -P browser_download_url.*linux-amd64\.xz |
cut -d'"' -f4 |
xargs wget -O - |
xz --decompress > $bp

chown root:git $bp
chmod ug+x $bp

service gitea start
```

run the file like ``sudo bash update-gitea``