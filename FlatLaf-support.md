![hacktv-gui_flatlaf_ubuntu](https://user-images.githubusercontent.com/63594876/196790374-55f9fc78-4c10-4353-b52a-9438b0729b3e.png)

hacktv-gui now fully supports the [FlatLaf](https://www.formdev.com/flatlaf/) look and feel. This is an optional extra that gives the application a more modern appearance as well as supporting dark mode. To use it, you'll need to jump through a few hoops as follows...

### How to enable
Download FlatLaf from https://search.maven.org/artifact/com.formdev/flatlaf/2.2/jar. Once you have the JAR file, place it somewhere convenient.
You'll now need to launch the application in a different way. Instead of using java -jar <path to jar>, you'll need to use the -classpath (or -cp) option instead. The example below assumes that both files are in the same directory. If they are not, you'll need to specify their full paths.

Unix/Linux-based systems:<br>
**java -cp hacktv-gui.jar:flatlaf-2.2.jar com.steeviebops.hacktvgui.GUI**

On Windows, replace the colon with a semicolon as follows:<br>
**java -cp hacktv-gui.jar;flatlaf-2.2.jar com.steeviebops.hacktvgui.GUI**

Another option is to edit the META-INF/MANIFEST.MF file inside hacktv-gui.jar and add the path to the FlatLaf JAR file to the "Class-Path:" setting. This will allow you to run the application via java -jar as it did before.

If everything was done correctly, you should now see the FlatLaf options in the Theme dropdown menu on the GUI Settings tab.

### Notes
If you select a FlatLaf theme and then later revert back to a version of hacktv-gui without FlatLaf support, you may find that the application will no longer launch (crashing with an OutOfBoundsException). This is a bug in earlier releases, to get around it you can use the --reset option at the command line to reset the preferences store back to defaults. Versions which support FlatLaf are aware of this and will revert to the default look and feel if the FlatLaf JAR is not present. If you have direct access to the preferences store, removing the LookAndFeel setting or setting it to 0 will work around the issue.

Version 2.2 of FlatLaf works the best. I have tested later versions but they return an illegal reflective access operation error in the console on startup so I don't recommend using them.

macOS is not supported because this always uses the default look and feel.