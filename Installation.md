# Installation Guide

## Windows Installation

- Visit latest [release](https://github.com/ShaikAli65/PeerConnect/releases/latest)
- And download installer executable named `setup.exe`
- If browser hesitates to download executable, then try getting from cmd line using `curl` or `wget`

```cmd
curl -L -o pc-setup.exe https://github.com/ShaikAli65/PeerConnect/releases/latest/download/pc-setup.exe
pc-setup
```

- Allow admin privileage if requested, this gives access to write program files into `C:\Program Files` directory
- open `cmd` or `powershell` and run

```cmd
peerconnect.exe
```

- And your are good to go.

- If setup executable fails install setup file as a python script and run it
*Using a admin privileaged cmd or powershell*

```cmd
curl -L -o pc-setup.py https://raw.githubusercontent.com/ShaikAli65/PeerConnect/refs/heads/release/bin/setup.py
python3 .\pc-setup.py
```

**If somehow all those fail, here's another way**
- clone source and run bin/peerconnect.bat in `powershell`

```sh
git clone https://github.com/ShaikAli65/PeerConnect.git -b release
cd PeerConnect
bin\peerconnect.bat
```
- that setups application and runs it ✔️

## Linux Installation

- Run the following curl command

```shell
 mkdir -p ./PeerConnect && curl -L https://github.com/ShaikAli65/PeerConnect/releases/latest/download/peerconnect.tar.gz | tar xz -C ./PeerConnect
```

- `bin` folder contains a `.sh` script that can be run to setup environment and run application

```shell
cd PeerConnect
bin/peerconnect.sh
```

