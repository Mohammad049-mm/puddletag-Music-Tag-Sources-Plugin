# puddletag Music Tag Sources Plugin 

Ein kostenloses Tag-Source-Plugin für **puddletag (2.5.0+)**, das Song-Metadaten, hochauflösende Album-Cover und Songtexte (Lyrics) aus vier verschiedenen Online-Quellen abruft – **komplett ohne API-Key und ohne Registrierung**.

## ✨ Enthaltene Quellen

1. **YouTube Music (Ohne Key)** – Findet weltweit fast jeden Song, auch seltene Uploads, Live-Versionen sowie internationale/arabische Titel (über Songtitel, Artist, Album oder Dateiname) inkl. Cover.
2. **iTunes / Apple Music (Ohne Key)** – Liefert zuverlässige Metadaten (`Title`, `Artist`, `Album`, `Year`, `Genre`, `Track`) sowie `600x600`-Cover.
3. **Deezer (Ohne Key)** – Breiter internationaler Musikkatalog inkl. Track-/Disc-Nummer und Cover.
4. **LRCLIB (Metadaten + Lyrics ohne Key)** – Sucht Metadaten und schreibt vollständige Songtexte direkt in das Tag-Feld `unsyncedlyrics`.

### Besondere Funktionen
* **Intelligente Suche:** Nutzt automatisch den Songtitel (`title`), kombiniert ihn mit `artist`/`album` oder greift bei komplett ungetaggten Dateien auf den bereinigten **Dateinamen** zurück.
* **Kein API-Key nötig:** Alle vier Dienste funktionieren sofort nach der Installation ohne Konten oder Tokens.
* **Portabel:** Alle benötigten Python-Bibliotheken (`requests`, `ytmusicapi`) sind direkt im Plugin-Ordner (`libs/`) gebündelt.

---

## 📦 Installation (Fedora / Linux Flatpak)

Da puddletag 2.5.0 im Flatpak-Paket Benutzer-Plugins im Namespace `puddlestuff.plugins` ohne Pfad-Erweiterung nicht automatisch findet, übernimmt das beiliegende `install.sh`-Skript sowohl das Kopieren der Dateien als auch die Einrichtung von `usercustomize.py`.

### 1. Repository klonen oder ZIP herunterladen
```bash
git clone https://github.com/Mohammad049-mm/puddletag-Music-Tag-Sources-Plugin.git
cd puddletag-music-sources
```
*(ZIP-Datei entpacken.)*

### 2. Plugin in puddletag aktivieren
1. Starte **puddletag** (`flatpak run net.puddletag.puddletag`).
2. Öffne **Bearbeiten -> Einstellungen -> Plugins** (*Edit -> Preferences -> Plugins*).
3. Setze das Häkchen bei **Musixmatch Tag Source** und klicke auf **OK**.
4. Starte **puddletag** einmal neu.

---

## 🛠️ Manuelle Installation (Standard Linux-Installation / `dnf`)

Falls puddletag nicht als Flatpak, sondern direkt über den Paketmanager (`sudo dnf install puddletag`) installiert wurde:
~/.var/app/net.puddletag.puddletag/data/puddletag/plugins/ 
1. Kopiere den Ordner `musixmatch/` nach `~/.local/share/puddletag/plugins/`.
   nach `~/.var/app/net.puddletag.puddletag/data/puddletag/plugins/`.
   
2. Prüfe mit `python3 -c "import site; print(site.getusersitepackages())"` deinen Benutzer-`site-packages`-Ordner und lege dort die `usercustomize.py` an, die `puddlestuff.plugins.` auf `~/.local/share/puddletag/plugins` verweist.
3. Aktiviere das Plugin unter **Bearbeiten -> Einstellungen -> Plugins** und starte puddletag neu.

---

## 🚀 Verwendung in puddletag

1. Öffne das Panel **Tag Sources** (`Strg + T`).
2. Wähle oben links unter **Source:** eine der vier neuen Quellen aus (z. B. **YouTube Music** oder **iTunes / Apple Music**).
3. Markiere deine Audiodateien in der Liste (oder gib oben einen Suchbegriff ein) und klicke auf **Search**.
4. Klicke auf den passenden Treffer in der Liste, prüfe die Vorschau (inkl. Cover im Artwork-Panel) und schreibe die Tags mit **Write** (`Strg + S`).

---

## 📂 Projektstruktur

```text
puddletag-music-sources/
├── install.sh              # Automatisches Setup für Flatpak
├── README.md               # Dokumentation
└── musixmatch/             # Plugin-Paket für puddletag
    ├── __init__.py         # Tag-Sources (YouTube Music, iTunes, Deezer, LRCLIB)
    ├── info                # Plugin-Metadaten für puddletag
    └── libs/               # Gebündelte Abhängigkeiten (requests, ytmusicapi)
```
