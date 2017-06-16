Ein CentauriCloud Netzwerk besteht aus verschiedenen Komponenten. Alle folgenden Komponenten werden für ein funktionsfähiges Netzwerk benötigt. Zusätzlich gibt es optionale Module, die du installieren kannst. 

## Centauri Cloud Master
Der Master ist das Herzstück der Cloud. Sein Job besteht darin, das ganze Netzwerk zu steuern und auszubalancieren. Er hat die möglichkeit Server über den verbundenen Daemon zu starten und zu stoppen. Der Master ist auch der Teil der Cloud, der über die Modulke erweiterbar ist. Als Erweiterungen bietet das Centauri Cloud Team offizielle Module an. Es besteht auch die Möglichkeit von der Community entwickelte Module zu nutzen oder eigene zu entwickeln.

Da dein Netzwerk die 24/7 verfügbar sein sollte, muss auch der Master immer laufen. 

### Templates
Templates sind im prinzip fertig eingerichtete Server Instanzen. Du kannst sie wie einen normalen Server mit Plugins und Konfiguration einstellen. Wenn der Master startet, teilt Kopien der Templates mit den verbundenen Daemons. Die Daemons können nun die voreinstellten Server starten. 

[Mehr lesen](#!)

### Module
Module können die Grundfunktionen des CentauriCloud-Masters erweitern. Es gibt offizielle Module, die vom Centauri Cloud Team entwickelt werden. Du kannst auch Module von der Community nutzen. Solltest du ein Java Entwickler sein, kannst du die CentauriCloudAPI benutzen um eigene Module zu schreiben.

[Mehr lesen](#!)

## Centauri Cloud Daemon
Der Daemon ist der Teil der Cloud, der mit dem Master verbunden ist. Den Daemon kannst du auf jeder Hardware installieren, die Java unterstützt. Der Master teilt die Templates mit allen verbundenen Daemons, so sind sie auf allen Servern verfügbar. Der Master steuert den Daemon und bestimmt welche Server gestartet werden sollen. Deshalb kannst du über Master Module das ganze Netzwerk steuern. 

Um eine Überlastung zu vermeiden, zeichnet der Daemon Nutzungsstatistiken auf und teilt diese mit dem Master. Der Master kann so konfiguriert werden, dass er selbst entscheidet, ob ein Deamon noch einen Server starten kann oder nicht. Die Server, auf denen der Daemon läuft, können vollkommen unabhängig vom Master sein. Allerdings muss er mit dem Master und dem Rest des Netzwerken kommunizieren können.

## Cenauri Cloud Spigot-Connector
Der Spigot Connector ist ein Spigot Plugin. Es muss mit jedem gestarteten Spigot Server geladen werden. Der Job des Plugins besteht darin, mit dem Master Server zu kommunizieren und Befehle entgegen zu nehmen. Jegliche direkte interaktion mit einem Minecraft Server findet über das Plugin statt.

## Centauri Cloud Bungee-Connector
Der BungeeCord Connector ist ähnlich wie der Spigot Connector. Sein Job besteht auch darin, mit dem Master Server zu kommunizieren. Der Master Server teilt dem BungeeCord Server mit, welche Spigot instanzen gerade gestartet sind. Diese werden dann dynamisch zur Lobby-Liste hinzugefügt. Sobald ein Server stoppt wird er von dort auch wieder entfernt. 