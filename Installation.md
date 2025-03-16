# Welcome to the PeerConnect wiki

## Windows Installation

- Visit latest [release](https://github.com/ShaikAli65/PeerConnect/releases/latest/download/pc-setup.exe)
- And download installer executable
- if browser hesitates to download executable, then try getting from cmd line using `curl` or `wget`

```cmd
curl -L -o pc-setup.exe https://github.com/ShaikAli65/PeerConnect/releases/latest/download/pc-setup.exe
pc-setup
```

- This installs application `zip` from github and adds required path variables
- Allow admin privileage if requested, this gives access to write program files into `C:\Program Files` directory
- open `cmd` or `powershell` and run
- open `cmd` or `powershell` and run

```cmd
c:\users\some\path> peerconnect.exe
```

- And your are good to go.

- If setup executable fails install setup file as a python script and run it
*Used a admin privileaged cmd or powershell*

```cmd
curl -L -o pc-setup.py https://raw.githubusercontent.com/ShaikAli65/PeerConnect/refs/heads/release/bin/setup.py
python3 .\pc-setup.py
```

## Linux Installation

- run the following curl command

```shell
 mkdir -p ./PeerConnect && curl -L https://github.com/ShaikAli65/PeerConnect/releases/latest/download/peerconnect.tar.gz | tar xz -C ./PeerConnect
```

- This gets source code from github
- `bin` folder contains a `.sh` script that can be run to setup environment and run application

```shell
cd PeerConnect/bin
chmod +x peerconnect.sh
peerconnect.sh
```
