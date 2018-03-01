
# Checkstyle 
 
Im `codingstyle` Ordner liegt die Checkstylekonfigurationsdatei `google_checkstyle.xml`. Diese wird von Maven verwendet, um vor jedem Buildvorgang die Wohlgeformtheit unseres Codes zu prüfen. Bitte geht sicher, dass ihr vor jedem   commit euren Code dementsprechend angepasst habt, um einerseits eine gewiße Codequalität zu gewährleisten und, andererseits, das mergen/diffen einfacher zu machen. 
 
Es gibt für alle gängigen IDEs das Feature, die Checkstylekonfiguration zu importieren und dann per autoformattierung anzuwenden. 
 
### IntelliJ 
Preferences -> Editor -> Code Style -> Java -> 'Zahnrad neben Scheme' -> Import Scheme -> CheckStyle Configuration  
 
### Eclipse 
Preferences -> Checkstyle -> Global Check Configurations -> Google Checks (Built-In Configuration) -> Set as Default 
 
# AutoDoc 
Es könnte unter Umständen auch hilfreich sein, ein Tool zu automatischen Generierung von JDoc heranzuziehen. Hierfür bietet sich eventuell [JAutoDoc](https://sourceforge.net/projects/jautodoc/files/) für Eclipse an.
 