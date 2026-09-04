You can download the GUI from https://github.com/steeviebops/hacktv-gui/releases. 

Please select your operating system below for more details:

[Linux](#linux-installation)<br>
[Windows](#windows-installation)<br>
[MacOS](#macos-installation)<br>

## Linux installation
Download and extract the hacktv-gui.zip file from the link at the top of this page. 

To use it, you'll need version 21 or later of the Java runtime environment (JRE). You can use your package manager to install the JRE if you don't already have one. On Debian-based Linux distros (e.g. Ubuntu, Linux Mint, Pop!_OS, Zorin, etc), you can use the commands below to install. 

`sudo apt update`<br>
`sudo apt install openjdk-21-jre`

For Fedora, the following should work

`sudo dnf install java-21-openjdk.x86_64`

You'll also need a copy of hacktv. For Debian-based Linux distros, you can install a packaged build of hacktv from apt as follows. At the time of writing (September 2026), the packaged build on apt for Debian is from February 2025, so will not contain any features or fixes added after this date.

`sudo apt update`<br>
`sudo apt install hacktv`

For other distros, or if you want the latest features, you may need to compile hacktv from source, see <a href="https://github.com/steeviebops/hacktv-gui/wiki/Developer-documentation%3A-Compiling-hacktv">here</a> for instructions.

**Note:** hacktv-gui, by default, looks in the /usr/local/bin directory for hacktv, which is where it will go if compiled from source. If not found there, it will look in /usr/bin instead; this is where the package manager will install it.

To run hacktv-gui, run either the command below from the directory where hacktv-gui.jar is located:

`java -jar hacktv-gui.jar`

## Windows installation
Windows users should use the installer that is appropriate to your processor type (x64 or ARM64). No administrator rights are required as it installs to the local user profile by default.

The installer will give you two options: **Standard installation** or **Portable installation**.

- **Standard** will install hacktv-gui to the %appdata% folder for the current user, create Start menu shortcuts, associate files with the .htv extension to hacktv-gui, as well as write uninstall information to the system.
- **Portable** will only extract the hacktv-gui files to the specified folder. It will not create any shortcuts, file associations or uninstall information. To uninstall it, just delete the folder. If you want to remove all settings too, choose the "Reset settings" button on the GUI Settings tab before deleting.

For Windows, support is more limited. Some features are unavailable, such as SoapySDR support.

## MacOS installation
Download and extract the hacktv-gui.zip file from the link at the top of this page. 

You can download the JRE from https://adoptium.net/temurin/releases/?os=mac&package=jre&version=21. Choose the correct version for your processor type (Intel or Apple Silicon). Unfortunately, hacktv is not available as a binary on MacOS so has to be compiled from source, see <a href="https://github.com/steeviebops/hacktv-gui/wiki/Developer-documentation%3A-Compiling-hacktv">here</a> for instructions.

## YouTube support
To use yt-dlp features such as streaming videos directly from YouTube, a copy of yt-dlp (https://github.com/yt-dlp/yt-dlp/releases/) is required. This can be located either in your system path or placed in the same directory as the hacktv-gui JAR file.

## Supported devices
To use hacktv, you will need the at least one of the following devices:

- [HackRF One](https://greatscottgadgets.com/hackrf/one/). Supports output on almost any RF channel thanks to its wide range.
- [USB VGA adapters based on the Fresco Logic FL2000 chipset](https://osmocom.org/projects/osmo-fl2k/wiki). Officially baseband only, but can be experimented with on RF by using the Offset option. **Do not connect the output of the FL2000 to an aerial as it is extremely noisy.**
- Any SDR device compatible with [SoapySDR](https://github.com/pothosware/SoapySDR/). Not supported on Windows.

## Compiling hacktv-gui (optional)
The GUI itself is created in NetBeans with the Maven build environment. If you want to compile it yourself, you can open the project in the NetBeans IDE or run the commands below.

`git clone https://github.com/steeviebops/hacktv-gui.git`<br>
`cd hacktv-gui`
`mvn package`

This should create a hacktv-gui.jar file inside the hacktv-gui/target directory, with its dependencies in the hacktv-gui/target/lib directory.
