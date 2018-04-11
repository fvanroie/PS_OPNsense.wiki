Download the libicu57 dependancy:
```bash
wget http://security.ubuntu.com/ubuntu/pool/main/i/icu/libicu57_57.1-6ubuntu0.3_amd64.deb
```
Downgrade libcurl:
```bash
sudo apt install libcurl3/bionic

Reading package lists... Done
Building dependency tree
Reading state information... Done
Selected version '7.58.0-2ubuntu2' (Ubuntu:18.04/bionic [amd64]) for 'libcurl3'
The following packages will be REMOVED:
  curl libcurl4 pollinate ubuntu-server
The following NEW packages will be installed:
  libcurl3
0 upgraded, 1 newly installed, 4 to remove and 0 not upgraded.
Need to get 214 kB of archives.
After this operation, 495 kB disk space will be freed.
Do you want to continue? [Y/n]
```

Download the Debian package powershell_6.0.1-1.ubuntu.17.04_amd64.deb from the [releases page](https://github.com/PowerShell/PowerShell/releases/tag/v6.0.1) onto the Ubuntu machine.
```bash
wget https://github.com/PowerShell/PowerShell/releases/download/v6.0.1/powershell_6.0.1-1.ubuntu.17.04_amd64.deb
```

Install both packages in this order:
```bash
sudo apt install -f ./libicu57_57.1-6ubuntu0.3_amd64.deb
sudo apt install -f ./powershell_6.0.1-1.ubuntu.17.04_amd64.deb
```
Run the pwsh command to start PowerShell Core on Linux:
```powershell
pwsh
PS /home/user> $PSVersionTable

Name                           Value
----                           -----
PSVersion                      6.0.0
PSEdition                      Core
GitCommitId                    v6.0.0
OS                             Linux 4.15.0-13-generic #14-Ubuntu SMP Sat Mar 17 13:44:27 UTC 2018
Platform                       Unix
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0...}
PSRemotingProtocolVersion      2.3
SerializationVersion           1.1.0.1
WSManStackVersion              3.0
```