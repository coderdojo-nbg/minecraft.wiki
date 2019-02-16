# Installation von Spigot unter Linux

**gestestet unter Ubuntu 16.04 und 16.10**

## Einleitung

Folgende Software wird benötigt:

* **Java**: Es wird ein Java-Development-Kit benötigt (JDK) für Spigot benötigt.
* **Spigot**: Die Minecraft-Server-Software, die lokal läuft. 
* **git**: wird als Hilfstool benötigt

Damit alles ordentlich zusammenarbeitet, müssen die Versionen von
Minecraft und Spigot zusammenpassen. Die aktuellste Version von Spigot unterstützt normalerweise die aktuellste Version von Minecraft. 
Wenn Plugins verwendet werden sollen (z.B. für JavaScript oder Python) muss eventuell eine ältere Version von Spigot installiert werden, da die Plugins nicht immer zeitnah aktualisiert werden. 

Die Java-Version sollte aktuell sein, da Minecraft mit alten Versionen nicht funktioniert.

Für die Installation muss mit der Konsole (Terminal) gearbeitet werden. Unter Ubuntu kann diese mit der Tastenkombination "Strg-Alt-T" geöffnet werden.

## Installation der benötigten Pakete

Unter Ubuntu oder anderen Debian-basierten Distributionen folgende Befehle auf der Konsole eingeben. Dabei wird man dem Passwort gefragt.

```bash
sudo apt-get install git
sudo apt-get install openjdk-8-jdk
```

## Verzeichnis anlegen

Spigot wird nicht systemweit installiert, daher ist es sinnvoll eine
eigenes Verzeichnis anzulegen:

```bash
mkdir Spigot
cd Spigot
```

## Spigot installieren und konfigurieren

Auf der Konsole folgende Befehle ausführen:

```bash
git config --global --unset core.autocrlf
wget https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar
java -jar BuildTools.jar
```
Dieser Prozess dauert eine Weile.

Wenn die Installation erfolgreich war, muss der Server konfiguriert
werden. In unserem Verzeichnis liegt nun eine Datei mit Namen "spigot-XXXXX.jar" wobei "XXXX" die Version angibt, z.B. "spigot-1.12.jar". Diese Datei muss nun ausgeführt werden. Der folgende Befehl muss also mit der entsprechenden Version ausgeführt werden.

```bash
java -jar ./spigot-1.12.jar
```

Der Server startet jetzt nicht, sondern gibt eine Fehlermeldung aus, weil
die EULA-Lizenz noch nicht akzeptiert wurde. Es wurde in unserem Verzeichnis eine Datei
"eula.txt" erstellt. In dieser muss **eula=false** zu **eula=true**
geändert werden. Dafür die Datei in einem Texteditor, z.B. `vim` oder `gedit`
öffnen und die entsprechende Textzeile ändern.

Den Server neu starten (Befehl wie oben), nun sollte es funktionieren. Den Server kann man durch Eingabe von `stop` beenden.

In der Datei "server.properties" kann jetzt die Serverkonfig angepasst
werden. Folgende Eigenschaften sind möglicherweise interessant.

| Befehl   | Bedeutung    | Optionen |
| -------- | ------------ | -------- |
| allow-nether | Nether erlauben | true, false |
| allow-flight | Fliegen erlauben | true, false |
| level-type | Aussehen der Welt | FLAT, AMPLIFIED, LARGEBIOMES, CUSTOMIZED |
| force-gamemode | alle Spieler auf dem Server müssen den vorgegebenen Modus spielen | true, false |
| pvp | Spieler-gegen-Spieler erlauben | true, false |
| diffculty | Schwierigkeit | 0 (peaceful), 1 (easy), 2 (normal) , 3 (hard |
| gamemode | Spielmodus | 0 (survival), 1 (creative), 2 (adventure) |
| spawn-monsters | böse Mobs spawnen (ungefährliche Mobs spawnen immer) | true, false |

Diese Eigenschaften werden beim Start des Servers geladen. Wenn der
Server läuft, können bestimmte Eigenschaften geändert werden. Alle
Befehle können durch Eingabe von `help` auf der Konsole aufgerufen
werden. Zum Beispiel kann die Schwierigkeit durch Eingabe von
`difficulty 1` auf "easy" geändert werden. 

Für weitere Informationen siehe das [Spigot-Wiki](https://www.spigotmc.org/wiki/spigot/). 

