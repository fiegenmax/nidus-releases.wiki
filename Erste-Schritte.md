# Erste Schritte

Diese Seite bringt dich von null zu einem offenen Projekt: herunterladen,
installieren, ein Projekt anlegen.

## 1. Nidus herunterladen

Nidus läuft unter Windows, macOS und Linux. Lade die Datei für dein System:

- **Windows:** [Nidus-Setup-Windows.exe](https://github.com/fiegenmax/nidus-releases/releases/latest/download/Nidus-Setup-Windows.exe)
- **macOS (Apple Silicon, M1 und neuer):** [Nidus-macOS-aarch64.dmg](https://github.com/fiegenmax/nidus-releases/releases/latest/download/Nidus-macOS-aarch64.dmg)
- **Linux (x86_64):** [Nidus-Linux-x86_64.AppImage](https://github.com/fiegenmax/nidus-releases/releases/latest/download/Nidus-Linux-x86_64.AppImage)

Das ist jeweils die einzige Datei, die du brauchst. Für Macs mit Intel-Prozessor
gibt es noch keine eigene Version.

## 2. Installieren

Nidus ist noch nicht signiert. Dein System weist deshalb beim ersten Start
darauf hin, dass der Herausgeber unbekannt ist — das liegt nicht an einem
Problem mit der Datei. Wie du daran vorbeikommst, hängt vom System ab.
Automatische Updates laufen später ohne diese Warnung.

### Windows

Doppelklick auf die heruntergeladene Datei startet die Installation.

Beim ersten Start zeigt Windows eine blaue SmartScreen-Warnung mit dem Text
„Der Computer wurde durch Windows geschützt" und dem Hinweis „Unbekannter
Herausgeber". So geht es weiter:

1. Auf **Weitere Informationen** klicken.
2. Dann auf **Trotzdem ausführen**.

Danach installiert und startet Nidus normal.

### macOS

Öffne die geladene `.dmg` und zieh **Nidus** in den Ordner **Programme**.

Beim ersten Start meldet macOS, die App sei „beschädigt" oder könne nicht auf
Schadsoftware geprüft werden. Das ist derselbe Hinweis auf die fehlende
Signatur. So startest du trotzdem:

1. Im Ordner **Programme** mit **Rechtsklick** (oder Ctrl-Klick) auf **Nidus**
   klicken.
2. Im Menü **Öffnen** wählen und den Hinweis bestätigen.

Falls die Meldung sich so nicht wegklicken lässt, hilft ein Befehl im Terminal:

```sh
xattr -dr com.apple.quarantine /Applications/Nidus.app
```

Danach öffnet sich Nidus wie jede andere App per Doppelklick.

### Linux

Nidus kommt als **AppImage**. Mach die Datei einmal ausführbar und starte sie:

```sh
chmod +x Nidus-Linux-x86_64.AppImage
./Nidus-Linux-x86_64.AppImage
```

**Voraussetzung:** Auf dem System muss **WebKitGTK** (`libwebkit2gtk-4.1`)
installiert sein. Auf den meisten aktuellen Desktop-Distributionen ist das
schon der Fall; falls Nidus nicht startet, installiere das Paket über deinen
Paketmanager. Automatische Updates ersetzen später die AppImage-Datei selbst.

## 3. Ein Projekt anlegen

Ein Projekt ist ein Ordner, in dem alles zu deiner Welt liegt: Kategorien,
Einträge, Manuskripte, Notizen. Beim Start hast du zwei Möglichkeiten.

Für ein neues Projekt wählst du **Neues Projekt**. Nidus fragt nach einem Ort
und einem Ordnernamen und legt dort den Projektordner an.

Leg den Projektordner am besten in einen Cloud-Ordner (zum Beispiel OneDrive
oder Dropbox). Dann synchronisiert deine Cloud die Dateien von selbst, und du
kommst von mehreren Geräten an dieselbe Welt. Nidus bringt keine eigene
Synchronisierung mit, sondern verlässt sich auf den Ordner, in den du das
Projekt legst.

## 4. Ein Projekt öffnen

Ein bestehendes Projekt öffnest du mit **Projekt öffnen …** und wählst den
Ordner aus, in dem das Projekt liegt. Projekte, die du schon einmal offen
hattest, erscheinen unter **Zuletzt benutzt** und sind mit einem Klick wieder da.

## 5. Was es in Nidus gibt

Nidus ist in Module aufgeteilt. Du musst nicht alle nutzen.

- **[[Modul Worldbuilding]]** — der Kern. Hier baust du Kategorien wie Person,
  Ort oder Volk, gibst ihnen eigene Felder und legst verknüpfte Einträge an.
- **[[Modul Schreiben]]** — ein Manuskript aus Ordnern und Szenen, geschrieben
  in einem Editor mit Fokusmodus und Rechtschreibprüfung.
- **[[Modul Notizen]]** — lose Notizen und Boards, die du mit Einträgen und
  Szenen verknüpfen kannst.

Wie das Datenmodell dahinter funktioniert, steht unter [[Kernkonzepte]].
