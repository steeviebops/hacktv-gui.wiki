To use this GUI, you'll need version 11 or later of the Java runtime environment (JRE) and a copy of hacktv.

## Java Runtime Environment installation
For Linux-based systems, you can use your package manager to install the JRE if you don't already have one. On Debian or its derivatives, such as Ubuntu or Linux Mint, you can use the commands below to install:

`sudo apt update`<br>
`sudo apt install openjdk-11-jre`

For Windows or macOS, the easiest way to get it is to download it from https://adoptium.net/. Any version from 11 or later should work fine.

## hacktv installation
You'll need a copy of hacktv, either from https://github.com/fsphil/hacktv/ or https://github.com/captainjack64/hacktv/. For most users, I recommend the fsphil build as it is generally more stable and up to date, but is lacking some of the additional features of the Captain Jack build.

- For Windows, you can download a pre-compiled build of hacktv from the GUI Settings tab in the GUI application. This build is maintained by myself and may not be fully up to date, but I try to keep up with updates.

- For Debian-based Linux distros, you can install a packaged version of hacktv from apt as follows. At the time of writing this section (December 2023), the packaged build on apt is from February 2022 so will not contain any features or fixes added after this date.<br><br>
`sudo apt update`<br>
`sudo apt install hacktv`
<br><br>**Note:** hacktv-gui, by default, looks in the /usr/local/bin directory for hacktv, which is where it will go if compiled from source. However, the package manager will install it to /usr/bin instead. In this case, you will need to go to the GUI Settings tab and browse to this location.
<br><br>
For other distros, you may need to compile hacktv from source, see below for instructions.

## YouTube support
To use yt-dlp features such as streaming videos directly from YouTube, a copy of yt-dlp (https://github.com/yt-dlp/yt-dlp/releases/) is required. This can be located either in your system path or placed in the same directory as the hacktv-gui JAR file.

## Supported devices
To use hacktv, you will need the at least one of the following devices:

- [HackRF One](https://greatscottgadgets.com/hackrf/one/). Supports output on almost any RF channel thanks to its wide range.
- [USB VGA adapters based on the Fresco Logic FL2000 chipset](https://osmocom.org/projects/osmo-fl2k/wiki). Officially baseband only, but can be experimented with on RF by using the Offset option. **Do not connect the output of the FL2000 to an aerial as it is extremely noisy.**
- Any SDR device compatible with [SoapySDR](https://github.com/pothosware/SoapySDR/). Not supported on Windows.

## Compiling hacktv for Linux
If your distro doesn't have a package, or you want the latest features, you will need to be compile hacktv from source. Below are some examples of how to compile it, and the pre-requisites required.

Debian and derivatives:<br>

`sudo apt update`<br>
`sudo apt install libc-dev g++ build-essential git hackrf libhackrf-dev libavutil-dev libavdevice-dev libswresample-dev libswscale-dev libavformat-dev libavcodec-dev libfreetype6-dev`<br>
`git clone https://github.com/captainjack64/hacktv.git`<br>
`cd hacktv`<br>
`make`<br>
`sudo make install`<br>

This will install hacktv to /usr/local/bin.



### SoapySDR
If you need SoapySDR or fl2k support, you will need to compile these before building hacktv.

`git clone https://github.com/pothosware/SoapySDR.git`<br>
`mkdir SoapySDR/build`<br>
`cd SoapySDR/build`<br>
`cmake .. -DCMAKE_BUILD_TYPE=Release -DPYTHON_INSTALL_DIR=/usr/lib/python3.8/dist-packages`<br>
`make -j4`<br>
`sudo make install`<br>
`sudo ldconfig`<br>
`SoapySDRUtil --info`<br>

### osmo-fl2k (for FL2000-based VGA adapters)

`sudo apt-get install libusb-1.0-0-dev`<br>
`git clone git://git.osmocom.org/osmo-fl2k.git`<br>
`mkdir osmo-fl2k/build`<br>
`cd osmo-fl2k/build`<br>
`cmake ../ -DINSTALL_UDEV_RULES=ON`<br>
`make -j 3`<br>
`sudo make install`<br>
`sudo ldconfig`<br>

## Compiling hacktv for Windows
Compiling hacktv for Windows isn't essential, because you can download it from the GUI Settings tab in hacktv-gui. But if you want to do it, here's how. You'll still need some form of Linux, such as Ubuntu or Windows Subsystem for Linux (WSL). Fedora currently doesn't work but it's under investigation.

Debian and derivatives (including WSL):

`sudo apt update`<br>
`sudo apt install gcc-mingw-w64-x86-64 g++-mingw-w64-x86-64 mingw-w64-tools git make libtool cmake yasm nasm patch dpkg-dev`<br>
`git clone https://github.com/captainjack64/hacktv.git`<br>
`cd hacktv/src`<br>
`./build_win64.sh`<br>

Fedora:

`sudo dnf install https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm`<br>
`sudo dnf install https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm`<br>
`sudo dnf install ffmpeg`<br>
`sudo dnf install git make libtool mingw64-gcc mingw64-gcc-c++ mingw64-winpthreads-static mingw64-pkg-config cmake yasm nasm patch`<br>
`sudo dnf install hackrf-devel osmo-fl2k-devel SoapySDR-devel ffmpeg-devel`<br>
`git clone https://github.com/captainjack64/hacktv.git`<br>
`cd hacktv/src`<br>
`./build_win64.sh`<br>

This will produce a hacktv.exe file in the hacktv directory that was created by the git command. The Windows build also includes support for FL2000 devices.

## Compiling hacktv-gui (optional)
The GUI itself is created in NetBeans with the Ant build environment. If you want to compile it yourself, you can open the project in the NetBeans IDE or run the commands below.

`git clone https://github.com/steeviebops/hacktv-gui.git`<br>
`ant -f hacktv-gui -Dnb.internal.action.name=rebuild clean jar`

This should create a hacktv-gui.jar file inside the hacktv-gui/dist directory.