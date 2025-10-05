![hacktv-gui_flatlaf_ubuntu](https://user-images.githubusercontent.com/63594876/196790374-55f9fc78-4c10-4353-b52a-9438b0729b3e.png)

hacktv-gui now fully supports the [FlatLaf](https://www.formdev.com/flatlaf/) look and feel. This is an optional extra that gives the application a more modern appearance as well as supporting dark mode. To use it, on Windows, simply download the hacktv-gui installer from <a href="https://github.com/steeviebops/hacktv-gui-installer/releases/latest/">here</a>. For other operating systems, you'll need to jump through a few hoops as follows...

### How to enable
Download FlatLaf from https://repo1.maven.org/maven2/com/formdev/flatlaf/3.5.4/flatlaf-3.5.4.jar. If you want the IntelliJ pack, which provides a large number of additional themes, you will also need to download that from https://repo1.maven.org/maven2/com/formdev/flatlaf-intellij-themes/3.5.4/flatlaf-intellij-themes-3.5.4.jar. Once you have the JAR files, place them somewhere convenient.
You'll now need to launch the application in a different way. Instead of using java -jar <path to jar>, you'll need to use the -classpath (or -cp) option instead. The example below assumes that all files are in the same directory. If they are not, you'll need to specify their full paths.

Unix/Linux-based systems (without IntelliJ themes):<br>
**java -cp hacktv-gui.jar:flatlaf-3.5.4.jar ie.bops.hacktvgui.GUI**

Unix/Linux-based systems (with IntelliJ themes):<br>
**java -cp hacktv-gui.jar:flatlaf-3.5.4.jar:flatlaf-intellij-themes-3.5.4.jar ie.bops.hacktvgui.GUI**

On Windows, replace the colon with a semicolon as follows:<br>
**java -cp hacktv-gui.jar;flatlaf-3.5.4.jar ie.bops.hacktvgui.GUI**
<br>or<br>
**java -cp hacktv-gui.jar;flatlaf-3.5.4.jar;flatlaf-intellij-themes-3.5.4.jar ie.bops.hacktvgui.GUI**

_**For versions older than 2025-10-05, replace ie.bops.hacktvgui.GUI with com.steeviebops.hacktvgui.GUI**_

Another option is to edit the META-INF/MANIFEST.MF file inside hacktv-gui.jar and add the path to the FlatLaf JAR file to the "Class-Path:" setting. This will allow you to run the application via java -jar as it did before.

If everything was done correctly, you should now see the FlatLaf options in the Theme dropdown menu on the GUI Settings tab. Version 3.0 supports additional macOS-style themes, named Cupertino. These will be available if a version 3.0 or later JAR is used.

### Notes
If you select a FlatLaf theme and then later revert back to a version of hacktv-gui without FlatLaf support, you may find that the application will no longer launch (crashing with an OutOfBoundsException). This is a bug in earlier releases, to get around it you can use the --reset option at the command line to reset the preferences store back to defaults. Versions which support FlatLaf are aware of this and will revert to the default look and feel if the FlatLaf JAR is not present. If you have direct access to the preferences store, removing the LookAndFeel setting or setting it to 0 will work around the issue.