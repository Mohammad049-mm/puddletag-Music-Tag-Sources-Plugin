# Music Tag Sources Plugin

Eine kostenlose Erweiterung für puddletag (ab Version 2.5.0). Sie lädt Song-Infos, Cover und Texte aus vier Online-Diensten herunter. Du brauchst dafür weder eine Anmeldung noch einen API-Schlüssel.

## Enthaltene Dienste

* **YouTube Music:** Findet fast jedes Lied inklusive Cover, auch Live-Aufnahmen und internationale Titel.
* **iTunes:** Bietet verlässliche Basisdaten sowie Cover-Bilder in guter Auflösung.
* **Deezer:** Ergänzt den Katalog um weitere internationale Tracks, Disk-Nummern und Bilder.
* **LRCLIB:** Lädt komplette Songtexte herunter und speichert sie direkt in den Metadaten.

## Besondere Funktionen

* **Schlaue Suche:** Das Tool nutzt vorhandene Tags oder liest bei leeren Dateien einfach den Dateinamen aus.
* **Sofort einsatzbereit:** Alle vier Quellen laufen direkt nach dem Einrichten ohne eigene Konten.
* **Alles dabei:** Nötige Zusatzpakete wie `requests` und `ytmusicapi` liegen dem Download bereits bei.

## Einrichtung (Flatpak)

1. Lade die aktuelle ZIP-Datei aus dem [GitHub-Repository](https://github.com) herunter.
2. Entpacke die ZIP-Datei in den Flatpak-Plugin-Ordner und richte die Python-Pfad-Brücke ein:

```bash
# 1. ZIP in den Flatpak-Plugin-Ordner entpacken
mkdir -p ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins
unzip ~/Downloads/puddletag-plugin.zip -d ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins/

# 2. Python-Pfad-Brücke für puddletag 2.5.0 anlegen
USER_SITE="\$HOME/.var/app/net.puddletag.puddletag/data/python/lib/python3.13/site-packages"
mkdir -p "\$USER_SITE"
echo "import os, sys; sys.path.append('/app/lib/python3.13/site-packages'); import puddlestuff.plugins; puddlestuff.plugins.__path__.append(os.path.expanduser('~/.var/app/net.puddletag.puddletag/data/puddletag/plugins'))" > "\$USER_SITE/puddletag_plugins.pth"
```

3. Öffne puddletag, gehe zu **Bearbeiten -> Einstellungen -> Plugins** und setze den Haken bei **Musixmatch Tag Source** (dieser interne Name wird aktuell noch genutzt). Starte das Programm danach neu.

## Einrichtung (Standard-Paket)

Falls du puddletag direkt über deine Paketverwaltung installiert hast:

1. Erstelle das Plugin-Verzeichnis (falls noch nicht vorhanden) und entpacke die heruntergeladene ZIP-Datei direkt dorthin:

```bash
mkdir -p ~/.local/share/puddletag/plugins/
unzip ~/Downloads/puddletag-plugin.zip -d ~/.local/share/puddletag/plugins/
```

2. Öffne puddletag, gehe zu **Bearbeiten -> Einstellungen -> Plugins**, setze den Haken bei **Musixmatch Tag Source** und starte das Programm neu.

## Nutzung

1. Öffne das Fenster für Tag-Quellen über `Strg + T`.
2. Wähle oben links einen der vier neuen Dienste aus.
3. Markiere deine Musikdateien und klicke auf **Search**.
4. Prüfe die gefundenen Daten und speichere sie mit `Strg + S`.
# Music Tag Sources Plugin

Eine kostenlose Erweiterung für puddletag (ab Version 2.5.0). Sie lädt Song-Infos, Cover und Texte aus vier Online-Diensten herunter. Du brauchst dafür weder eine Anmeldung noch einen API-Schlüssel.

## Enthaltene Dienste

* **YouTube Music:** Findet fast jedes Lied inklusive Cover, auch Live-Aufnahmen und internationale Titel.
* **iTunes:** Bietet verlässliche Basisdaten sowie Cover-Bilder in guter Auflösung.
* **Deezer:** Ergänzt den Katalog um weitere internationale Tracks, Disk-Nummern und Bilder.
* **LRCLIB:** Lädt komplette Songtexte herunter und speichert sie direkt in den Metadaten.

## Besondere Funktionen

* **Schlaue Suche:** Das Tool nutzt vorhandene Tags oder liest bei leeren Dateien einfach den Dateinamen aus.
* **Sofort einsatzbereit:** Alle vier Quellen laufen direkt nach dem Einrichten ohne eigene Konten.
* **Alles dabei:** Nötige Zusatzpakete wie `requests` und `ytmusicapi` liegen dem Download bereits bei.

## Einrichtung (Flatpak)

1. Lade die ZIP-Datei (`puddletag-plugin.zip`) oben aus dem Repository (oder aus den **Releases**) herunter.
2. Entpacke die Datei in den Flatpak-Plugin-Ordner und richte die Python-Pfad-Brücke ein:

```bash
# 1. ZIP in den Flatpak-Plugin-Ordner entpacken
mkdir -p ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins
unzip ~/Downloads/puddletag-plugin.zip -d ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins/

# 2. Python-Pfad-Brücke für puddletag 2.5.0 anlegen
USER_SITE="\$HOME/.var/app/net.puddletag.puddletag/data/python/lib/python3.13/site-packages"
mkdir -p "\$USER_SITE"
echo "import os, sys; sys.path.append('/app/lib/python3.13/site-packages'); import puddlestuff.plugins; puddlestuff.plugins.__path__.append(os.path.expanduser('~/.var/app/net.puddletag.puddletag/data/puddletag/plugins'))" > "\$USER_SITE/puddletag_plugins.pth"
```

3. Öffne puddletag, gehe zu **Bearbeiten -> Einstellungen -> Plugins** und setze den Haken bei **Musixmatch Tag Source** (dieser interne Name wird aktuell noch genutzt). Starte das Programm danach neu.

## Einrichtung (Standard-Paket)

Falls du puddletag direkt über deine Paketverwaltung installiert hast:

1. Lade die ZIP-Datei (`puddletag-plugin.zip`) herunter, erstelle das Plugin-Verzeichnis und entpacke die Datei dorthin:

```bash
mkdir -p ~/.local/share/puddletag/plugins/
unzip ~/Downloads/puddletag-plugin.zip -d ~/.local/share/puddletag/plugins/
```

2. Öffne puddletag, gehe zu **Bearbeiten -> Einstellungen -> Plugins**, setze den Haken bei **Musixmatch Tag Source** und starte das Programm neu.

## Nutzung

1. Öffne das Fenster für Tag-Quellen über `Strg + T`.
2. Wähle oben links einen der vier neuen Dienste aus.
3. Markiere deine Musikdateien und klicke auf **Search**.
4. Prüfe die gefundenen Daten und speichere sie mit `Strg + S`.
