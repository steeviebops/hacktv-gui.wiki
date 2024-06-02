
## Compiling hacktv for Linux
If your distro doesn't have a package, or you want the latest features, you will need to be compile hacktv from source. Below are some examples of how to compile it, and the pre-requisites required.

Debian and derivatives:<br>

`sudo apt update`<br>
`sudo apt install libc-dev g++ build-essential git cmake hackrf libhackrf-dev libavutil-dev libavdevice-dev libswresample-dev libswscale-dev libavformat-dev libavcodec-dev libfreetype6-dev`<br>
`git clone https://github.com/captainjack64/hacktv.git`<br>
`cd hacktv/src`<br>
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
`git clone https://gitea.osmocom.org/sdr/osmo-fl2k.git`<br>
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