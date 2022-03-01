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
> sudo wget https://download.visualstudio.microsoft.com/download/pr/1b952787-51c7-4708-b20b-a1f59423f1a2/65151b3e18d451fa1303606e402c17fe/dotnet-runtime-6.0.2-linux-arm64.tar.gz
> sudo wget wget https://download.visualstudio.microsoft.com/download/pr/ad60a07c-d4f0-4225-9154-c3a2ec0f34cf/a588cd2b94db2214f6e5dcd02c4aa37a/dotnet-sdk-6.0.200-linux-arm64.tar.gz
> sudo tar zxf dotnet-runtime-3.1.6-linux-arm.tar.gz
> sudo tar zxf dotnet-sdk-3.1.302-linux-arm.tar.gz
> sudo nano ~/.bashrc
> sudo ln -s /usr/share/dotnet/dotnet /usr/bin/
> dotnet --version
``` 