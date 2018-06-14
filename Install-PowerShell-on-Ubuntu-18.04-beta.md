**Note: Microsoft has released [preview_6.1.0-preview.3-1.ubuntu.18.04_amd64.deb](https://github.com/PowerShell/PowerShell/tags) powershell- for Ubuntu 18.04**

Before Microsoft released the PowerShell package for the newly released Ubuntu 18.04 LTS, these steps let you install PowerShell on Ubuntu 18.04.

Instead of downgrading to `libcurl3`, there's now a better way that lets you keep `libcurl4`:

#### 1. Download the libicu57 dependency
```bash
cd /tmp
wget http://security.ubuntu.com/ubuntu/pool/main/i/icu/libicu57_57.1-6ubuntu0.3_amd64.deb
```



#### 2. Download the latest PowerShell package

Get powershell_6.0.2-1.ubuntu.17.04_amd64.deb from the [releases page](https://github.com/PowerShell/PowerShell/tags) onto the Ubuntu machine.
```bash
wget https://github.com/PowerShell/PowerShell/releases/download/v6.0.2/powershell_6.0.2-1.ubuntu.17.04_amd64.deb
```



#### 3. Extract the PowerShell package to a folder
```
dpkg-deb --raw-extract powershell_6.0.2-1.ubuntu.17.04_amd64.deb pwsh-patched
```



#### 4. Change the dependency to libcurl4
```
sed --in-place 's/curl3/curl4/g' pwsh-patched/DEBIAN/control
```



#### 5. Re-Package the PowerShell package
```
dpkg-deb --build pwsh-patched powershell-patched_6.0.2-1.ubuntu.18.04_amd64.deb
```



#### 6. Install both packages

In this order:
```
sudo apt install -f ./libicu57_57.1-6ubuntu0.3_amd64.deb
sudo apt install -f ./powershell-patched_6.0.2-1.ubuntu.18.04_amd64.deb
```



#### 7. Run the `pwsh` command

Start PowerShell Core on Linux:
```powershell
pwsh
```

and verify the installed version:
```powershell
PS /tmp> $PSVersionTable

Name                           Value
----                           -----
PSVersion                      6.0.2
PSEdition                      Core
GitCommitId                    v6.0.2
OS                             Linux 4.15.0-15-generic #16-Ubuntu SMP Wed Apr 4 2018
Platform                       Unix
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0...}
PSRemotingProtocolVersion      2.3
SerializationVersion           1.1.0.1
WSManStackVersion              3.0

```



#### Acknowledgements:

Solution to retain curl4 instead of curl3 downgrade [provided by tohuw](https://github.com/fvanroie/PS_OPNsense/issues/2):

_Kudos to [Tim De Pauw](https://launchpad.net/~timdepauw) for [figuring out this exact libcurl3 dependency problem for another package](https://bugs.launchpad.net/ubuntu/+source/curl/+bug/1754294/comments/25), and @borgdylan for [suggesting this same fix for dotnet](https://github.com/dotnet/core-setup/issues/3875#issuecomment-383187576)_