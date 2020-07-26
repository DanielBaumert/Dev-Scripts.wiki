# Setup 
Create a folder named "dotnet" under "/usr/src/" navigate into the folder

# Download
download the arm32 of SDK and Runtime and the unzip
| SKD and Runtime!

# Registrieren
Write "export PATH=$PATH:/usr/src/dotnet" on the end into the "~/.bashrc" file

# Code 
```bash 
> sudo mkdir /usr/src/dotnet
> cd /usr/src/dotnet
> sudo wget https://download.visualstudio.microsoft.com/download/pr/92e90ed5-dba3-427b-a876-8b46fe5e16b6/69cae4fe4a0ec6bc7585de6fa889fd66/aspnetcore-runtime-3.1.6-linux-arm.tar.gz
> sudo wget https://download.visualstudio.microsoft.com/download/pr/56691c4c-341a-4bca-9869-409803d23cf8/d872d7a0c27a6c5e9b812e889de89956/dotnet-sdk-3.1.302-linux-arm.tar.gz
> sudo tar zxf aspnetcore-runtime-3.1.6-linux-arm.tar.gz
> sudo tar zxf dotnet-sdk-3.1.302-linux-arm.tar.gz
> sudo nano ~/.bashrc
> dotnet --version
``` 