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

1. Lade die Datei `puddletag-music-sources.zip` oben aus dem Repository (oder aus den **Releases**) herunter.
2. Entpacke die Datei in den Flatpak-Plugin-Ordner und richte die Python-Pfad-Brücke ein:

```bash
# 1. ZIP in den Flatpak-Plugin-Ordner entpacken
mkdir -p ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins
unzip ~/Downloads/puddletag-music-sources.zip -d ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins/

# 2. Python-Pfad-Brücke für puddletag 2.5.0 anlegen
USER_SITE="\$HOME/.var/app/net.puddletag.puddletag/data/python/lib/python3.13/site-packages"
mkdir -p "\$USER_SITE"
echo "import os, sys; sys.path.append('/app/lib/python3.13/site-packages'); import puddlestuff.plugins; puddlestuff.plugins.__path__.append(os.path.expanduser('~/.var/app/net.puddletag.puddletag/data/puddletag/plugins'))" > "\$USER_SITE/puddletag_plugins.pth"
```

3. Öffne puddletag und gehe zu **Bearbeiten -> Einstellungen -> Plugins**.
4. Setze den Haken bei **Edit Tag Source** (erforderlich, damit Tag-Quellen verwaltet werden können) sowie bei **Musixmatch Tag Source** (dieser interne Name wird aktuell noch genutzt).
5. Starte das Programm danach neu.

## Einrichtung (Standard-Paket)

Falls du puddletag direkt über deine Paketverwaltung installiert hast:

1. Lade die Datei `puddletag-music-sources.zip` herunter, erstelle das Plugin-Verzeichnis und entpacke die Datei dorthin:

```bash
mkdir -p ~/.local/share/puddletag/plugins/
unzip ~/Downloads/puddletag-music-sources.zip -d ~/.local/share/puddletag/plugins/
```

2. Öffne puddletag und gehe zu **Bearbeiten -> Einstellungen -> Plugins**.
3. Setze den Haken bei **Edit Tag Source** (erforderlich für die Tag-Quellen-Funktion) sowie bei **Musixmatch Tag Source**.
4. Starte das Programm danach neu.

## Nutzung

1. Öffne das Fenster für Tag-Quellen über `Strg + T` (oder über das Menü **Fenster -> Tag Sources**).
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

1. Lade die Datei `puddletag-music-sources.zip` oben aus dem Repository (oder aus den **Releases**) herunter.
2. Entpacke die Datei in den Flatpak-Plugin-Ordner und richte die Python-Pfad-Brücke ein:

```bash
# 1. ZIP in den Flatpak-Plugin-Ordner entpacken
mkdir -p ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins
unzip ~/Downloads/puddletag-music-sources.zip -d ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins/

# 2. Python-Pfad-Brücke für puddletag 2.5.0 anlegen
USER_SITE="\$HOME/.var/app/net.puddletag.puddletag/data/python/lib/python3.13/site-packages"
mkdir -p "\$USER_SITE"
echo "import os, sys; sys.path.append('/app/lib/python3.13/site-packages'); import puddlestuff.plugins; puddlestuff.plugins.__path__.append(os.path.expanduser('~/.var/app/net.puddletag.puddletag/data/puddletag/plugins'))" > "\$USER_SITE/puddletag_plugins.pth"
```

3. Öffne puddletag und gehe im oberen Menü auf **Bearbeiten (Edit) -> Einstellungen -> Plugins**.
4. Aktiviere in der Liste den Haken bei **Edit Tag Source** sowie beim neuen Plugin **Musixmatch Tag Source** (dieser interne Name wird aktuell noch genutzt).
5. Klicke auf **OK** und **starte puddletag anschließend komplett neu**, damit die neuen Tag-Quellen geladen werden.

## Einrichtung (Standard-Paket)

Falls du puddletag direkt über deine Paketverwaltung installiert hast:

1. Lade die Datei `puddletag-music-sources.zip` herunter, erstelle das Plugin-Verzeichnis und entpacke die Datei dorthin:

```bash
mkdir -p ~/.local/share/puddletag/plugins/
unzip ~/Downloads/puddletag-music-sources.zip -d ~/.local/share/puddletag/plugins/
```

2. Öffne puddletag und gehe im oberen Menü auf **Bearbeiten (Edit) -> Einstellungen -> Plugins**.
3. Aktiviere in der Liste den Haken bei **Edit Tag Source** sowie beim neuen Plugin **Musixmatch Tag Source**.
4. Klicke auf **OK** und **starte puddletag anschließend komplett neu**.

## Nutzung

1. Öffne das Fenster für Tag-Quellen über `Strg + T` (oder über **Fenster -> Tag Sources**).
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

1. Lade die Datei `puddletag-music-sources.zip` oben aus dem Repository (oder aus den **Releases**) herunter.
2. Entpacke die Datei in den Flatpak-Plugin-Ordner und richte die Python-Pfad-Brücke ein:

```bash
# 1. ZIP in den Flatpak-Plugin-Ordner entpacken
mkdir -p ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins
unzip ~/Downloads/puddletag-music-sources.zip -d ~/.var/app/net.puddletag.puddletag/data/puddletag/plugins/

# 2. Python-Pfad-Brücke für puddletag 2.5.0 anlegen
USER_SITE="\$HOME/.var/app/net.puddletag.puddletag/data/python/lib/python3.13/site-packages"
mkdir -p "\$USER_SITE"
echo "import os, sys; sys.path.append('/app/lib/python3.13/site-packages'); import puddlestuff.plugins; puddlestuff.plugins.__path__.append(os.path.expanduser('~/.var/app/net.puddletag.puddletag/data/puddletag/plugins'))" > "\$USER_SITE/puddletag_plugins.pth"
```

3. Öffne puddletag und gehe oben im Menü auf **Bearbeiten (Edit) -> Einstellungen -> Plugins**.
4. Setze in der Liste den Haken beim neuen Plugin **Musixmatch Tag Source** (dieser interne Name wird aktuell noch genutzt) und bestätige mit **OK**.
5. **Starte puddletag anschließend komplett neu**, damit die neuen Tag-Quellen geladen werden.

## Einrichtung (Standard-Paket)

Falls du puddletag direkt über deine Paketverwaltung installiert hast:

1. Lade die Datei `puddletag-music-sources.zip` herunter, erstelle das Plugin-Verzeichnis und entpacke die Datei dorthin:

```bash
mkdir -p ~/.local/share/puddletag/plugins/
unzip ~/Downloads/puddletag-music-sources.zip -d ~/.local/share/puddletag/plugins/
```

2. Öffne puddletag und gehe oben im Menü auf **Bearbeiten (Edit) -> Einstellungen -> Plugins**.
3. Setze in der Liste den Haken beim neuen Plugin **Musixmatch Tag Source** und bestätige mit **OK**.
4. **Starte puddletag anschließend komplett neu**.

## Nutzung

1. Öffne das Fenster für Tag-Quellen über `Strg + T` (oder über **Fenster -> Tag Sources**).
2. Wähle oben links einen der vier neuen Dienste aus.
3. Markiere deine Musikdateien und klicke auf **Search**.
4. Prüfe die gefundenen Daten und speichere sie mit `Strg + S`.
