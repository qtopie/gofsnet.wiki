Welcome to the gofsnet wiki!

# Build gofsnet 
**Steps**
* Install [golang](https://golang.org/doc/install) and [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* Install the libpcap dependency
* Build gofsnet with `go install` or simply `go build`

## 1. Preparement
### On Linux
```shell
    # Get the gopacket package from GitHub
    go get github.com/google/gopacket
    # Pcap dev headers might be necessary
    sudo apt-get install libpcap-dev
```

## On Windows (`gendef` and `ddltool` required)
### Install libpcap dependencies on Windows
* Download and install [winpcap](https://www.winpcap.org/install/default.htm)
* Download [**winpcap Developer's Pack**](https://www.winpcap.org/devel.htm) and extracted it to the root directory of disk c.
* Download [MinGW from sourceforge](https://sourceforge.net/projects/mingw/)
* Install the MinGW with **gendef** extension.
* Download [TDM-GCC from sourceforge](https://sourceforge.net/projects/tdm-gcc/) and install.

**Script to build `.a` library files**
``` 
You should select all packages and install mingw32-gendef package.
click Installation --> apply


# under wpdpack
mkdir temp && cd temp
set path=[PATH-TO-TDM-GCC]\bin;%path%
set path=[PATH-TO-MINGW]\bin;%path%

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

## 2. Build executable program
Download source code and run `go build` in root directory to generate executable file.

Or just run `go get -u -v github.com/artificerpi/gofsnet`, it will generate the target file under `$GOPATH/bin` .