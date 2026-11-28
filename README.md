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

1. Lade das Projekt herunter und wechsle in den Ordner:
```bash
git clone https://github.com
cd puddletag-Music-Tag-Sources-Plugin
```

# 1. ZIP in den Flatpak-Plugin-Ordner entpacken
mkdir -p ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins
unzip ~/Downloads/musixmatch-puddletag-plugin.zip -d ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins/

# 2. Python-Pfad-Brücke für puddletag 2.5.0 anlegen
USER_SITE="$HOME/.var/app/net.puddletag.puddletag/data/python/lib/python3.13/site-packages"
mkdir -p "$USER_SITE"
echo "import os, sys; sys.path.append('/app/lib/python3.13/site-packages'); import puddlestuff.plugins; puddlestuff.plugins.__path__.append(os.path.expanduser('~/.var/app/net.puddletag.puddletag/data/puddletag/plugins'))" > "$USER_SITE/puddletag_plugins.pth"
```

3. Öffne puddletag, gehe zu **Bearbeiten -> Einstellungen -> Plugins** und setze den Haken bei **Musixmatch Tag Source** (dieser interne Name wird aktuell noch genutzt). Starte das Programm danach neu.


4. Öffne puddletag, gehe zu **Bearbeiten -> Einstellungen -> Plugins** und setze den Haken bei **Musixmatch Tag Source** (dieser interne Name wird aktuell noch genutzt). Starte das Programm danach neu.

##Einrichtung (Standard-Paket)

Falls du puddletag direkt über deine Paketverwaltung installiert hast:

1. Erstelle das Plugin-Verzeichnis (falls noch nicht vorhanden) und entpacke die ZIP-Datei direkt dorthin:
```bash
mkdir -p ~/.local/share/puddletag/plugins/
unzip puddletag-music-sources.zip -d ~/.local/share/puddletag/plugins/
```


2. Öffne puddletag, gehe zu **Bearbeiten -> Einstellungen -> Plugins**, setze den Haken bei **Musixmatch Tag Source** und starte das Programm neu.

## Nutzung

1. Öffne das Fenster für Tag-Quellen über `Strg + T`.
2. Wähle oben links einen der vier neuen Dienste aus.
3. Markiere deine Musikdateien und klicke auf **Search**.
4. Prüfe die gefundenen Daten und speichere sie mit `Strg + S`.
