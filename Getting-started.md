You can download the GUI from https://github.com/steeviebops/hacktv-gui/releases - you just need the latest hacktv-gui.jar file.

To use it, you'll need version 11 or later of the Java runtime environment (JRE) and a copy of hacktv. Please select your operating system below for more details:

[Linux](#linux-installation)<br>
[Windows](#windows-installation)<br>
[MacOS](#macos-installation)<br>

## Linux installation
You can use your package manager to install the JRE if you don't already have one. While hacktv-gui only requires version 11 of the JRE, the v11 package has been removed from some package managers. Version 17 has been tested, so this should be a drop-in replacement. On Debian or its derivatives, such as Ubuntu or Linux Mint, you can use the commands below to install. 

`sudo apt update`<br>
`sudo apt install openjdk-17-jre`

For Fedora, the following should work

`sudo dnf install java-11-openjdk.x86_64`

You'll also need a copy of hacktv. For Debian-based Linux distros (e.g. Ubuntu, Linux Mint, Pop!_OS, Zorin, etc), you can install a packaged build of hacktv from apt as follows. At the time of writing (January 2024), the packaged build on apt for Debian is from January 2023, so will not contain any features or fixes added after this date.

`sudo apt update`<br>
`sudo apt install hacktv`

For other distros, or if you want the latest features, you may need to compile hacktv from source, see [here]('compiling-hacktv-for-linux) for instructions.

**Note:** hacktv-gui, by default, looks in the /usr/local/bin directory for hacktv, which is where it will go if compiled from source. However, the package manager will install it to /usr/bin instead. In this case, you will need to go to the GUI Settings tab and browse to this location.

To run hacktv-gui, run either the command below from the directory where hacktv-gui.jar is located:

`java -jar hacktv-gui.jar`

## Windows installation
For Windows, support is more limited. Some features are unavailable, but most of it works just fine.
<br><br>
You will need to download the JRE from https://adoptium.net/temurin/releases/?os=windows&package=jre&version=17. Installation is simple, download the MSI and double-click it.
<br><br>
Once the JRE is installed, you will need a copy of hacktv. You can download a pre-compiled build from the GUI Settings tab in the GUI application. Alternatively, you can download them from below:
<br><br>
fsphil: https://onedrive.live.com/download?resid=3B8F875287BC6601%217039&authkey=!ALgWHhPB50SLYso<br>
Captain Jack: https://onedrive.live.com/download?resid=3B8F875287BC6601%217040&authkey=!ALVUZc72L6Gcirs
<br><br>
This Windows build is maintained by myself and may not be fully up to date, but I try to keep up with updates. Once downloaded, save it in a known location, the same folder as the hacktv-gui.jar file is fine.

To run hacktv-gui, just double-click the hacktv-gui.jar file.

## MacOS installation
_**This section is incomplete**_<br>
MacOS is a hybrid of the two above. You can download the JRE from https://adoptium.net/temurin/releases/?os=mac&package=jre&version=17. Unfortunately, hacktv is not available as a binary on MacOS so has to be compiled from source.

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
