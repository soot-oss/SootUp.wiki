Eclipse and IntelliJ have differing formatter implementations that make cross-IDE development difficult. For this project, we are using the Google Java Code Style, for which official plugins for IntelliJ and Eclipse are available. These replace the formatter implementations while maintaining the original hotkeys and menu items for them.

# IntelliJ
1. Open IntelliJ and navigate to `File > Settings > Plugins`.
2. Search for the plugin `google-java-format` and install it.
3. Restart IntelliJ and open the Soot project.
4. Navigate to `File > Settings > Other Settings > google-java-format Settings` and enable the plugin.
5. Download the [IntelliJ Java Google Style file](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml).
6. Navigate to `File > Settings > Editor > Code Style > Java` and click on the configuration button next to the scheme at the top. Select `Import From > IntelliJ IDEA Code Style XML` and open the downloaded XML file. This step is necessary to ensure a correct order of package imports.
7. Confirm the change and save the settings.

# Eclipse

1. Download [version 1.7](https://github.com/google/google-java-format/files/2774507/google-java-format-eclipse-plugin-1.7.0.jar.zip) of the Eclipse `google-java-format` plugin.
2. Extract the `google-java-format-eclipse-plugin_1.7.0.jar` in it into the `dropins` folder of your Eclipse installation. 
3. Open Eclipse, navigate to `Window > Preferences > Java > Code Style > Formatter > Formatter Implementation` and switch to `google-java-format` as the formatter implementation.