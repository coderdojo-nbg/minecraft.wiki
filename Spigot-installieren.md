# Installation von Spigot unter Linux

**gestestet unter Ubuntu 16.04 und 16.10**

## Einleitung

Folgende Software wird benötigt:

* **Java**: Es wird ein Java-Development-Kit benötigt (JDK) für Spigot benötigt.
* **Spigot**: Die Minecraft-Server-Software, die lokal läuft. Python benötigt dies um mit der Minecraft-API arbeiten zu können
* **git**: wird als Hilfstool benötigt

Damit alles ordentlich zusammenarbeitet, müssen die Versionen von
Minecraft und Spigot zusammenpassen. Die aktuellste Version von Spigot unterstützt normalerweise die aktuellste Version von Minecraft. 
Wenn Plugins verwendet werden sollen (z.B. für JavaScript oder Python) muss eventuell eine ältere Version von Spigot installiert werden, da die Plugins nicht immer zeitnah aktualisiert werden. 

Die Java-Version sollte halbwegs aktuell sein, da sowohl RaspberryJuice als auch Minecraft mit alten Versionen nicht korrekt arbeiten.

## Installation der benötigten Pakete

Unter Ubuntu oder anderen Debian-basierten Distributionen folgende Befehle auf der Konsole eingeben.

```bash
sudo apt-add-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
sudo apt-get install git
```

## Verzeichnis anlegen

Spigot wird nicht systemweit installiert, daher ist es sinnvoll eine
eigenes Verzeichnis anzulegen:

```bash
mkdir MinecraftMods
cd MinecraftMods
mkdir Spigot
cd Spigot
```

## Spigot installieren und konfigurieren

Die Option `--rev` gibt an welche Version von Spigot installiert
werden soll. Ohne diese Option wird automatische die aktuellste
("latest") Version installiert.

```bash
git config --global --unset core.autocrlf
wget https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar
java -jar BuildTools.jar --rev 1.12
```
Dieser Prozess dauert eine Weile.

Wenn die Installation erfolgreich war, muss der Server konfiguriert
werden.

```bash
#Starten des Servers, beachte die Version von Spigot!
java -Xms512M -Xmx1024M -jar ./spigot-1.12.jar
```

Der Server startet jetzt nicht, sondern gibt eine Fehlermeldung aus, weil
die EULA-Lizenz noch nicht akzeptiert wurde. Es wurde eine Datei
"eula.txt" erstellt. In dieser muss **eula=false** zu **eula=true**
geändert werden. Dafür die Datei in einem Texteditor, z.B. `vim` oder `gedit`
öffnen und die entsprechende Textzeile ändern.

Nun den Server neu starten, nun sollte es funktionieren. Den Server durch Eingabe von `stop` beenden.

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

# Server starten und Befehlalias

Um den Server starten, muss man in das Verzeichnis wechseln, indem es
installiert wurde. Wenn einen lokalen Befehl `spigot` möchte, um den
Server schneller zu starten, kann man sich einen Alias
anlegen. 

Angenommen das Verzeichnis mit dem Server ist *MinecraftMods/Spigot/*
und die aktuelle Version ist Spigot 1.12.

In einer Kommandozeile im Homeverzeichnis folgende Befehle ausführen.

```bash
vim .bash_aliases
# alternativ einen anderen Texteditor benutzen
```

In die Textdatei am Ende folgende Zeile einfügen (*ninja* durch
Username ersetzen).

> alias spigot='cd /home/ninja/MinecraftMods/Spigot && java -Xms512M -Xmx1024M -jar ./spigot-1.12.jar'

Anschließend die Konfig neu laden mit:
```bash
source .bash_aliases
```

Anschließend kann der Server immer mit `spigot` aufgerufen
werden. Wenn eine neue Version von Spigot installiert wird, muss die
Alias-Datei entsprechend angepasst werden.
