
# Checkstyle 
 
Im `codingstyle` Ordner liegt die Checkstylekonfigurationsdatei `google_checkstyle.xml`. Diese wird von Maven verwendet, um vor jedem Buildvorgang die Wohlgeformtheit unseres Codes zu prüfen. Bitte geht sicher, dass ihr vor jedem commit euren Code dementsprechend angepasst habt, um einerseits eine gewiße Codequalität zu gewährleisten und, andererseits, das mergen/diffen einfacher zu machen. Um den checker aufzurufen, muss `mvn validate` im Rootverzeichniss ausgeführt werden.
 
Es gibt für alle gängigen IDEs das Feature, die Checkstylekonfiguration zu importieren und dann per autoformattierung anzuwenden. 

Wem es zu mühsehlig ist, ständig `maven validate` auszuführen, für den gibt es auch IDE support um die gefundenen Issues anzuzeigen und, im gegensatz zum Mavenreport, auch direkt anspringbar zu machen.
 
### IntelliJ IDEA

#### Auto-formatter einrichten
Preferences -> Editor -> Code Style -> Java -> 'Zahnrad neben Scheme' -> Import Scheme -> CheckStyle Configuration  

#### Checkstyle support
[Plugin](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea)

Einfach das checkstyle file in den Optionen registrieren und dann im zugehörigen Toolview ausführen.
 
### Eclipse 

#### Checksyle support
Für Eclipse habe ich dieses [Plugin](https://checkstyle.github.io/eclipse-cs/#!/) gefungen. Es scheint mir noch etwas hilfreicher als das für IntelliJ IDEA
Dann:
Preferences -> Checkstyle -> Global Check Configurations -> Google Checks (Built-In Configuration) -> Set as Default 

#### Auto-formatter einrichten
Preferences -> Java -> Code Style -> Formatter
Dann diesen Style importieren:
https://raw.githubusercontent.com/google/styleguide/gh-pages/eclipse-java-google-style.xml

# AutoDoc 
Es könnte unter Umständen auch hilfreich sein, ein Tool zu automatischen Generierung von JDoc heranzuziehen. Hierfür bietet sich eventuell [JAutoDoc](https://sourceforge.net/projects/jautodoc/files/) für Eclipse an.
 