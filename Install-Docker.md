# Docker 
https://docs.docker.com/engine/reference/commandline/docker/
## Install
```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo bash get-docker.sh
```
- Add the current user to the docker-group
```bash
sudo usermod -aG docker $(whoami)
sudo reboot
```