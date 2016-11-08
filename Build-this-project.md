Welcome to the gofsnet wiki!

# Build gofsnet
* Install golang
* get the gopacket packet
* install the libpcap dependency

## Linux
```shell
    # Get the gopacket package from GitHub
    go get github.com/google/gopacket
    # Pcap dev headers might be necessary
    sudo apt-get install libpcap-dev
```

## Windows
### Install libpcap dependencies on Windows
* Download and install [winpcap](https://www.winpcap.org/install/default.htm)
* Download [winpcap Developer's Pack](https://www.winpcap.org/devel.htm) and extracted it to the root directory of disk c.
* Download [MinGW from sourceforge](https://sourceforge.net/projects/mingw/)
* Install the MinGW with gendef extension.

script
``` 
You should select all packages and install mingw32-gendef package.
click Installation --> apply


# under wpdpack
mkdir temp && cd temp
set path=D:\SoftwareLibrary\TDM-GCC\x86_64-w64-mingw32\bin

# cp dll to temp dir
copy C:\Windows\System32\wpcap.dll
copy C:\Windows\System32\packet.dll

gendef wpcap.dll
gendef packet.dll

dlltool --as-flags=--64 -m i386:x86-64 -k --output-lib libwpcap.a --input-def wpcap.def
dlltool --as-flags=--64 -m i386:x86-64 -k --output-lib libpacket.a --input-def packet.def

# copy to c:\WpdPack\Lib\x64
copy *.a ..\Lib\x64\
```
