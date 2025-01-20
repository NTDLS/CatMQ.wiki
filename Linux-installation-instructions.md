I'm no Linux expert. If you are, please help me make corrections here.

- Connect to the Linux server with your favorite SSH client. I'm using Putty.
- You can get the IP address of the Linux machine via ```ip addr show```

- Install .net
```
sudo add-apt-repository ppa:dotnet/backports
sudo apt update
sudo apt-get install -y aspnetcore-runtime-9.0
```

- Install unzip
  > sudo apt install unzip

- Download CatMQ (be sure to change the URL for the version you want to install)
  > wget https://github.com/NTDLS/CatMQ/releases/download/2.3.0/CatMQ.linux.x64.zip

- Extract files
  > unzip CatMQ.linux.x64.zip -d CatMQ

- Make the File Executable
  > chmod +x ~/CatMQ/CatMQ.Service

- Execute the file
  > ~/CatMQ/CatMQ.Service

- Open CatMQ interface (if configured)
  - http://<your_ip_address>:45783/
