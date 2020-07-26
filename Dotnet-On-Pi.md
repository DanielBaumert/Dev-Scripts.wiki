# Setup 
Create a folder named "dotnet" under "/usr/share" navigate into the folder

# Download
download the arm32 of SDK and Runtime and the unzip
| SKD and Runtime!

# Registrieren
Write "export PATH=$PATH:/usr/share/dotnet" on the end into the "~/.bashrc" file

# sudo rights 
sudo ln -s /usr/share/dotnet/dotnet /usr/bin/

# Code 
```bash 
> sudo mkdir /usr/share/dotnet
> cd /usr/share/dotnet
> sudo wget https://download.visualstudio.microsoft.com/download/pr/61d5be60-d855-4125-bce5-668dca9aefce/f91eb908b962e442532b6cd9e534a082/dotnet-runtime-3.1.6-linux-arm.tar.gz
> sudo wget https://download.visualstudio.microsoft.com/download/pr/56691c4c-341a-4bca-9869-409803d23cf8/d872d7a0c27a6c5e9b812e889de89956/dotnet-sdk-3.1.302-linux-arm.tar.gz
> sudo tar zxf dotnet-runtime-3.1.6-linux-arm.tar.gz
> sudo tar zxf dotnet-sdk-3.1.302-linux-arm.tar.gz
> sudo nano ~/.bashrc
> sudo ln -s /usr/share/dotnet/dotnet /usr/bin/
> dotnet --version
``` 