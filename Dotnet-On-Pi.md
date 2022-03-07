# Setup 
Create a folder named "dotnet" under "/usr/share" navigate into the folder

# Download
download the arm32(32bit) or arm64(64bit) SDK and unzip it!

# Registrieren
Write "export PATH=$PATH:/usr/share/dotnet" on the end into the "~/.bashrc" file

# sudo rights 
sudo ln -s /usr/share/dotnet/dotnet /usr/bin/

# Code 
```bash 
> sudo mkdir /usr/share/dotnet
> cd /usr/share/dotnet
> sudo wget https://download.visualstudio.microsoft.com/download/pr/ad60a07c-d4f0-4225-9154-c3a2ec0f34cf/a588cd2b94db2214f6e5dcd02c4aa37a/dotnet-sdk-6.0.200-linux-arm64.tar.gz
> sudo tar zxf dotnet-sdk-6.0.200-linux-arm64.tar.gz
> sudo nano ~/.bashrc
```
inside the ~/.bashrc move to the bottom and append 
```
export PATH=$PATH:/usr/share/dotnet
```
close with [STRG] + [X] -> [Y] -> [ENTER]

back in the terminal add access to the dotnet lib for root
```bash 
> sudo ln -s /usr/share/dotnet/dotnet /usr/bin/
``` 
and on the end we can check everything
```bash
> dotnet --version
```