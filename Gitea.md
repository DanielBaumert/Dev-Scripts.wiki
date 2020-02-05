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